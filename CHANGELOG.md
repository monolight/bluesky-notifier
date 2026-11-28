CHANGELOG
=========

8.1.1
-----

 * Abandoned in favour of `symfony/bluesky-notifier` `^8.2`, which adds hashtag facets

8.1.0
-----

 * Fork of `symfony/bluesky-notifier` 8.1, renamed to `ml/bluesky-notifier`
 * Add support for hashtag facets
 * Fix hashtag facet byte offsets when one tag is a prefix of another (e.g. `#foo` and `#fooBar`)
 * Add PHPStan (level 6), a GitHub CI workflow and a Makefile for running tests locally

7.3
---

 * Add option to attach a website preview card
 * Add `cid` info into returned `SentMessage`

7.2
---

 * Add option to attach a media
 * [BC Break] Change the returned message ID from record's 'cid' to 'uri'

7.1
---

 * Add the bridge
