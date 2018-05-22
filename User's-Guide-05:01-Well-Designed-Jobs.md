Doctor. Lawyer. Wall Street Kid.

Wait, no, not that kind of job. OK, so what makes for a good job in the
TaskBotJS pattern? What simple rules will make your life easier when you follow
them?

Let's discuss a few.

## At Least Once Delivery: Idempotent Jobs ##
TaskBotJS only makes at-least-once guarantees with regards to job execution.
When a job throws an error, it'll back off and retry later--which means that
everything up to the point of original failure will be re-executed. Re-runs
might be out of the developer's control, though; if TaskBotJS is shut down,
in-flight jobs are returned to the job queue (not put into a retry state) and
will be re-executed as if they'd never been run in the first place.

What this means is that your jobs need to be [idempotent]. The Wikipedia
description is good, but a little mathy--for our purposes, what we need to know
is that, whether a job is executed one or a billion times, the final state of
whatever you're working with, such as the state of the database, must remain the
same. This can be achieved either through checking for completion in the
database and then doing a no-op if it's already been done **or** through
ensuring that your code does the same thing every time. (Updating a value to 5
when it's already 5 doesn't hurt anything, right?)

This is a very project-dependent sort of thing and it's hard to provide hard and
fast guidelines, but an understanding of idempotency will help you out.

## No State in TaskBotJS: Use Your Data Store Instead ##
Redis performs best when dealing with small data sets, and passing into your
jobs large JavaScript arrays or objects could present a problem in the long
term. Doing so can also present a data integrity problem: the data passed to
your job arguments may become stale, having changed in the period of time
between the job being enqueued and the job being executed.

Instead, I recommend passing references. Pass user IDs, not user objects. Pass
item IDs, not items as JSON. Makes life a lot easier.

## Small Jobs, Best Jobs: Don't Do Too Much At Once ##
A common mistake, and I do it all the time when I'm hacking out a first pass of
a project, is to grab a whole bunch of disparate but similarly typed data and
perform an operation on all of them inside of a single job. And it's easy to do:
you just select a bunch of stuff, then you foreach over it and do your thing.

This can often be totally fine, and I'd never say it wasn't. But I've found over
time that the best way to ensure high throughput and minimize the incorrect or
unpredictable behavior resulting from a job failure is to use a job to instead
_locate_ all of the work that must be done, then queue separate jobs for each
one. Instead of pulling ten users from the database and foreaching over them to
send emails, queue a separate `SendEmailJob` for each one and pass the user's ID
as an argument. That way, if your SMTP server chokes when sending the email to
user F, users A through E don't get a _second_ email in their inbox.

A common reason for doing so much work all at once is because a later step is
dependent on having _all_ this work done before that later step runs. If you use
TaskBotJS Pro, [[batch jobs|User's-Guide-04:03-Pro:-Batch-Jobs]] are a clean and
a more reliable way to achieve that goal.

[idempotent]: https://en.wikipedia.org/wiki/Idempotence
