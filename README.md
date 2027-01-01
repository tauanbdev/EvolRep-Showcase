# EvolRep

**Strength training for Android, iOS and the web**  
Closed beta · 2.12.0-beta.2 · Designed and developed by [Tauan Barbosa](https://github.com/tauanbdev)

EvolRep helps lifters follow a plan, record sets and see how their training changes over time. Coaches can assign routines and review progress. Athletes can keep logging without a connection and sync their records across devices when they sign in and reconnect.

[Workout journal](#one-set-three-views) · [White label](#white-label-preview) · [Engineering](#engineering) · [Private walkthrough](#source-evaluation)

## One set, three views

![Journal, training calendar and weekly report with sample data](en-flow.png)

In this demo, a lifter completes eight bench press reps at 30 kg. That adds **240 kg of training volume** to the month. The same workout answers three different questions.

| Question | View | What the lifter sees |
| --- | --- | --- |
| What did I train? | Journal | Workout A, tagged Chest, with the session details one tap away. |
| When did I train? | Calendar | A marker on December 29 that opens the day's entry. |
| How consistent was I? | Report | One workout in seven days, up one from the previous period. |

The screens show synthetic data from a short automated session. The zero-minute duration reflects how quickly the test finished.

### From the gym to the next session

The Holo movement guide shows an exercise alongside the routine. During training, the athlete records weight and reps and uses a rest timer. Afterward, the photo journal and measurements give context to changes in training volume.

## White-label preview

![Same bench press routine in EvolRep coral and Atlas Fit green](EvolRep-vs-AtlasFit.png)

Atlas Fit is a fictional brand used to validate customization. Both screens show the same six-exercise chest and triceps session in Portuguese. A brand profile changes the logo, accent color, coach name and app identifiers while the training logic stays shared.

## Engineering

![React Native, Expo, TypeScript, SQLite, Playwright and Node.js](stack.png)

React Native and Expo share a TypeScript domain model across platforms. Supabase supports authentication, cloud records and private media. Google sign-in is available in configured builds.

```mermaid
flowchart LR
 A[Workout session] --> B[Local history]
 B --> C[Journal and reports]
 B <--> D[Sync and conflict resolution]
 D <--> E[Supabase]
```

If two devices edit the same set, the app compares both records with the last synchronized version. [See the 60 kg example and conflict cases](SYNC.md).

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

### Beta validation

The 2.12.0-beta.2 source snapshot passed **142 Node.js tests** locally. Separate API checks used two test accounts to verify record isolation. Device-to-device sync, media deletion behavior and store readiness still require validation. Screenshots use synthetic data and illustrate selected flows from beta builds.

## Source evaluation

This public portfolio contains product visuals and engineering notes. The application source and backend configuration remain private. Commercial evaluation covers branded deployments, source acquisition, media rights and acceptance testing.

**[Request a private walkthrough](https://github.com/tauanbdev/EvolRep-Showcase/issues/new?title=Private%20walkthrough%20request)** · Share only your intended use and a public business contact. Keep personal records, credentials and security reports out of public issues.

## Creator

[Tauan Barbosa](https://github.com/tauanbdev) brings graphic design, branding and motion design to software development. EvolRep connects those disciplines through a consistent visual language for training, navigation and progress tracking.


