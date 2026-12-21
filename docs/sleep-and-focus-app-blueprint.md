# SleepWell App Blueprint

Nov 5, 2026 · [removed]

## Summary

Build SleepWell in **Flutter**, keep all raw sleep data **on the device** (SQLite via Drift), and use **RevenueCat** for the $6.99/month Pro subscription while the $4.99 download is verified natively (StoreKit 2 `AppTransaction` on iOS, Play Integrity on Android). Pro analytics sync only nightly *aggregates* to a Supabase backend, never raw audio or raw HealthKit samples.

The three decisions that matter most:

1. **Base must feel complete.** Apple rule 3.1.2(a) and review sentiment both punish a paid app that feels locked. Base gets a full sleep tracker, score, noise generator, timer and planner. Pro adds *depth* (analytics, a content library, prediction), never removes anything.
2. **Health data never drives affiliate revenue directly.** Apple 5.1.3 and Google's Health Connect policy forbid using health data for marketing. Product matching runs on-device from the app's own derived scores, and no health data is sent to retailers.
3. **Tracking is honest about its limits.** Phone accelerometer and microphone give a reasonable sleep/wake estimate, not sleep stages. Stage data (deep, REM) is only shown when it comes from a wearable via HealthKit or Health Connect. The app is labelled as wellness, not a medical device.

| Tier | Price | Who it's for | What they get |
| --- | --- | --- | --- |
| Base | $4.99 once | Anyone who wants a good sleep timer, noise and a nightly score | Tracking, Base score, white/pink/brown noise, timer, task blocks, product hub, bedtime and score streaks |
| Pro | $6.99/month or $49.99/year, first month free | Users who want to understand and change their sleep | Advanced analytics, full audio library and mixer, predictive scheduler, focus streak, personalized product matching |

The annual price and the trial are my recommendation, not part of your spec. An annual plan at about 40% off typically becomes the most-bought option, and it lowers churn.

A themed UI sample matching your screenshot (near-black navy, rounded navy cards, blue ring, lavender bars, blue bar chart) is in the [UI sample](../ui-sample/index.html).

## 1. System and tech stack

*Diagram: Raw sleep data stays on the phone; only Pro aggregates reach the cloud (system architecture · device and cloud)*

On the device (Base and Pro)\
Cloud services\
Flutter UI · Score, Routine, Sleep, Products, Profile\
Tracking · sensors and mic\
Audio engine · just\_audio loops\
Drift SQLite · every raw night stays here\
Native bridges · AppTransaction, Play Integrity · HealthKit, Health Connect\
RevenueCat · receipts, pro entitlement\
Cloudflare R2 · premium audio\
Supabase · Auth, Postgres, RLS · edge functions (Pro only)\
purchases\
signed URL\
aggregates\
webhooks

Everything the Base app needs runs on the phone. The cloud holds purchases (RevenueCat), premium audio (R2) and, for Pro users only, nightly aggregates and insights (Supabase).

### Framework: Flutter

Flutter wins on the three hard requirements: gapless looping audio, custom-drawn charts and rings that look identical on both platforms, and one well-maintained package for both health APIs. React Native is a fine second choice if your team is already JavaScript-first.

| Need | Flutter | React Native |
| --- | --- | --- |
| Gapless background loops | `just_audio` (`LoopingAudioSource`, gapless on iOS and Android) + `audio_service` for lock screen and media session | `react-native-track-player`; gapless looping is less reliable and usually needs native patches |
| Overnight sensors | `sensors_plus` while an audio session keeps the app alive; native plugin for Android foreground service | Same pattern, all native modules |
| HealthKit + Health Connect | `health` package covers both | Two separate libraries (`react-native-health`, `react-native-health-connect`) |
| Custom ring, bars, charts | `CustomPainter`, 120 Hz, pixel-identical | Skia via `react-native-skia`, comparable |
| Local-first DB | `drift` (typed SQLite, migrations, reactive queries) | `op-sqlite` or WatermelonDB |
| Subscriptions | `purchases_flutter` (RevenueCat) | `react-native-purchases` (RevenueCat) |

The rest of the stack:

- **State and DI:** Riverpod. **Routing:** go\_router with a shell route for the tab bar.
- **Local storage:** Drift (SQLite) for all data; `flutter_secure_storage` for tokens; encrypted DB with SQLCipher if you store microphone event clips.
- **Backend (Pro only):** Supabase (Postgres, auth, row-level security, edge functions). Postgres suits the time-series aggregates and correlation queries better than a document store.
- **Content delivery:** premium audio on Cloudflare R2 behind short-lived signed URLs, issued by an edge function only after it confirms the `pro` entitlement.
- **Analytics and crashes:** PostHog (self-hostable, no health data in events) and Sentry.
- **Native code you will write:** a Swift plugin for `AppTransaction` (paid-download proof), an Android foreground service of type `health` + `microphone` for overnight tracking, and a Kotlin Play Integrity check.

### Subscription and entitlement architecture

Two separate proofs combine into one entitlement state. The paid download is proof you already have from the store; Pro is a RevenueCat entitlement.

| Entitlement | Source of truth | How the app checks it | Offline behavior |
| --- | --- | --- | --- |
| `base` (paid download) | iOS: `AppTransaction.shared` (StoreKit 2, signed JWS). Android: Play Integrity `appLicensingVerdict == LICENSED` | Native call at first launch, then cached with its signature | Cached result is trusted indefinitely; recheck on Android every 30 days |
| `pro` (subscription) | RevenueCat entitlement `pro` backed by StoreKit 2 / Play Billing receipts | `Purchases.getCustomerInfo()` + listener; server checks via RevenueCat REST or webhook-synced table | RevenueCat caches `CustomerInfo`; allow Pro until `expirationDate` + 3-day grace while offline |

How the transition from paid download to subscription works:

