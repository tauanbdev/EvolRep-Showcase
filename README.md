# EvolRep

**An offline strength training log for lifters who want to see what changed between workouts.**

[Product walkthrough](#one-set-three-views) · [Engineering](#engineering) · [Source evaluation](#source-evaluation)

![EvolRep monthly and annual recaps, journal, calendar, workout report, development tools and TypeScript date helper](clipboard.png)

## One set, three views

In this demo, a lifter completes eight bench press reps at 30 kg. That adds **240 kg of training volume** to the month. The same workout answers three different questions.

| Question | View | What the lifter sees |
| --- | --- | --- |
| What did I train? | Journal | Workout A, tagged Chest, with the session details one tap away. |
| When did I train? | Calendar | A marker on December 29 that opens the day's entry. |
| How consistent was I? | Report | One workout in seven days, up one from the previous period. |

The screens show synthetic data from a short automated session. The zero-minute duration reflects how quickly the test finished.

### Interface design

The journal puts the workout name first. The calendar keeps the selected date and its entry on the same screen. In the report, a large count and a labeled bar communicate frequency without relying on color alone.

Manrope is the app typeface. The default dark theme uses coral `#FF7554` for actions and selected states, cream `#FAF7F3` for primary text and charcoal `#19181C` for panels over `#0C0B0E`. The interface also supports a light theme.

## White-label preview

![EvolRep and Atlas Fit showing the same workout](EvolRep-vs-AtlasFit.png)

Atlas Fit is a fictional brand used to test how one codebase supports two identities. Compare the logos, colors and coach labels above. The exercise, set structure and navigation remain the same.

## Engineering

[How offline edits are reconciled](SYNC.md) covers a set edited on two devices and explains when a conflict requires a choice.

React Native 0.81.5 and React 19.1 render the interface. Expo SDK 54 provides platform services. TypeScript models plans, sessions and sets. The offline build can record and review workouts without an account.

```mermaid
flowchart TD
  A[Workout plan] --> B[Active session]
  B --> C[Completed sets]
  C --> D[Session history]
  D --> E[Journal and calendar]
  D --> F[Reports and recaps]
  D <--> G[Storage adapter]
  G --> H[Native SQLite]
  G --> I[Offline web localStorage]
```

### Keeping a late workout on the right day

A workout at 11:30 pm in Fortaleza can fall on the next day in UTC. The calendar needs the date the lifter sees on the device. This excerpt from `src/domain.ts` builds a sortable local key.

```ts
export const day = (n: number) => {
  const d = new Date(n);
  return [
    d.getFullYear(),
    String(d.getMonth() + 1).padStart(2, "0"),
    String(d.getDate()).padStart(2, "0"),
  ].join("-");
};
```

The helper uses the device's current time zone. A timestamp viewed after travel can therefore map to a different day. Preserving the original training date across time zones would require storing that context.

### A performance decision

The trainer workspace originally aggregated every trainee's history before selecting a page. Selecting the page first reduced local p95 query time from **246.7 ms to 15.9 ms** in the beta audit. The benchmark used 1,000 synthetic profiles with 32 records each and excluded network latency. It measures one query under controlled conditions. It does not establish production capacity.

### Verification

| Check | Evidence for 2.10.0-beta.2 |
| --- | --- |
| Node.js test runner | 121 passed, 0 failed |
| TypeScript and ESLint | No errors reported |
| Playwright and axe-core | 25 English views at 390 × 844 in offline Chromium, no violations reported under the selected rules |

The browser scenario starts a workout, records a set, finishes the session and reopens history. Automated checks cover selected states. Manual accessibility review, physical device testing and iOS release validation remain open.

### Release history and next steps

The beta.1 baseline had 117 tests. Beta.2 expanded the suite to 121 and introduced paginated trainee search and period summaries. The next milestones are professional review of exercise content, rights clearance for exercise media and testing against an isolated staging service.

The private 4.7 snapshot later passed 142 Node tests in a local run. This check covers application logic and does not establish device or store readiness.

## Source evaluation

EvolRep is a **pre-release product**. The full source, installers, private backend configuration and exercise media are excluded from this showcase. The offline demo does not process payments or provide a live coaching service.

Teams interested in a source acquisition or a custom edition can request a private walkthrough. A review can cover build reproducibility, storage, branding scope, third-party rights and acceptance tests. Distribution, support and licensing terms require separate agreement.

**[Request a private walkthrough](https://github.com/tauanbdev/EvolRep-Showcase/issues/new?title=Private%20walkthrough%20request)** · Share only your intended use and a public business contact. Keep personal records, credentials and security reports out of public issues.

## Creator

[Tauan Barbosa](https://github.com/tauanbdev) brings graphic design, branding and motion design to software development. EvolRep connects those disciplines through a consistent visual language for training, navigation and progress tracking.

