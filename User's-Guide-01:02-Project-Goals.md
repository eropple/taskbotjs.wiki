## What TaskBotJS Is ##
### ...a simple, reliable API way to run background/offline jobs in Node ###
This seems self-explanatory, right? Most nontrivial projects have online
problems, usually where a human is waiting at the other end, and offline
problems, where completion of a task can be somewhat delayed and handled later.
Commingling these two kinds of problems often means you're gonna have a bad
time.

TaskBotJS defines a simple interface for defining and dispatching jobs, while
providing a server component that does the heavy lifting of executing those jobs
and handling failures intelligently.

### ...fast enough ###
TaskBotJS, when running locally on a midrange MacBook Pro and consuming no-op
jobs, can consume and complete something like 300 jobs/second off of a Redis
instance. I say "something like" because I honestly have not spent time
benchmarking it past that point because until you're dealing with tens or
hundreds of thousands of jobs _it's just not going to be the bottleneck_. Like
almost all Node code, you're probably going to be waiting on I/O a lot and
waiting on a crunchy database job or a file download from S3 is going to
outstrip any improvements we might make to performance. As such, I think that
TaskBotJS is fast enough--and it's more pleasant to use.

### ...built by a devops engineer to make your devops people happy ###
I'm a software developer--but my primary line of business is [devops
consulting]. So when I write software, my first question is usually "how much of
a pain is it going to be to actually run this on a regular basis?". Does it play
nicely with your configuration management stuff? Can you put it in a Docker
container without wanting to visit me to throw rocks at me? Can you figure out
what's actually happening in your environment without putting on a hard hat and
going _spelunking_? That kind of thing.

So, to that end, TaskBotJS is built to be run by people who have better things to
do than worry about it. TaskBotJS uses Redis as a job queue, which is pretty well
understood these days and while it has scaling limitations they're very high for
the 50%, 90%, and probably even 98% cases. The TaskBotJS service itself is
stateless and can be parallelized however you'd like: Kubernetes, auto-scaling
groups, whatever. Its configuration is just JavaScript, so you can source it
from wherever you want: environment variables, inline, and so on. And logging is
handled through Bunyan, so you get structured JSON logs in production that feed
into ElasticSearch or CloudWatch Logs or whatever.

## What TaskBotJS Isn't ##
### ...an only-once job queue ###
TaskBotJS makes a very specific guarantee when executing jobs. It will execute jobs
**at least once** unless TaskBotJS itself crashes during the execution of a job in
a way where it can't recover enough to record its failure. (If you'd like to
hedge against TaskBotJS crashes, [[the Pro version|-Go-Pro]] offers reliable
queueing at a small performance cost.)

"At least once," though, doesn't mean "once". It might mean "twice". It might mean
"thirty-five times." And to that end, well-designed jobs will be idempotent, or at
least will avoid undesired effects when a given job is run more than once.

### ...hosted in your web server's process ###
One of the bigger demerits of the other existing Node job queues, to me, is that
the examples for many of them are run in the same process as your web server.
This seems like a really bad idea to me, for a few reasons:

- Anything that potentially takes time away from answering HTTP requests is to
  be regarded with extreme suspicion.
- If you manage to take down the job processor, is it going to take down your
  web server, too? How do you recover the job processor without killing the web
  server?
- Admittedly anecdotally, developers seem to run into memory and other issues
  more often in code that isn't just "HTTP plumbing"--firewalling off that kind
  of code from the web server addresses the concerns of the first two points.

Because TaskBotJS is written in a fairly straightforward way, you totally _could_
run the `Server` inside of your web process. But it's probably not a great idea.

### ...for pre-ES6 projects ###
It's almost certainly possible for TaskBotJS to be used with pre-ES6 projects, and
TaskBotJS in fact targets ES5 (for a few different reasons), but I think you should
be writing Node-based code according to more modern practices. If you understand
ES6, you can probably use TaskBotJS on earlier projects--after all, ES6 classes are
basically a constructor function and we tag "static properties" on them in much
the same way--but it is not an encouraged path.

To that end, TaskBotJS enthusiastically supports ES6 and TypeScript. I have plans
to also support Flow eventually via [flowgen] or similar. Support for tools like
ClojureScript that do not materially impact the use experience for ES6 and
TypeScript would be enthusiastically received.

[devops consulting]: https://edboxes.com

[flowgen]: https://github.com/joarwilk/flowgen