1. User buys the app for $4.99. No account is required; Base works fully offline.
2. On first launch the app gets an anonymous RevenueCat ID and records the `AppTransaction` original purchase date as a subscriber attribute (`$paid_download_date`). This lets you target trial offers and exclude refunded copies.
3. When the user taps a Pro feature, the paywall shows an Offering from RevenueCat (monthly, annual, 1-month free trial). Purchases go through StoreKit 2 / Play Billing; RevenueCat validates the receipt.
4. After purchase, the app prompts for Sign in with Apple / Google so cloud analytics can follow the user across devices. RevenueCat `logIn(supabaseUserId)` aliases the anonymous ID.
5. RevenueCat webhooks (`INITIAL_PURCHASE`, `RENEWAL`, `EXPIRATION`, `BILLING_ISSUE`) write to a `subscription_state` table in Supabase. Row-level security and the signed-URL function read that table, so a jailbroken client cannot unlock server-side content.
6. On expiry, Pro cloud data is kept for 90 days and local Pro views become read-only summaries. Base data is never touched.

One Android caveat: Google Play has no equivalent of `AppTransaction`, and paid APKs are easy to sideload. Play Integrity is the best available check; treat a failed check as a soft warning, not a lockout, so you never block a legitimate buyer.

### Database schema: local Base vs cloud Pro

Every table below lives on the device. Tables marked **synced** are also mirrored to Supabase only for Pro users, and only as aggregates.

| Table | Key columns | Where | Notes |
| --- | --- | --- | --- |
| `sleep_session` | id, started\_at, ended\_at, in\_bed\_at, source (phone, healthkit, health\_connect), target\_wake | Local | One row per night |
| `sleep_epoch` | session\_id, t (30 s epoch), activity\_count, db\_level, state (wake, sleep, unknown) | Local only | About 1,000 rows a night; never uploaded |
| `sound_event` | session\_id, t, peak\_db, label (snore, talk, noise), clip\_path | Local only | Clips optional, encrypted, auto-deleted after 7 days |
| `stage_sample` | session\_id, start, end, stage (deep, rem, core, awake) | Local only | Imported from HealthKit or Health Connect when a wearable provides it |
| `daily_score` | date, base\_score, pro\_score, factors\_json, version | Local, **synced** (Pro) | `version` lets you re-score history when the formula changes |
| `task` | id, title, category, est\_min, priority, due\_at, status | Local, **synced** (Pro) | Titles can be excluded from sync in settings |
| `task_event` | task\_id, kind (start, pause, complete, defer), at | Local, **synced** (Pro) | Feeds overrun learning |
| `focus_block` | id, start, end, task\_ids, kind (focus, wind\_down, cutoff) | Local | Generated by the scheduler |
| `nightly_features` | date, late\_task\_min, screen\_min\_2h, caffeine\_flag, steps, focus\_adherence | Local, **synced** (Pro) | One row a night; input to correlations |
| `insight` | id, created\_at, feature, effect\_pct, ci\_low, ci\_high, n\_nights, text | Cloud → local (Pro) | Computed server-side, cached locally |
| `audio_asset` | id, tier (base, pro), local\_path, sha256, downloaded\_at | Local | Base loops ship in the app bundle |
| `entitlement_cache` | kind (base, pro), verified\_at, expires\_at, signature | Local | Never synced |
| `product_click` | product\_id, reason\_code, clicked\_at | Local, synced without health fields | For affiliate reporting; carries a reason code, not the metric value |

In Supabase, every synced table carries `user_id uuid references auth.users` and the policy `using (auth.uid() = user_id and is_pro(auth.uid()))`, where `is_pro` reads `subscription_state`.

Two more local tables hold streaks (rules in section 2). Both are synced for Pro users so streaks survive a new phone.

| Table | Key columns | Where | Notes |
| --- | --- | --- | --- |
| `streak` | kind (bedtime, score, focus), current, best, last\_counted\_date, freezes\_left, hidden | Local, **synced** (Pro) | One row per streak kind |
| `streak_day` | date, kind, status (met, missed, frozen, excused), rule\_version | Local, **synced** (Pro) | One row per night per kind; lets you rebuild a streak if the rules change |

## 2. Core algorithms

### Turning sensor data into sleep and wake

Both scores start from the same night record. The phone samples the accelerometer at 10 Hz and the microphone level at 1 Hz, and groups them into 30-second epochs.

1. **Activity count per epoch:** the sum over samples of max(0, |a| − 1 g − 0.02 g). The 0.02 g floor removes sensor noise.
2. **Sleep/wake per epoch** with a Cole-Kripke style weighted window over the 4 epochs before and 2 after. An epoch is sleep when the weighted sum D is below 1.
3. **Sleep onset** = the first run of 10 sleep epochs (5 minutes) after lights out. **Final wake** = the last sleep epoch before the alarm or the user stopping the session.
4. **Interruption** = 2 or more consecutive wake epochs (1 minute or more), or a sound event 15 dB above the night's median while movement spikes.
5. If HealthKit or Health Connect has a wearable session for the same night, it replaces the phone estimate and adds stage data.

```latex
D_t = k\left(w_{-4}A_{t-4} + w_{-3}A_{t-3} + w_{-2}A_{t-2} + w_{-1}A_{t-1} + w_0A_t + w_{1}A_{t+1} + w_{2}A_{t+2}\right)
```

Start with weights (106, 54, 58, 76, 230, 74, 67) and k = 0.001, then calibrate k against a few nights from a wearable before launch. The phone's placement on the mattress changes the scale a lot.

### Base Sleep Score (0–100)

The Base score uses only duration and consistency, so it is easy to explain on one screen.

```latex
S_{base} = \operatorname{round}\left(100 \cdot \left(0.6\,F_{dur} + 0.4\,F_{con}\right)\right)
```

