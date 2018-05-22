The [[TaskBotJS client|User's-Guide-04:00-Defining-and-Sending-Jobs]] allows a
user to schedule a job some time into the future. It's used by passing to
`taskbot.performAt` (or `taskbot.performAtWithOptions`, similar to the
`taskbot.performAsyncWithOptions` method) what TaskBotJS calls a `DateLike`. All a
`DateLike` really is under the hood is anything that'll pass a millisecond
timestamp when `valueOf()` is called. Or, for our TypeScript users:

```ts
export type DateLike = Date | DateTime | { valueOf(): number };
```

This includes the JavaScript `Date` class as well as the `DateTime` class out of
[`luxon`]. (This means that `Date | DateTime` is thus superfluous, but allows for better
autocomplete.) So we'll do something like this:

```ts
import { DateTime } from "luxon";

// ...

const t = DateTime.utc().plus({ seconds: 15 });
await clientPool.use(async (taskbot) => {
  taskbot.performAt(t, FutureJob);
});
```

Every TaskBotJS service polls, at a configurable rate, for scheduled jobs; when a
scheduled job is found it will be predictably enqueued.

[`luxon`]: https://moment.github.io/luxon/
