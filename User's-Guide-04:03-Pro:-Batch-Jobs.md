**This is a feature of [[TaskBotJS Pro|-Go Pro]].**

It's often the case that one task depends on the prior successful completion of
one or more tasks. Orchestrating these tasks from inside of other tasks can be
tricky without an external store of state, and even then it can be troublesome.
TaskBotJS Pro supports **batch jobs** to help make this easier for developers. A
batch specifies a number of jobs and the relationships between them. Any job in
the set can depend on any number of other jobs. TaskBotJS will figure out the
dependency chain for the entire batch, parallelize execution where possible, and
will halt execution if a job fails.

In addition to running batches, batches are able to set a _fail job_. If the
batch fails due to an errored or expired job, the fail job will be queued to
run.

There are a few caveats to keep in mind:

- For obvious reasons, cyclic dependencies will cause a batch to be rejected.
- Chained jobs necessarily increases the amount of time that the jobs will be
  waiting before they are run. Stale data in job arguments is ever more of a
  problem here. As described elsewhere, it's best to have these jobs use
  reference IDs and look up the data they need in a different datastore rather
  than store the data as arguments to the job.
- Options can be set for jobs in batches much as they can be done for other
  jobs, but the interaction between those jobs can be strange. In particular,
  while it's possible to make a job
  [[expiring|User's-Guide-04:04-Pro:-Time-Limited-Jobs]], the unpredictable
  nature of timing these jobs might bite you.
- Fail jobs will be _started_ after the first job that fails in a batch. They
  are not guaranteed to run after all batch jobs currently in-flight. If you run
  the example, you're likely to see `TriggeredOnFailJob` finish its run,
  followed by a number of `FirstStageJob` and `FirstStageJob2` jobs. A common
  pattern I've used in the past is use the fail job to schedule another job; and
  making fail jobs natively schedule-able is a near-future todo.
- Currently TaskbotJS doesn't have a good way to expose _plugin_ events to be
  consumed by other plugins, and so triggering events off of a failed batch is
  not really an option. Adding a plugin-friendly event bus is a todo.
- Batches are comparatively I/O-heavy for Redis; while they should scale easily
  to most reasonable workloads, large numbers of batches may cause a bit of a
  thundering herd effect on the Redis cluster. If your workloads are less
  time-critical and you have many jobs in flight, it may be worth tuning the
  batcher plugin's poll frequency to avoid hammering the Redis queue too hard.
- It should be rare, but _extremely_ large batches with large numbers of
  dependency links might cause some throughput issues--resolving thousands of
  edges in the graph isn't the fastest thing in the world.

I have some plans around better distributing the load of batch resolution to
multiple nodes, which should help address the latter two problems.

## Using Batches ##
Batches are created from the `BatchDispatch` object. The code segment before
is from the TaskBotJS Pro version of the example project.

```ts
(async () => {
  while (true) {
    const batch = new BatchDispatch();

    // Two sets of independent jobs, unrelated to one another. We'll
    // then add dependencies based on them.
    const numFirst = chance.integer({ min: 3, max: 8 });
    const numFirst2 = chance.integer({ min: 2, max: 4 });
    const firstJobs: BatchDispatchJob[] = [];
    const firstJobs2: BatchDispatchJob[] = [];
    for (let i = 0; i < numFirst; ++i) {
      const job = batch.add(FirstStageJob, [], i);
      firstJobs.push(job);
    }

    if (chance.integer({ min: 0, max: 9 }) === 0) {
      batch.addWithOptions(BatchFailJob, { maxRetries: false }, []);
    }

    for (let i = 0; i < numFirst2; ++i) {
      const job = batch.add(FirstStageJob2, [], i);
      firstJobs2.push(job);
    }

    // second stage jobs rely on all FirstStageJobs being done.
    const numSecond = chance.integer({ min: 4, max: 8 });
    const secondJobs: BatchDispatchJob[] = [];
    for (let i = 0; i < numSecond; ++i) {
      const job = batch.add(SecondStageJob, firstJobs, i);
      secondJobs.push(job);
    }

    // the wrapup job relies on all FirstStageJob2's and on SecondStageJob.
    batch.add(WrapUpJob, _.concat(firstJobs2, secondJobs));

    // If the batch fails, run this job. It can take a set of args. The
    // failing batch's ID will be appended as the final argument to the
    // job.
    batch.setFailJob(TriggeredOnFailJob);

    await clientPool.use((taskbot) => taskbot.batches.perform(batch));

    const sleepTime = Math.max(1, chance.normal({ mean: 4000, dev: 1000 }));
    logger.trace({ sleepTime }, "sleeping.");
    await sleepAsync(sleepTime);
  }
})();
```

This batch will do some not-rocket-science stuff:

- It'll queue between 3 and 8 instances of `FirstStageJob`.
- It'll queue between 2 and 4 instances of `FirstStageJob2`.
- There's a 10% chance of queueing a `BatchFailJob`, which in this case just
  throws an error.
- It'll queue between 4 and 8 instances of `SecondStageJob`, which will not be
  queued for execution until all instances of `FirstStageJob` have successfully
  completed.
- It'll queue one instance of `WrapUpJob`, which will run when all instances of
  `FirstStageJob2` and `SecondStageJob` (which, transitively, includes all
  instances of `FirstStageJob`) have completed.
- If the batch fails (if `BatchFailJob` was queued, basically), it'll run
  `TriggeredOnFailJob` with no arguments.

I've tried to design this for simplicity of operation. It's been useful to me in
production and it's integrated into [[the web UI|User's-Guide-06:01-The-Web-UI]].
I think you'll love it.