```latex
F_{dur} = \begin{cases} \exp\left(-\dfrac{(T - T^*)^2}{2\,(1.25)^2}\right) & T < T^* \\[6pt] \exp\left(-\dfrac{(T - T^*)^2}{2\,(2.5)^2}\right) & T \ge T^* \end{cases}
```

```latex
F_{con} = \max\left(0,\; 1 - \frac{\sigma_{mid}}{90}\right)
```

- T is hours asleep; T\* is the user's need (default 8 h, adjustable 6 to 10 h). Undersleep is penalized twice as fast as oversleep.
- σ\_mid is the standard deviation, in minutes, of the sleep midpoint over the last 7 nights (use a circular mean so 11:50 PM and 12:10 AM are 20 minutes apart). A 90-minute spread scores zero.
- Example: 7.0 h against 8 h gives F\_dur = 0.73; a 30-minute midpoint spread gives F\_con = 0.67; score = 100 × (0.436 + 0.267) = 70.

### Pro Sleep Score (0–100)

The Pro score adds five factors. Each factor is a value from 0 to 1; missing factors are dropped and the remaining weights are rescaled so they still sum to 1.

```latex
S_{pro} = \operatorname{round}\left(100 \cdot \frac{\sum_i w_i F_i}{\sum_{i \in \text{available}} w_i}\right)
```

| Factor | Weight | Formula | Needs |
| --- | --- | --- | --- |
| Duration F\_dur | 0.25 | Same as Base | Any source |
| Consistency F\_con | 0.15 | Same as Base, over 14 nights | Any source |
| Efficiency F\_eff | 0.15 | clamp((TST / TIB − 0.70) / 0.25, 0, 1), so 95% efficiency or better scores 1 | Any source |
| Continuity F\_cont | 0.15 | exp(−WASO / 40) × exp(−max(0, n\_int − 2) / 4) | Any source |
| Sleep debt F\_debt | 0.15 | exp(−Debt / 5), Debt in hours (below) | 7+ nights of history |
| Architecture F\_arch | 0.10 | 0.5 × min(1, deep% / 15) + 0.5 × min(1, REM% / 20) | Wearable stage data |
| Latency F\_lat | 0.05 | 1 if onset under 20 min, then linear to 0 at 60 min | Any source |

TST is total sleep time, TIB time in bed, WASO minutes awake after sleep onset, n\_int the number of interruptions. Sleep debt is an exponentially weighted sum of the last 14 nights, so recent nights count more:

```latex
\text{Debt}_t = \max\left(0,\; \sum_{k=0}^{13} 0.85^{k}\,\left(T^* - T_{t-k}\right)\right)
```

Daytime behavior (late tasks, screen time) is deliberately **not** in the score. It goes into the insights instead, so the score stays a clean measure of the night and the correlations stay honest. Store `factors_json` with every score so the UI can show exactly which factor cost points.

### Data-driven scheduling engine

The scheduler works backwards from the wake time, then watches the day's tasks and warns as soon as the remaining work is likely to spill past the work cutoff.

**Step 1: reverse bedtime.** With target wake W, sleep need T\*, the user's median sleep latency L over 14 nights (default 15 min) and a wind-down length R (default 45 min):

```latex
B = W - T^* - L, \qquad R_{start} = B - R, \qquad C = R_{start} - 30\text{ min}
```

B is lights-out, R\_start is when the wind-down routine starts (dim screens, sounds, no new tasks), and C is the work cutoff. For a 6:30 AM wake and an 8 h need: B = 10:15 PM, wind-down at 9:30 PM, cutoff at 9:00 PM.

**Step 2: learn how long tasks really take.** For each task category, keep an overrun ratio r = actual minutes / estimated minutes. Shrink it toward 1 while there is little history, with n the number of completed tasks in that category:

```latex
\hat{r}_c = \frac{n\,\bar{r}_c + 5 \cdot 1}{n + 5}
```

**Step 3: project the finish time** every 15 minutes and on every task event. Sum the remaining tasks' adjusted durations and treat the total as lognormal with spread s = 0.35 (learned per user later):

```latex
\mu = \sum_{j \in \text{remaining}} e_j\,\hat{r}_{c(j)}, \qquad P_{spill} = P\left(\text{now} + X > C\right),\; X \sim \operatorname{LogNormal}\left(\ln \mu - \tfrac{s^2}{2},\; s\right)
```

**Step 4: trigger warnings** from P\_spill and the latest start time that still meets the cutoff:

| Level | Condition | What the user sees |
| --- | --- | --- |
| Nudge | P\_spill > 0.4 | Card on the Routine tab: “You're on track to finish 25 min after your 9:00 PM cutoff.” |
| Warning | P\_spill > 0.6, or the point of no return is within 60 min | Notification with a one-tap plan: defer the lowest-priority tasks that close the gap |
| Bedtime protect | Any task still open at C | Wind-down starts anyway; open tasks move to tomorrow's first focus block |

The one-tap plan is a small knapsack: drop the set of tasks with the lowest total priority whose adjusted minutes cover the projected overrun, and place them in tomorrow's earliest free focus block.

**Step 5 (Pro): the feedback loop.** Each night writes one row to `nightly_features`. After 14 nights, fit a per-user regression for each outcome (Pro score, deep sleep %, WASO):

```latex
y_t = \beta_0 + \beta_1\,\text{lateTaskMin}_t + \beta_2\,\text{screenMin}_t + \beta_3\,\text{debt}_{t-1} + \beta_4\,\text{weekend}_t + \varepsilon_t
```

Show an insight only when the 90% confidence interval excludes zero and there are at least 14 nights. Write it as an association with its sample size, for example “On nights you finished tasks after 9:00 PM, your deep sleep was 18% lower (21 nights).” Never word it as cause.

