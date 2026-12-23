# Change log

All notable changes to this project will be documented in this file.

## main branch

### Security

* Updated [yt-dlp] dependency to require version 2026.7.4 or newer. Previous versions could create files with insecure names ([GHSA-c6mh-fpjc-4pr3], [CVE-2026-50023], [GHSA-6v4j-43gg-vj32], [CVE-2026-55404]). I do not believe Yanki was affected, but I upgraded out of an abundance of caution.
* Updated [docutils] dependency to require version 0.23.1 or newer. Previous versions allowed HTML injection in RST cards ([GHSA-v94f-35v7-v735], [CVE-2026-144966]).

[yt-dlp]: https://github.com/yt-dlp/yt-dlp
[GHSA-c6mh-fpjc-4pr3]: https://github.com/advisories/GHSA-c6mh-fpjc-4pr3
[CVE-2026-50023]: https://nvd.nist.gov/vuln/detail/CVE-2026-50023
[GHSA-6v4j-43gg-vj32]: https://github.com/yt-dlp/yt-dlp/security/advisories/GHSA-6v4j-43gg-vj32
[CVE-2026-55404]: https://nvd.nist.gov/vuln/detail/CVE-2026-55404
[docutils]: https://www.docutils.org
[CVE-2026-144966]: https://nvd.nist.gov/vuln/detail/CVE-2026-144966
[GHSA-v94f-35v7-v735]: https://github.com/advisories/GHSA-v94f-35v7-v735

## Release 0.6.2 (2026-03-05)

Fix screenshot and change log link on PyPi.org.

## Release 0.6.1 (2026-03-05)

### Security

* Updated [yt-dlp] dependency to require version 2026.2.21 or newer. Previous versions had a vulnerability in `netrc_cmd` handling ([GHSA-g3gw-q23r-pgqm], [CVE-2026-26331]). Yanki does not use `netrc`, and thus was not affected, but I upgraded out of an abundance of caution.

[yt-dlp]: https://github.com/yt-dlp/yt-dlp
[GHSA-g3gw-q23r-pgqm]: https://github.com/advisories/GHSA-g3gw-q23r-pgqm
[CVE-2026-26331]: https://nvd.nist.gov/vuln/detail/CVE-2026-26331

### Minor changes

* Update README.md and project description now that flashcards can be used directly (through the web UI) rather than requiring Anki.

## Release 0.6.0 (2025-08-16)

* Added flashcard web UI so that decks can be used without Anki.
* Added experimental automatic video trimming with `trim: auto`.
* Fixed a few race conditions; in particular slicing up a long video into many flashcards now avoids a condition that could cause significant slow-downs.
* Cleaned up CLI commands.
