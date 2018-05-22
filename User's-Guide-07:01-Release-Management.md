Because, as mentioned elsewhere, a big part of my consulting practice revolves
around devops and building reliable systems, I am a _big fan_ of measured,
predictable, sensical release management and application cycles.

Here you'll find our release policies and information related to them.

One quick note: below you'll see references to `@taskbotjs/service` and other
packages. Except where differences are noted, the same behavior--same release
cycles, etc.--will be made available when you are using the TaskBotJS Pro
packages under `@taskbotjs-pro` or the enterprise packages under
`@taskbotjs-ent`.

## Semantic Versioning ##
[Semantic versioning] allows us to look at a package version at a glance and
determine what that we care about has changed from version to version. More
details at the link, but if we have a version string `X.Y.Z`:

- A change to `Z` means "this is a bug fix," and should be generally safe to
  upgrade to (with the caveat, of course, that new bugs might be introduced).
- A change to `Y` means "new features were added; bug fixes may be part of the
  release," and should be safe to upgrade to in all circumstances but does
  necessarily have some additional risk; new features may interact with old
  features in unexpected ways given your use case and so some minor testing is
  recommended.
- A change to `X` means "we have broken the contract of one or more APIs in the
  code." TaskBotJS has changed in a meaningful way. Your application may be
  safe, and of course I'll do my best not to break existing code that consumes
  TaskBotJS, but it would be irresponsible not to tell you to test major-version
  changes before you do anything you might regret with them.

In addition, [prerelease versions] are specified with a `-foo` suffix. We will
use `-alpha` for as-things-go releases, on an informal basis when new code is
committed and is in an operable, but not guaranteed, state. Release candidates
will be labeled `-rc.1`, `-rc.2`, and so on.

After a new release, all package versions in `master` will be updated to a
version of `X.Y.Z-next`. This should _not_ be taken as indicative that the next
release will be a patch release and new features may hit `master` that would
otherwise violate semantic versioning. `-next` versions will never be uploaded
to NPM. Once the next version is determined, the version will then be changed
to `alpha`.

## Release Synchronization ##
`@taskbotjs/service` and `@taskbotjs/client` will _always_ be released in tandem
and for optimal use they should use identical versions. As there's no direct
connection between the server and client, and instead they go through Redis,
older clients _on the same major version_ should work correctly. There is
explicitly no guarantee that older clients on an older major version will work
correctly (or at all).

Of course, modern environments usually imply rolling restarts, and so
heterogeneous versions are inevitable. But _try to minimize them_; it's
impossible for me to build a test matrix for the kind of wide-ranging setups
that TaskBotJS is likely to be used in and so this is where personal judgment
has to come into play. At no point do I support running clients newer than the
running service, and only suggest its possibility within the same major version.
A newer client that only has bug fixes, or a newer client that has a minor
version bump but does not use new features, should be fine, but it would make me
uncomfortable to have to own that. A newer client that uses new features is, of
course, in undefined territory.

I recommend, and will only recommend, shutting down all of your workers when
performing a major version update. I know it's a pain. I don't expect to need
many of them.

`@taskbotjs/webapi`, `@taskbotjs/webui`, and `@taskbotjs/panel` will be released
alongside new versions of the service and client. As it's a peripheral service
in most ways and most uses of the web panel will be reading rather than writing
it should generally be okay to upgrade these within a major version family at a
slightly slower cadence, but of course you'll see the most benefits by uprgading
them in tandem, too.

## Your `package.json` File ##
Your TaskBotJS dependencies should indicate the level of risk you're comfortable
with taking. Consider the idea that we are on version `1.2.3`. (And as this is
mostly "how to configure dependencies in `package.json`, I apologize if this is
review.)

- **If you are happy with where you are right now,** pin that dependency. Use
  `1.2.3` for all of your TaskBotJS dependencies.
- **If you trust me to push bug fixes without you opting-in explicitly**, use
  the patch-only modifier, the tilde, and use the dependency version `~1.2.3`.
- **If you trust me to push new features without explicit opt-in**, use the
  minor-only modifier, the caret, and use the dependency version `^1.2.3`.
- **Don't use `latest` under any circumstances.** I may be sympathetic if
  `latest` bites you, but I will not be helpful.

We're going to follow semantic versioning, but it's important to state it
firmly: you shouldn't trust me more than you trust your own build pipeline.  Use
those `yarn.lock` files the way they're meant to be used! Don't YOLO new
versions of TaskBotJS into an environment where you'll regret it. Make sure your
tests validate the output of your application even after automatic release
promotion.

## Security Notifications ##
The nature of TaskBotJS makes it fairly unlikely that downstream users are
likely to need to deal with security issues related to it. But we've said that
about a lot of software in the past. There's a balance to be struck between
quietly addressing security issues before people who might exploit them do, and
the possibility that people who would want to exploit them already have access
to it. So the TaskBotJS security posture is as such:

- If the risk is reasonably low _or_ there is a reasonably practicable
  mitigation that can be put in place while waiting for a security patch, the
  issue shall be publicized (method TBA--Twitter, mailing list, whatever) along
  with the mitigation.
- If the risk is more significant and there is no reasonable mitigation that can
  be put in place while waiting for that patch, then TaskBotJS Pro and TaskBotJS
  Enterprise customers will be alerted either when a patch is in testing or 7
  days after I've been made aware of the vulnerability, whichever comes first.
  The vulnerability will then be publicized when the patch is available to the
  open-source version or 14 days after I've been made aware of the
  vulnerability, whichever comes first.

**If _you_ have discovered a security issue that you believe needs to be dealt
with out-of-band, please [get in touch] directly.** I'm not a big company, I'm
not going to beat you over the head with responsible disclosure or anything
similar, but I'll be responsive, I'll get a fix out there promptly, and I'll
happily credit you for your discovery in the changelog. If we ever cross paths,
I'll buy you a beverage of your choice. (None of this is going to be making
enough money to be putting in place a reasonable bug bounty program, sorry, but
I'm happy to plug any write-ups you may put together about the discovery of a
vulnerability.)

## Backports ##
TaskBotJS will probably not release at a rapid cadence once the initial "what
are people using it for and how is it reacting unexpectedly?" period is over. To
this end, until further notice, users should _only_ expect significant bug fixes
to be applied to the current-most major/minor version of TaskBotJS, TaskBotJS
Pro, and TaskBotJS Enterprise. If reasonably straightforward and there is
significant demand I may take the additional time to cut a point release of the
prior major (but not minor) release that incorporates bug fixes, especially just
after a new major release, but this isn't something you should count on. Try to
keep updated.

Purchasers of TaskBotJS Enterprise who need backport guarantees in order to
conform with their software development life cycle should [get in touch].

## Deprecation ##
Adding new features to TaskBotJS will be done sparingly and with forethought,
but sometimes things might just be a bad idea. Any deprecated features _will
not_ be removed for _two_ major versions after its deprecation, e.g., a feature
deprecated in `1.1.5` will be at the earliest removed in `3.0.0`. Should a
deprecated feature survive to a new major version, it follows then that it will
survive to the next major version.

[Semantic versioning]: https://semver.org

[prerelease versions]: https://semver.org/#spec-item-9

[build metadata]: https://semver.org/#spec-item-10

[get in touch]: ed@tracecomplete.com