A screen-time caveat: iOS does not let apps read raw Screen Time minutes. The Screen Time API (DeviceActivity) can only show data inside a sandboxed report extension. On iOS, use the app's own proxies (phone pickups detected by the motion sensor after lights out, time spent in the app) and the user's optional self-report. On Android, `UsageStatsManager` gives real per-app minutes with the user's permission.

### Streaks

Streaks reward the habit (going to bed on time), not the outcome alone, because a user can control their bedtime but not every bad night. Base gets two streaks; Pro adds a third tied to the scheduler.

| Streak | Tier | A night counts when | Why it matters |
| --- | --- | --- | --- |
| Bedtime | Base | Lights-out is within 30 minutes of the planned lights-out time B | The behavior that improves consistency and duration most |
| Score | Base | The night's score is 70 or higher (Base or Pro score, whichever the user sees) | Visible payoff of the habit |
| Focus | Pro | All tasks planned for the day were done or deferred before the work cutoff C | Links daytime planning to sleep, the core Pro promise |

Rules that keep streaks fair and healthy:

1. **A night belongs to the date you wake up.** It is evaluated when the morning summary is built, or at noon if the user never opens the app.
2. **Missing data never breaks a streak.** If the phone didn't track but a wearable did, use the wearable. If neither did, the night is `excused` for the bedtime streak only if the user confirms their bedtime in the morning card.
3. **Freezes:** every 7 nights in a row earns one freeze, up to 2 saved. A missed night uses a freeze automatically and is marked `frozen`. This is free in Base and Pro; selling streak repairs feels punitive and draws bad reviews.
4. **Travel mode:** when the device time zone changes by 2 hours or more, the next 3 nights are judged against a shifted target and cannot break a streak.
5. **Milestones** at 3, 7, 14, 30, 60 and 100 nights show a short celebration in the morning summary. No push notifications about a streak at risk after the wind-down starts, since that adds stress at bedtime.
6. **Users can hide streaks** in Profile. Some people get anxious about tracking their sleep, and that anxiety makes sleep worse.

The current streak length counts back from today through consecutive `met`, `frozen` or `excused` days:

```latex
\text{streak}_t = \begin{cases} \text{streak}_{t-1} + 1 & \text{status}_t \in \{\text{met}\} \\ \text{streak}_{t-1} & \text{status}_t \in \{\text{frozen}, \text{excused}\} \\ 0 & \text{status}_t = \text{missed} \end{cases}
```

Frozen and excused nights hold the streak without adding to it, so a 10-night streak always means 10 real nights.

### Bedtime app lock

At wind-down start (R\_start), SleepWell locks the social apps the user picked until their wake time. Keeping the lock all night counts toward the bedtime streak, and the user can unlock with a 10-second hold plus a reason, which is logged to `nightly_features` as a late-screen night.

- **iOS:** Screen Time API. `FamilyControls` (individual authorization, iOS 16+) lets the user pick apps with `FamilyActivityPicker`; `DeviceActivityMonitor` starts and ends the schedule; `ManagedSettingsStore().shield.applications` shows the lock screen. This needs Apple's Family Controls entitlement, which you request from Apple before shipping.
- **Android:** `UsageStatsManager` detects the foreground app and a full-screen overlay blocks it. Google Play allows this for digital wellbeing apps, but it needs the usage-access and overlay permissions with a clear explanation, and you must not use the Accessibility API for it.
- **Tier:** the lock is in Base, so the $4.99 app delivers on the anti-procrastination promise. Pro adds smart timing: the lock moves earlier on nights the scheduler predicts a spillover.

## 3. UX/UI and paywall strategy

### Navigation

The tab bar follows your screenshot (Score, Routine, Products, Profile) with one addition: a raised moon button in the middle that starts tonight's session. Sounds live inside that flow, because people pick a sound at the moment they go to bed, not as a browsing destination.

| Tab | Screens | Base | Pro adds |
| --- | --- | --- | --- |
| **Score** (home) | Today's ring and factor bars → Night detail (hypnogram, movement bar chart, sound events) → History (week, month) | Ring, duration and consistency bars, movement chart, 7-day history, streak card | All 7 factor bars, sleep debt card, 90-day trends, insights feed |
| **Routine** | Today's timeline (focus blocks, cutoff, wind-down, lights-out) → Task editor → Wind-down routine builder | Reverse bedtime, task blocks, cutoff reminder | Spillover predictions, one-tap defer plan, task-vs-sleep insights |
| **Moon button** | Sleep sheet: alarm and smart-wake window, sound picker, timer → Night mode (dim clock, swipe to stop) → Morning summary | White, pink, brown noise, timer with fade | Mixer (up to 4 layers), binaural beats, guided meditations, sleep stories |
| **Products** | Picks for you → Category lists → Product detail with “why this” → retailer link | Curated hub by category | Picks matched to your trends (on-device) |
| **Profile** | Goals (sleep need, wake time), Health connections, Subscription, Privacy and data export, Settings | Everything | Cloud sync, device list |

Onboarding is 5 screens: welcome, sleep need and wake time, health permission (with a plain reason), notification permission, and “start your first night.” No paywall in onboarding: they already paid.

### Paywall placement for users who already paid $4.99

The main review risk is a buyer who feels the app was half-sold. The rule is: **never show the paywall before a user has had a full Base experience, and never in the way of a Base action.**

