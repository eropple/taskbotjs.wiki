TaskBotJS's open-source project is my primary aim, and providing a quality offline
jobs processor is worth it to me on its own (because, hey, I can use it!).
However, it's been a nontrivial amount of work to build it and supporting a
community is (going to) be a challenge if-slash-when TaskBotJS becomes the
successful project I think it can be. And there are features that become only
really relevant later in a project's lifecycle.

So let's talk about **TaskBotJS Pro** and **TaskBotJS Enterprise**. These two packages
exist to enable larger businesses to avoid implementing common but relatively
finicky tasks that are more important at a larger scale. It isn't a
hard-and-fast rule, but I like to think of TaskBotJS Pro as giving _developers_
more options for powerful, flexible jobs and TaskBotJS Enterprise giving
_administrators_ more options for safely, reliably, and securely running those
jobs.

TaskBotJS Enterprise will be available in 2018. If you'd like to be notified when
it's released, please feel free to [get in touch]; not only will I then be able to
let you know, but you'll be able to check out early versions and help decide the
order and priority of new features.

|                                     | Open Source     | Pro                      | Enterprise                  |
| ----------------------------------- | --------------- | ------------------------ | --------------------------- |
| **Audience**                        | Small Projects  | Small Businesses         | Medium to Large Businesses  |
| JS/TypeScript support               | ✓               | ✓                       | ✓                           |
| [[Immediate jobs\|User's-Guide-04:00-Defining-and-Sending-Jobs]] (`performAsync`)    | ✓               | ✓                       | ✓                           |
| [[Scheduled jobs\|User's-Guide-04:01-Scheduled-Jobs]] (`performAt`)       | ✓               | ✓                       | ✓                           |
| Job prioritization with queues      | ✓               | ✓                       | ✓                           |
| Configurable job retry on failure   | ✓               | ✓                       | ✓                           |
| Custom plugins                      | ✓               | ✓                       | ✓                           |
| JSON Logs                           | ✓               | ✓                       | ✓                           |
| [[Web UI\|User's-Guide-06:01-The-Web-UI]]                              | ✓\*             | ✓\*                     | ✓\*                         |
| [[Batching/Orchestration\|User's-Guide-04:03-Pro:-Batch-Jobs]]              |                 | ✓                       | ✓                           |
| [[Safer queueing\|User's-Guide-04:02-Pro:-Safer-Queueing]]                   |                 | ✓                       | ✓                           |
| Per-Worker Metrics                  |                 | ✓                       | ✓                           |
| [[Time-Limited/Expiring Jobs\|User's-Guide-04:04-Pro:-Time-Limited-Jobs]]          |                 | ✓                       | ✓                           |
| [[Graceful Termination\|User's-Guide-06:02-Enterprise:-Graceful-Termination]]                |                 |                         | ✓                           |
| [[Recurring Jobs/Cron Jobs\|User's-Guide-04:05-Enterprise:-Cron-Jobs]]            |                 |                         | ✓                           |
| [[Unique Jobs\|User's-Guide-05:02-Enterprise:-Unique-Jobs]]                         |                 |                         | ✓                           |
| [[Argument Encryption\|User's-Guide-05:03-Enterprise:-Argument-Encryption]]                 |                 |                         | ✓                           |
| **License**                         | LGPL 3.0        | Commercial              | Commercial                    |
| **Support**                         | None        | Email                       | Email (priority)              |
| **Pricing**                         | Free            | $895/year†              | $1895/100 workers/year‡       |
| **Payment Methods**                 | n/a             | Credit card             | Credit card, invoice          |
| **Availability**                    | Right now!      | Right now!              | Coming soon                   |

- **\***: The Web UI at each level expands in functionality to match the tier of
  server. (They're different packages.)
- **†**: the Pro version may be used on an unlimited number of servers with an
  unlimited number of processes.
- **‡** TaskBotJS is tunable to allow for a maximum number of in-flight workers.
  Each TaskBotJS Enterprise license entitles the purchaser to run 100 workers
  across any number of processes. (At default levels, this is 5 processes.)

These licenses are _non-transferable_ and must be used by the purchaser. If you
and your company would like to use TaskBotJS Enterprise in an embedded or an
on-site-deployment capacity, feel free to [email for a quote].

[email for a quote]: mailto:ed@tracecomplete.com

[get in touch]: mailto:ed@tracecomplete.com
