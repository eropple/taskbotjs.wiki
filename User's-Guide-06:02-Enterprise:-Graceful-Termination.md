**This is a feature of [[TaskBotJS Enterprise|-Go Pro]].**

TaskBotJS and TaskBotJS Pro will requeue any in-flight jobs in the event that
the server receives a shutdown signal from its process handler. It's possible,
then, that a job will be effectively completed (an email sent, for example) but
requeued to be sent again.

The chance of this happening is low. But it's significantly higher in
environments with very ephemeral and short-lived systems, such as in continuous
deployment environments. If the chance of having a job execute twice is one in a
million--well, as noted elsewhere in the wiki, for some people and organizations
[one in a million is next Tuesday].

TaskBotJS Enterprise offers the ability to enable _graceful shutdown_. Instead
of prioritizing quick shutdown so as to be able to stand back up with a new
release, graceful shutdown ensures that all jobs complete before the service
terminates. This is particularly useful in environments with flexible deployment
logic, such as a rolling-deployment Kubernetes or Capistrano setup; the deployer
can wait on one machine to gracefully shut down, then move onto the next, _or_
(if your environment has the CPU and memory headroom) gracefully terminate all
instances and spin up new ones simultaneously.

## Configuring Graceful Shutdown ##
TODO

[one in a million is next Tuesday]: https://blogs.msdn.microsoft.com/larryosterman/2004/03/30/one-in-a-million-is-next-tuesday/