1. **No paywall for the first 3 nights.** The first morning summary shows the Base score in full and a single line: “Pro would also show why you woke at 3:12 AM.” No button that blocks the screen.
2. **Locked previews, not locked doors.** Pro factor bars appear on the Score tab blurred, with the real value behind the blur. Tapping one opens the paywall with that factor as the headline. This converts better than a generic pitch because it is about the user's own night.
3. **Moment-based triggers,** at most one full-screen paywall per 7 days: after the 3rd tracked night, the first time a spillover would have been predicted, and when the user scrolls past the 4 free sounds.
4. **Thank buyers explicitly.** The paywall headline for paid-download users is “You own the full sleep tracker. Pro adds the coach.” Lead with the first month free and the annual plan.
5. **Show the renewal price clearly** (“Free for 1 month, then $6.99/month, cancel anytime in Settings”) with Restore Purchases, Terms and Privacy links on the paywall itself. Apple rejects paywalls that hide this.
6. **Ask for a rating only after a good morning:** a score of 75 or higher, or a personal best, using `SKStoreReviewController` / Play In-App Review. Never right after a paywall.
7. **Grow Base too.** Ship Base improvements in updates (a new noise loop, a better chart) so the $4.99 keeps feeling like it was worth it. Reviews mention updates.

Run the paywall through RevenueCat Paywalls or Experiments so you can A/B test headline, trial length and plan order without an app release.

### Dark-mode-first theme (from your screenshot)

The app is dark only at launch. The palette below was sampled from your screenshot, with text and state colors added. Avoid pure white text after dark: use the off-white below, and switch the whole UI to a warmer, dimmer “night mode” variant after wind-down starts.

| Token | Hex | Use |
| --- | --- | --- |
| `bg` | #121429 | App background (near-black navy) |
| `surface` | #1B2A4A | Cards, tab bar, sheets |
| `surfaceRaised` | #22345A | Pressed cards, modals |
| `grid` | #202E4E | Chart grid lines, dividers |
| `track` | #2D477C | Ring track, empty progress bars |
| `primary` | #4A7FF7 | Progress ring, bar chart, primary buttons |
| `accent` | #AE8DF5 | Lavender factor bars, Pro badge |
| `textPrimary` | #E6E9F5 | Headings, numbers (not pure white) |
| `textSecondary` | #8B93AD | Labels, tab labels, axis text |
| `good` / `warn` / `bad` | #5FD3A6 / #F2C26B / #F07A7A | Score bands and warnings, used sparingly |

Layout rules that match the screenshot:

- Cards with 24 px corner radius, 20 px inner padding, 16 px between cards, no borders and no shadows. Separation comes from the surface color alone.
- The score ring is a 14 px stroke on the `track` color, a round cap, the value centred in 44 pt semibold.
- Factor bars are 16 px tall pills: `track` behind, `accent` fill, label on the left, value on the right.
- The movement bar chart uses `primary` bars with 4 px top radius, hourly x-axis labels rotated 45° in `textSecondary`, and faint `grid` lines.
- The tab bar is a `surface` sheet with 28 px top corners, labels in 11 pt `textSecondary`, active tab in `primary`.
- Type: SF Pro / Roboto via the system font; numbers use tabular figures so the clock and score don't jitter.
- Night mode after wind-down: brightness to about 40%, `primary` shifted toward #6C7BD9 (less blue light), and animations reduced. Keep contrast at 4.5:1 or better for body text even when dimmed.

## 4. Store compliance and policy

A paid app with an optional subscription is allowed on both stores. The real rejection risks are health data used for product matching, overnight background modes, and medical-sounding claims. Guideline numbers below are from my knowledge of the Apple App Review Guidelines and Google Play policies as of mid-2026; re-check the current text before submission.

### Paid download plus subscription

| Topic | Apple | Google Play |
| --- | --- | --- |
| Allowed? | Yes. A paid app may sell auto-renewable subscriptions (3.1.2) | Yes. Paid apps may use Play Billing subscriptions |
| Don't take away paid features | 3.1.2(a): existing paid functionality must not move behind the subscription | Same expectation under the Subscriptions policy; also a top cause of 1-star reviews |
| Ongoing value | 3.1.2(a): subscriptions must give ongoing value (new content, cloud analytics count) | Required by the Subscriptions policy |
| Paywall disclosure | 3.1.2(c): price, period, trial terms, what's included, and Terms and Privacy links before purchase; a Restore Purchases button | Clear price and renewal terms; trial end date shown; link to manage the subscription in Play |
| Digital purchases | 3.1.1: Pro must use In-App Purchase. No links to buy Pro on the web inside the app, except where a regional rule (US storefront, EU DMA) allows it | Digital goods must use Play Billing, with regional alternative-billing exceptions |
| Family Sharing | Turn on for the paid app; decide whether Pro is shareable (it is a per-product setting) | Play Family Library covers the paid app; subscriptions aren't shared |

### Affiliate and product links

- **Physical products are fine outside IAP.** Apple 3.1.3(e) and Google's Payments policy both require non-IAP methods for physical goods. Links open in an in-app Safari view or the external browser.
- **Disclose affiliate links** on the Products tab and on each product (“We may earn a commission”). This is required by the FTC and by Amazon Associates and similar programs.
- **Check each program's app rules.** Amazon Associates, for example, restricts how prices may be shown and cached, and requires its approved link formats in apps. Show prices only if you can refresh them from the program's API.
- **Keep the hub useful without clicks.** Apple can reject apps that are mainly ad or catalog containers (4.2 minimum functionality), which is one more reason the Products tab stays one tab among four.

### Health data, the big one

Apple 5.1.3 says HealthKit and motion data may not be used or shared for advertising, marketing or data mining except to improve health management, and may not be sold. Google Play's Health Connect policy has the same restriction and requires a declaration form.

That makes “product matching based on biometric trends” the riskiest feature in the spec. How to build it safely:

1. Run matching **entirely on-device** from the app's own derived scores (for example “light-sensitivity flag” from early wakes after sunrise), not from raw HealthKit samples.
2. Send retailers **nothing** but the click. The synced `product_click` row carries a reason code, never a metric value.
3. Frame it as health management in the UI and in review notes: “You woke early on 5 of 7 bright mornings; blackout options may help.”
4. Never rank products by commission. Put the matching rules in your privacy policy.
5. Offer a switch to turn personalized products off.

