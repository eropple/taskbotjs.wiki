So you've decided to support TaskBotJS and ensure it's future by signing up for
[[TaskBotJS Pro or Enterprise|-Go-Pro]]. That's awesome, and thank you either
for pulling the trigger already or being interested in doing so. Here's what
you'll need to know.

# Purchasing Access #
Access to TaskBotJS Pro or Enterprise can be purchased through a Stripe
subscription; Pro is $895 per year.

Once you've purchased a year's license, you'll be provisioned with a GitLab
account on **[the internal project tracker]**, where you'll be able to see the
Git history of Pro or Enterprise respectively. You'll also be able to file
issues related specifically to Pro concerns there. We use GitLab's confidential
issues feature as our primary support channel; by creating a confidential issue
and marking it as a request for support, you'll immediately get my attention.
This account is _per licensee_; your company gets a single account for every
concurrent subscription to TaskBotJS, so be sure to have a good way to save its
credentials.

Once you have access to GitLab, you will be able to create a Personal Access
Token. This GitLab API token is important because it allows access to the
**private NPM registry**, where `@taskbotjs-pro/client` and friends all live.
This GitLab token will be the authentication password given to the NPM registry,
as discussed in the next section.

# Using TaskBotJS Pro In Your Workflow #
Private NPM registries are a new thing to a lot of folks, so we'll briefly go
over how to access our packages.

First: _it is a bad idea to reply on my private NPM registry for everyday work_.
That's not to say that I won't maintain it or that you're likely to have it go
down on you, but having every customer's developers regularly pummel the
registry server isn't great for anyone. On top of that, while devops is my day
job, everybody _does_ make mistakes and that's not just me--that's
NPM-the-company just as well. (Remember the `left-pad` disaster?) Instead, your
company really should have a private NPM mirror. I run [Verdaccio], and in fact
the software serving the TaskBotJS Pro registry is exactly that, but you can
also use [Gemfury] or a similar third party to act as an intermediated cache
between you and the scary outside world of network outages and pulled packages.
It'll also make breaking your own software into composable chunks a good bit
easier when you don't have to pull commits from Git or whatever. It's just a
better choice all around.

But, for a second, let's assume you aren't using a private NPM cache and you're
going to read directly from the TaskBotJS registry, which lives at
`npm.edboxes.com`.

`npm` (the binary; `yarn` too) have the concept of scoped packages. By using an
`.npmrc` file, we can specify a registry specifically for a given scope--in our
case, `@taskbotjs-pro` or `@taskbotjs-ent`. These files can live in your home
directory or in the project directory, with more specific ones overriding less
specific ones--pretty standard stuff.

Generally speaking, teams I've worked with have had good success with storing
these in projects themselves; a new developer comes onboard, pulls the project,
and everything works as expected. It maps pretty similarly to how one would use
`source`s in a Ruby `Gemfile`. Your `.npmrc` file shold look something like
this:

```
always-auth=true
registry=https://npm.edboxes.com/
//npm.edboxes.com/:_authToken=GITLAB_PERSONAL_ACCESS_TOKEN
```

(Please note that the trailing slash is _required_, otherwise `yarn` might have
a sad.)

`GITLAB_PERSONAL_ACCESS_TOKEN` is big and full of capital letters, but it's
the straw that stirs the drink here. By fetching a Personal Access Token from
your GitLab account and passing it as the auth token here,

# Ending Use of TaskBotJS #
Should you wish to stop using TaskBotJS Pro or Enterprise, you'll still retain
access to the GitLab server and to the private NPM registry until the end of
your current year's subscription.

# Nonpayment #

[the internal project tracker]: https://projects.edboxes.com

[verdaccio]: https://www.verdaccio.org/

[Gemfury]: https://gemfury.com/
