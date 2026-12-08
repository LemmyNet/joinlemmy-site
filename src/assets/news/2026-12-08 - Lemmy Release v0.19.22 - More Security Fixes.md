# Lemmy Release v0.19.22

<!--
- All commits since last release: https://github.com/LemmyNet/lemmy/compare/0.19.11...0.19.12-beta.8
- You can also edit the cliff.toml, comment out the lines about ignore beta / rc , then run 
- git cliff 0.19.5..0.19.6-beta.14 --github-token "MY_TOKEN_HERE"
- no internal changes like refactoring or optimizations, that would be too confusing for nontechnical users
- also dont list all the bug fixes, there are simply too many

-->

## What is Lemmy?

Lemmy is a self-hosted social link aggregation and discussion platform. It is completely free and open, and not controlled by any company. This means that there is no advertising, tracking, or secret algorithms. Content is organized into communities, so it is easy to subscribe to topics that you are interested in, and ignore others. Voting is used to bring the most interesting items to the top. 

## Changes

This release includes a severe security fix which allows remote instances to take over local communities. Thanks to Github users [@hina-kura49](https://github.com/hina-kura49), [@bodeadam](https://github.com/bodeadam), [@joemax-o360](https://github.com/joemax-o360), [@DogukanK](https://github.com/DogukanK), [@hgrgr](https://github.com/hgrgr) who all reported it independently. Details will be published one week after this release.

Other minor security fixes:
- [Old JWTs keep full API access for up to 7 days after an admin denies an approved registration](https://github.com/LemmyNet/lemmy/security/advisories/GHSA-79v6-6rr9-mqrm)
- [Unauthenticated /sitemap.xml leaks LocalOnly-community and private-instance post URLs ](https://github.com/LemmyNet/lemmy/security/advisories/GHSA-gc7p-p3v2-xp2m)

### Changelog

- [Fixing post report view creator_is_moderator](https://github.com/LemmyNet/lemmy/pull/6750)
- [exclude non-public communities and private instances from /sitemap.xml](https://github.com/LemmyNet/lemmy/pull/6752)
- [Invalidate logins after denying a registration](https://github.com/LemmyNet/lemmy/pull/6784)
- [Bind actor_id in announce activity](https://github.com/LemmyNet/lemmy/commit/3f721904c2986a9978eaa1d017e06872095b9ab8)
- [Update lemmy-ui dependencies](https://github.com/LemmyNet/lemmy-ui/pull/4347)

## Upgrade instructions

There are no breaking changes with this release.

Follow the upgrade instructions for [ansible](https://github.com/LemmyNet/lemmy-ansible/blob/main/UPGRADING.md) or [docker](https://join-lemmy.org/docs/en/administration/install_docker.html#updating).

If you need help with the upgrade, you can ask in our [support forum](https://lemmy.ml/c/lemmy_support) or on the [Matrix Chat](https://matrix.to/#/!OwmdVYiZSXrXbtCNLw:matrix.org).

## Thanks to everyone

We'd like to thank our many contributors and users of Lemmy for coding, translating, testing, and helping find and fix bugs. We're glad many people find it useful and enjoyable enough to contribute. 

## Support development

We (@dessalines and @nutomic) have been working full-time on Lemmy for over five years. This is largely thanks to support from [NLnet foundation](https://nlnet.nl/), as well as [donations from individual users](https://join-lemmy.org/donate).

If you like using Lemmy, and want to make sure that we will always be available to work full time building it, consider [donating to support its development](https://join-lemmy.org/donate). A recurring donation is the best way to ensure that open-source software like Lemmy can stay independent and alive, and helps us grow our little developer co-op to support more full-time developers.

- [Liberapay](https://liberapay.com/Lemmy) (preferred option)
- [Ko-fi](https://ko-fi.com/lemmynet)
- [Open Collective](https://opencollective.com/lemmy)
- [Patreon](https://www.patreon.com/dessalines)
- [Cryptocurrency](https://join-lemmy.org/crypto)