### Background modes and permissions

- **iOS:** declare the `audio` background mode. Overnight tracking stays alive because the app is playing audio (a near-silent track if the user picked no sound). State this plainly in review notes, because 2.5.4 limits background modes to their intended purpose. Microphone use needs `NSMicrophoneUsageDescription` with a clear reason; HealthKit needs both share and read usage strings.
- **Android 14+:** a foreground service with `foregroundServiceType="health|microphone|mediaPlayback"`, the matching `FOREGROUND_SERVICE_*` permissions, a persistent notification, and the Play Console foreground-service declaration with a short video.
- **Privacy labels:** Apple's privacy nutrition label and Google's Data safety form must list health and fitness data, audio (if clips are saved), and the purchase history RevenueCat processes. A privacy manifest (`PrivacyInfo.xcprivacy`) is required for the SDKs you ship.

### Claims

Do not say the app detects or treats sleep apnea, insomnia or any condition. That turns it into a medical device (FDA, EU MDR) and triggers Apple 1.4.1. Use “wellness” wording, and add a line in the Score detail: “Not a medical device. Talk to a doctor if you snore loudly or feel tired every day.” Binaural beats should be described as relaxation audio, without clinical claims.

## 5. Phased roadmap

Three phases over about 30 weeks for a team of 2 mobile engineers, 1 backend engineer and 1 designer. Each phase ends at a gate that must pass before the next starts. The durations are estimates; a solo developer should roughly double them.

*Diagram: Each phase must pass its gate before the next one starts (roadmap · 3 phases, 3 gates)*

Phase 1: MVP · Weeks 1 to 10, the \$4.99 app · Paid-download check · Noise loops and sleep timer · Overnight tracking · Base score and planner · Curated product hub\
Phase 2: Pro launch · Weeks 11 to 20 · RevenueCat and paywall · Pro score, debt, trends · Audio library and mixer · Spillover predictions · Sign-in and cloud sync\
Phase 3: Final release · Weeks 21 to 30 · Correlation insights · On-device product matching · Smart-wake alarm · Widgets and watch apps · Localization, accessibility\
Gate 1 · Tracking lasts 8 h · on 95% of nights\
Gate 2 · Trial-to-paid 35%+ · rating holds at 4.5+\
Gate 3 · Month-2 Pro retention 70%+ · no store policy flags

Phase 2 is the commercial milestone: Pro only ships once the $4.99 app has proven that overnight tracking is reliable.

### Phase 1: MVP, the $4.99 app (weeks 1–10)

- [ ] Flutter project, theme tokens, tab shell with the moon button, Drift schema v1
- [ ] Native paid-download check (Swift `AppTransaction`, Kotlin Play Integrity)
- [ ] Audio engine: white, pink, brown noise loops, sleep timer with fade, lock-screen controls
- [ ] Overnight tracking: iOS audio keep-alive, Android foreground service, 30-second epochs, Cole-Kripke classifier
- [ ] HealthKit and Health Connect: read sleep sessions and stages, write the app's sessions back
- [ ] Base score, morning summary, 7-day history, bedtime and score streaks
- [ ] Reverse bedtime, task blocks, cutoff and wind-down reminders
- [ ] Products hub (curated, static JSON from a CMS), affiliate disclosure
- [ ] TestFlight and Play closed testing with 50 users; calibrate k against 20 wearable nights

**Gate 1:** crash-free sessions 99.5% or better, overnight tracking survives 8 hours on both platforms in 95% of test nights, phone sleep estimate within 30 minutes of a wearable on 80% of nights.

### Phase 2: Pro launch (weeks 11–20)

- [ ] RevenueCat products (monthly, annual, 1-month free trial), Offerings, paywall, Restore Purchases
- [ ] Sign in with Apple / Google, Supabase auth, RevenueCat webhooks to `subscription_state`
- [ ] Pro score with all 7 factors, sleep debt, interruptions timeline, 90-day trends
- [ ] Pro audio: signed-URL downloads, offline cache, 4-layer mixer, binaural beats, first 30 guided sessions
- [ ] Scheduler: overrun learning, spillover projection, warnings and one-tap defer plan, focus streak
- [ ] Paywall triggers and locked previews; RevenueCat Experiments for price and trial tests
- [ ] App Review notes for background modes and health data; privacy labels and Data safety form

**Gate 2:** trial start rate 8% or more of paid users by day 14, trial-to-paid 35% or more, App Store rating 4.5 or higher with no rating drop after Pro ships.

### Phase 3: intelligence and final release (weeks 21–30)

- [ ] `nightly_features` sync and server-side correlation jobs (nightly edge function), insights feed
- [ ] On-device product matching with reason codes, personalized picks, opt-out switch
- [ ] Android `UsageStatsManager` screen time; iOS pickup proxy and self-report
- [ ] Smart-wake alarm within a 30-minute window at the lightest movement
- [ ] Widgets (iOS Lock Screen and Home, Android Glance), Apple Watch and Wear OS companion later
- [ ] Localization (top 5 languages), accessibility pass (Dynamic Type, VoiceOver, TalkBack)

**Gate 3 (final release):** insights shown to 60% of Pro users by night 21, month-2 Pro retention 70% or more, no store policy warnings.

### Code: paid-download proof on iOS (Swift plugin)

`AppTransaction` (iOS 16+) is the signed proof that this Apple ID bought the app. Keep the JWS so your server can verify it too.

