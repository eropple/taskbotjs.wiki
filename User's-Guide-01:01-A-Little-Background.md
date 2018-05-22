## A Little Background ##
Way back in the mists of time--April 2017 or so--I found myself getting into
JavaScript, mostly through the gateway drug of React Native. After getting out
of a pretty noxious frontend job a few years earlier I'd been on team Anything
But JavaScript, and the ways that ES5/ES6 and the tooling around Babel and
particularly TypeScript have made it all Not Awful in ways that I can get behind
now.

Fast-forward a few months and I'm working on a backend service. "Why not use
Node?", says I. Express is great, the OpenAPI tools are fine, all that. But,
coming from a Ruby background, my next question is "where's Sidekiq?". "How do I
not worry about long-running jobs?"

The answers were...depressing. No shade thrown at the authors of Kue and Bull
and `node-resque`; I think they're good attempts at, in particular, a pre-ES5
style of building a job processor. But `node-resque` made me then ask "where's
Sidekiq" again, and...well...to the best of my knowledge? "There isn't one."

So I wrote one for my project. Then I kind of forgot about it.

Then, in spring of 2018, I encountered multiple folks, clients and otherwise,
who could really benefit from a good, idiomatic, hard-to-mess-up job handler.
This is what really exposed to me the ugly bits of Kue and Bull--they're in many
ways reasonable job queue primitives, but most people don't need primitives,
they need a well-considered tool that they can just jump in and work with.

And that's why now we have TaskBotJS as an LGPL 3.0-licensed project. I extracted
Workerhive (the WIP name at the time) from my code, converted it to TypeScript,
and added the fit-and-finish I was willing to put up with not having but
couldn't imagine making other people put up with. As I've started polishing
TaskBotJS for release I've extended it to create [[TaskBotJS Pro|-Go-Pro]], a release
more suited to environments at scale.

I hope it's of use to you. Let me know what you think!

-Ed Ropple, 7 May 2018
