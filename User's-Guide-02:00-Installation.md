TaskBotJS uses standard NPM packages under the `@taskbotjs` namespace.
[[TaskBotJS Pro and TaskBotJS Enterprise|-Go-Pro]] use standard NPM packages
under the `@taskbotjspro` or `@taskbotjsent` namespaces; upon purchase you'll be
provided details on how to access the private NPM registry from where TaskBotJS
Pro and TaskBotJS Enterprise are served.

If you'd like to see a reasonably close example of what we're going to be doing
here, you can look in the `/example` folder. **Please note:** That example
requires the use of [Vagrant] and requires the [vagrant-hostsupdater] plugin
to set up the hard-coded domain to the Redis server. Otherwise, you can fiddle
with its configuration file.

## A Note About TypeScript ##
TaskBotJS is, despite the name, written in TypeScript. Having a type system that
tries to do the metaphorical equivalent of keeping me from going out the front
door with my fly unzipped is pretty important to me. Of course, JavaScript
(specifically Node-flavored ES6) is a first-class citizen, and any issues--which
I don't expect but certainly might crop up--with any reasonably standard and
modern permutation of ES6 and Node (Node 8 LTS, for sure) should work.

So let's get to it with the usual by installing the core libraries that you'll
need to reference directly in your own projects:

- `@taskbotjs/client` for defining jobs
- `@taskbotjs/service` for running jobs
- `bunyan` for providing TaskBotJS its logger
- `bunyan-prettystream-circularsafe` (maybe) if you want some human-readable
  logs in development/test

(There are also `@taskbotjs/panel`, `@taskbotjs/webui`, and `@taskbotjs/webapi`, but
the web panel is run as a separate application.)

You might also want the [`luxon`] library, which provides a way nicer `DateTime`
class than JavaScript's `Date`; TaskBotJS can work with either, but if you want to
easily specify a date for `performAt` or create a backoff strategy, I find it's
easier to do with `luxon`.

```bash
npm install --save @taskbotjs/service @taskbotjs/client bunyan bunyan-prettystream-circularsafe
# and, if you're using TypeScript
npm install --save-dev @types/bunyan
# or! (I usually use yarn but I'll try to remember to include npm instructions)
yarn add @taskbotjs/service @taskbotjs/client bunyan bunyan-prettystream-circularsafe
yarn add --dev @types/bunyan # for TypeScript
```

We'll cover actually configuring TaskBotJS in the next section, but just, for now, let's
set up a `scripts` entry for the TaskBotJS server so that your friendly admin (who may
be you yourself!) can just give `systemd` or Docker or whatever a one-liner to
get started:

```json
{
  "scripts": {
    "worker": "--config-file ./cfg/taskbot.js"
  }
}
```

Now, once configured in [[the next section|User's-Guide-03:00-Configuration]], you'll
be able to just run `yarn worker` and start the TaskBotJS consumer.

[Vagrant]: https://www.vagrantup.com/
[vagrant-hostsupdater]: https://github.com/cogitatio/vagrant-hostsupdater
[`luxon`]: https://moment.github.io/luxon/