```swift
import Flutter
import StoreKit

public final class PaidDownloadPlugin: NSObject, FlutterPlugin {
  public static func register(with registrar: FlutterPluginRegistrar) {
    let channel = FlutterMethodChannel(name: "app/paid_download",
                                       binaryMessenger: registrar.messenger())
    registrar.addMethodCallDelegate(PaidDownloadPlugin(), channel: channel)
  }

  public func handle(_ call: FlutterMethodCall, result: @escaping FlutterResult) {
    guard call.method == "verify" else { return result(FlutterMethodNotImplemented) }
    Task {
      do {
        let verification = try await AppTransaction.shared
        switch verification {
        case .verified(let tx):
          result([
            "verified": true,
            "originalPurchaseDate": tx.originalPurchaseDate.timeIntervalSince1970,
            "originalAppVersion": tx.originalAppVersion,
            "environment": tx.environment.rawValue,
            "jws": verification.jwsRepresentation,
          ])
        case .unverified(_, let error):
          result(["verified": false, "error": error.localizedDescription])
        }
      } catch {
        result(FlutterError(code: "app_transaction", message: error.localizedDescription, details: nil))
      }
    }
  }
}
```

### Code: entitlement service and Pro gate (Dart)

One service answers “what tier is this user?” from both proofs, with offline fallbacks. The UI only ever reads `tierProvider`.

```dart
import 'dart:io';
import 'package:flutter/services.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:purchases_flutter/purchases_flutter.dart';

enum Tier { none, base, pro }

class EntitlementService {
  EntitlementService(this._cache);
  final EntitlementCache _cache; // Drift table entitlement_cache
  static const _paid = MethodChannel('app/paid_download');
  static const _proId = 'pro';
  static const _offlineGrace = Duration(days: 3);

  Future<void> init(String revenueCatKey) async {
    await Purchases.configure(PurchasesConfiguration(revenueCatKey));
  }

  Stream<Tier> watchTier() async* {
    yield await currentTier();
    final controller = StreamController<CustomerInfo>();
    Purchases.addCustomerInfoUpdateListener(controller.add);
    await for (final info in controller.stream) {
      yield await _tierFrom(info);
    }
  }

  Future<Tier> currentTier() async {
    try {
      return _tierFrom(await Purchases.getCustomerInfo());
    } catch (_) {
      // Offline and no SDK cache: trust our own cache until expiry + grace.
      final pro = await _cache.read(_proId);
      if (pro?.expiresAt?.add(_offlineGrace).isAfter(DateTime.now()) ?? false) {
        return Tier.pro;
      }
      return await hasBase() ? Tier.base : Tier.none;
    }
  }

  Future<Tier> _tierFrom(CustomerInfo info) async {
    final pro = info.entitlements.active[_proId];
    if (pro != null) {
      await _cache.write(_proId,
          expiresAt: pro.expirationDate == null ? null : DateTime.parse(pro.expirationDate!));
      return Tier.pro;
    }
    return await hasBase() ? Tier.base : Tier.none;
  }

  Future<bool> hasBase() async {
    final cached = await _cache.read('base');
    if (cached != null && !cached.isExpired) return true;
    final ok = Platform.isIOS ? await _verifyIos() : await _verifyAndroidIntegrity();
    if (ok) {
      await _cache.write('base',
          expiresAt: Platform.isIOS ? null : DateTime.now().add(const Duration(days: 30)));
    }
    // Soft fail: never lock out a buyer because a check could not run.
    return ok || cached != null;
  }

  Future<bool> _verifyIos() async {
    final r = await _paid.invokeMapMethod<String, dynamic>('verify');
    if (r?['verified'] == true) {
      await Purchases.setAttributes({
        'paid_download_date': '${r!['originalPurchaseDate']}',
      });
      return true;
    }
    return false;
  }

  Future<bool> _verifyAndroidIntegrity() async {
    // Kotlin plugin requests a Play Integrity token; your edge function decodes it
    // and returns appLicensingVerdict == "LICENSED".
    final r = await _paid.invokeMapMethod<String, dynamic>('verify');
    return r?['licensed'] == true;
  }

  Future<void> purchase(Package package) => Purchases.purchasePackage(package);
  Future<void> restore() => Purchases.restorePurchases();
}

final entitlementServiceProvider =
    Provider<EntitlementService>((ref) => throw UnimplementedError());

final tierProvider = StreamProvider<Tier>(
    (ref) => ref.watch(entitlementServiceProvider).watchTier());

/// Shows Pro content, or a blurred preview that opens the paywall for [feature].
class ProGate extends ConsumerWidget {
  const ProGate({super.key, required this.feature, required this.child, required this.preview});
  final String feature; // e.g. 'factor_continuity', used as the paywall headline
  final Widget child;
  final Widget preview;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tier = ref.watch(tierProvider).valueOrNull ?? Tier.base;
    if (tier == Tier.pro) return child;
    return GestureDetector(
      onTap: () => context.push('/paywall?feature=$feature'),
      child: LockedPreview(child: preview), // blur + small Pro badge in accent
    );
  }
}
```

Add `import 'dart:async';` for `StreamController`, and override `entitlementServiceProvider` in `ProviderScope` at startup. On the server, never trust the client: the signed-URL function checks `subscription_state` itself.

### Code: background audio with gapless loops and a fade-out timer (Dart)

Use `just_audio` for playback, `audio_service` for the lock screen and media notification, and `audio_session` to declare the category. Encode loops as WAV or AAC with exact sample boundaries; MP3 adds encoder padding that causes an audible gap at the loop point.

