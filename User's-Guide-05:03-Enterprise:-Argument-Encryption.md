**This is a feature of [[TaskBotJS Enterprise|-Go Pro]].**

I don't, as a rule, recommend that TaskBotJS be used to store sensitive data.
Your jobs probably need to handle sensitive data, of course, but that doesn't
mean that your job _arguments_ should. If you take a look at [[designing good
jobs|User's-Guide-05:01-Well-Designed-Jobs]], you'll find the suggestion that
you pass row IDs or the like to your jobs.

However, sometimes you just don't have a choice, and you have to pass a chunk of
data directly to your job. In regulated environments, this can be a problem. To
that end, TaskBotJS Enterprise provides _argument encryption_, where the last
argument in your job's `args` list is symmetrically encrypted.

This encryption should be understood to be encryption for data _at rest_ and not
for in-memory tasks. When using it, you'll provide a pre-shared key for both
clients and services--a compromised client will result in a leak of the key.

## Gory Details ##
**or: one does, in fact, generate random nonces in Mordor**

Under the hood, we use [AES-SIV] encryption to encrypt your argument data. This
is considered, by people with much greater cryptographic kung fu than I possess,
to be a _nonce reuse misuse resistant_ cipher.

In a nutshell--and there are plenty of people to talk to if you want to know
more--one must have a _nonce_, or a single-use value (the term itself is a
portmanteau of "number used once"), in order to securely encrypt multiple
messages using the same symmetric key. They don't need to be random numbers and
can just be a counter, _so long as they are only used once_.

With most schemes, including the "standard" AES-GCM, the reuse of a nonce
results in catastrophic failure. If you use AES-GCM, the two ciphertexts can be
XORed together and the encrypting keystream is canceled out. This leaves an
attacker with the XOR of the two plaintexts and a lot of information about what
was held in those messages.

Oops.

Anyway, in a distributed environment the best/easiest way to generate a nonce is
to use a guaranteed monotonically increasing counter of some kind. With Redis we
can do that, but neither Redis Cluster nor Sentinel guarantee consistency (or
availability, but that's another kettle of fish) and while if you're willing to
take a few risks with your jobs I'm willing to help you with that, I would
_really rather not_ be responsible for blowing up your encryption keys.

To that end, AES-SIV has some resistance to nonce reuse and, with some measure
of safety, allows us to use randomly generated nonces when encrypting your
argument data. The only information that this method leaks is that the same
message encrypted with the same nonce results in the same ciphertext. This is
potentially useful to an attacker (and so we try to minimize reused nonces), but
it's not an end-of-the-world thing like reuse with AES-GCM.

This encryption method does come with some a performance hit; AES-SIV is
something like 50% slower than AES-GCM. But encryption is opt-in and on a
per-job basis; if this performance hit is a deal-breaker, I would advise you to
just not store critical data in your job arguments. On modern hardware, given
the sizes we're talking about, I will worry about it when somebody gives me a
reason to. ;)

The implementation of AES-SIV that we use can be found in [Miscreant], where it
is explained further and by wittier and more attractive people than I am. And by
that, I mean Tony Arcieri. But, bottom line, I believe that this is the best
option we have available to us in NodeJS (and it means you don't have to compile
libsodium, too).

## Gorier Details ##
**or: the auditors are coming! the auditors are coming!**

As Miscreant's developers themselves [assert], AES-SIV is neither NIST nor FIPS
approved. However, it _is_ a combination of two NIST-approved algorithms, so it
may still be acceptable depending on your project's needs.

If you are looking for FIPS 140-2 certification for a process using TaskBotJS
and AES-SIV is a stumbling block, please [get in touch].


[AES-SIV]: https://tools.ietf.org/html/rfc5297

[Miscreant]: https://github.com/miscreant/miscreant/wiki/FAQ

[get in touch]: mailto:ed@edboxes.com

[assert]: https://github.com/miscreant/miscreant/wiki/FAQ#8-q-is-this-algorithm-nist-approved--fips-compliant