```dart
import 'dart:async';
import 'package:audio_service/audio_service.dart';
import 'package:audio_session/audio_session.dart';
import 'package:just_audio/just_audio.dart';

class SleepAudioHandler extends BaseAudioHandler {
  SleepAudioHandler() {
    _layers.first.playbackEventStream.map(_toState).pipe(playbackState);
  }

  // Base uses one layer; the Pro mixer uses up to four.
  final List<AudioPlayer> _layers = List.generate(4, (_) => AudioPlayer());
  final _keepAlive = AudioPlayer(); // near-silent loop that keeps tracking alive on iOS
  Timer? _sleepTimer;

  static Future<SleepAudioHandler> start() async {
    final session = await AudioSession.instance;
    await session.configure(const AudioSessionConfiguration(
      avAudioSessionCategory: AVAudioSessionCategory.playAndRecord, // mic for sound events
      avAudioSessionCategoryOptions: AVAudioSessionCategoryOptions.mixWithOthers |
          AVAudioSessionCategoryOptions.defaultToSpeaker,
      androidAudioAttributes: AndroidAudioAttributes(
        contentType: AndroidAudioContentType.music,
        usage: AndroidAudioUsage.media,
      ),
    ));
    return AudioService.init(
      builder: SleepAudioHandler.new,
      config: const AudioServiceConfig(
        androidNotificationChannelId: 'sleep.audio',
        androidNotificationChannelName: 'Sleep sounds',
        androidStopForegroundOnPause: false, // tracking continues after audio stops
      ),
    );
  }

  Future<void> playLayer(int i, AudioSource source, {double volume = 0.8}) async {
    final p = _layers[i];
    await p.setAudioSource(source, preload: true);
    await p.setLoopMode(LoopMode.one); // gapless single-item loop
    await p.setVolume(volume);
    await p.play();
  }

  /// Base: AudioSource.asset('assets/noise/pink.wav')
  /// Pro:  LockCachingAudioSource(signedUrl) so it keeps working in Airplane mode.
  Future<void> startNoise(String asset) => playLayer(0, AudioSource.asset(asset));

  void startSleepTimer(Duration total, {Duration fade = const Duration(minutes: 2)}) {
    _sleepTimer?.cancel();
    final wait = total > fade ? total - fade : Duration.zero;
    _sleepTimer = Timer(wait, () => _fadeOut(fade));
  }

  Future<void> _fadeOut(Duration fade) async {
    const steps = 40;
    final start = [for (final p in _layers) p.volume];
    for (var s = 1; s <= steps; s++) {
      await Future.delayed(fade ~/ steps);
      for (var i = 0; i < _layers.length; i++) {
        await _layers[i].setVolume(start[i] * (1 - s / steps));
      }
    }
    for (final p in _layers) {
      await p.pause();
    }
    // Keep the process alive for overnight tracking without audible sound.
    await _keepAlive.setAudioSource(AudioSource.asset('assets/noise/silence.wav'));
    await _keepAlive.setLoopMode(LoopMode.one);
    await _keepAlive.setVolume(0.01);
    await _keepAlive.play();
  }

  @override
  Future<void> stop() async {
    _sleepTimer?.cancel();
    for (final p in [..._layers, _keepAlive]) {
      await p.stop();
    }
    await super.stop();
  }

  PlaybackState _toState(PlaybackEvent e) => PlaybackState(
        controls: [MediaControl.pause, MediaControl.stop],
        playing: _layers.first.playing,
        processingState: AudioProcessingState.ready,
      );
}
```

The Dart timer keeps firing in the background because the audio session keeps the process running. Explain the keep-alive loop in your App Review notes: it exists so the sleep tracker the user started can finish.

### Code: HealthKit and Health Connect sync (Dart)

The `health` package reads and writes both stores with one API. Type names vary slightly between package versions; check the version you pin.

```dart
import 'package:health/health.dart';

class HealthSync {
  final _health = Health();

  static const _read = [
    HealthDataType.SLEEP_IN_BED,
    HealthDataType.SLEEP_ASLEEP,
    HealthDataType.SLEEP_AWAKE,
    HealthDataType.SLEEP_DEEP,
    HealthDataType.SLEEP_REM,
    HealthDataType.SLEEP_LIGHT,
    HealthDataType.STEPS,
  ];

  Future<bool> connect() async {
    await _health.configure();
    return _health.requestAuthorization(
      _read,
      permissions: _read.map((t) => t == HealthDataType.SLEEP_ASLEEP
          ? HealthDataAccess.READ_WRITE
          : HealthDataAccess.READ).toList(),
    );
  }

  /// Import last night's wearable data, if any, into stage_sample.
  Future<List<StageSample>> importNight(DateTime start, DateTime end) async {
    final points = await _health.getHealthDataFromTypes(
      types: _read.where((t) => t != HealthDataType.STEPS).toList(),
      startTime: start.subtract(const Duration(hours: 2)),
      endTime: end.add(const Duration(hours: 2)),
    );
    final cleaned = _health.removeDuplicates(points)
        // Skip what we wrote ourselves, so phone data doesn't count twice.
        .where((p) => p.sourceId != 'com.sleepwell.app')
        .toList();
    return cleaned.map(StageSample.fromHealthPoint).toList();
  }

  /// Write the phone's own estimate so other apps can see it.
  Future<void> exportSession(SleepSession s) async {
    if (s.source != SleepSource.phone) return;
    await _health.writeHealthData(
      value: s.asleepMinutes.toDouble(),
      type: HealthDataType.SLEEP_ASLEEP,
      startTime: s.sleepOnset,
      endTime: s.finalWake,
    );
  }
}
```

Run `importNight` when the morning summary opens, and in a background fetch (iOS `BGAppRefreshTask`, Android WorkManager) so the score is ready before the user looks.

### Code: Android overnight foreground service (manifest)

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_HEALTH" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.HIGH_SAMPLING_RATE_SENSORS" />
<uses-permission android:name="android.permission.health.READ_SLEEP" />
<uses-permission android:name="android.permission.health.WRITE_SLEEP" />

<service
    android:name=".tracking.SleepTrackingService"
    android:exported="false"
    android:foregroundServiceType="health|microphone|mediaPlayback" />
```

Ask users to exempt the app from battery optimization only after the first night fails, with a one-screen explanation; asking up front hurts trust and is not required for a foreground service.
