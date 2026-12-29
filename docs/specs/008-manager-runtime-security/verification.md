# Verification: Manager Runtime Security

Initial verification on 2026-10-26 used `fix/manager-php-security`; the PHP base
was published manually and audited. Manager 0.15.1 was subsequently published
after PR 54 merged, with a successful
[release workflow](https://github.com/robmoraes/quick-quiz/actions/runs/40422827256).
The November maintenance follow-up below tracks the next patch separately from
that initial release. The [initial local evidence](evidence/local-validation.json)
records pre-commit OCI candidates; [publication evidence](evidence/php-base-publication.json)
records the approved registry base and subsequent clean-source verification.

## Corrected Artifacts

- PHP 8.3.36 FPM on pinned official Alpine 3.24 upstream, with PDO PostgreSQL,
  PDO SQLite, JSON and OPcache available on both architectures.
- Shared startup INI disables session upload progress. An internal FastCGI
  request to each real test pool confirms `upload_progress=0`, `memory_limit=128M`,
  `post_max_size=2M` and `upload_max_filesize=2M`.
- Refreshed Alpine packages remove the cURL/Brotli HIGH findings observed in
  the initial scan. No exception is used.
- Symfony HttpFoundation/YAML 7.4.21 resolve the production Composer advisories
  for CVE-2026-108082 and CVE-2026-109413. Other locked package versions are unchanged.
- Manager Nginx uses pinned official 1.30.6 with refreshed Alpine packages.
- Manager version/changelog and local defaults are prepared for 0.15.1.

## Executed Checks

| Check | Result |
| --- | --- |
| Full Manager PHPUnit suite against dedicated PostgreSQL, final PHP base and source | 221 tests, 923 assertions; passed |
| Security failure-policy, unavailable-feed/Composer/database, OCI coverage and pinned-base checks | 14 tests; passed |
| Local multiarch base, Manager FPM and Manager Nginx builds | AMD64 and ARM64; passed |
| Trivy runtime image audit with complete OS inventory | All six platform artifacts passed; zero HIGH/CRITICAL findings |
| Locked production Composer audit | No advisories; no install/plugins/scripts executed by the audit |
| Upstream PHP release feed and actual runtime probes | Supported 8.3.36; all PHP/FPM image probes passed |
| Synthetic HTTP acceptance using final audited images | Both platforms passed all checks |
| Actionlint 1.7.12, embedded shell syntax and Markdown/whitespace checks | Passed locally |

HTTP acceptance covers invalid login, session renewal, missing/invalid bearer
tokens, invalid CSRF without mutation, authenticated browser/API writes,
multipart JSON prompt import, Redis session continuity after replacing FPM,
logout and Secure/HttpOnly/SameSite cookies behind the simulated trusted proxy.
Each architecture uses a new self-owned Compose project/database and removes
its containers and volumes afterward. No shared preview or production bank is used.

The internal pool probe is a test-only FastCGI client with an ephemeral PHP file
inside the disposable FPM container. It adds no application HTTP diagnostic route
and is not copied into runtime images.

The final audit uses pinned Trivy 0.76.1 and Composer 2.10.1, records the advisory
database timestamp and source/lock metadata, and retains lower-severity findings
in raw reports. A passed audit is a timestamped policy result, not proof that
unknown vulnerabilities or historical compromise are absent.

## Delivery Boundaries

The workflow builds only Manager candidates; it pulls the manually published PHP
base. A dedicated helper test enforces that `--published-base` does not build the
base. Local rehearsal can build a base before publication. No base build/push
or production connectivity has been added to GitHub Actions.

Candidate Docker archives carry explicit local tags scoped by architecture and
manifest digest. The importer checks the loaded architecture before probing it;
it does not assume that a bare image-config digest is addressable on every Docker
storage backend. The same tagged imports feed HTTP acceptance.

Manager release automation audits the actual versioned candidates and exercises
them over HTTP before promoting the audited index references to `latest`.
Failures retain an unsuccessful release and its evidence, without that promotion.
Scheduled checks cover source-selected artifacts, not arbitrary deployed versions.

Raw local reports and OCI archives remain under ignored
`_temp/manager-security/`. The working tree was not yet committed when these
initial candidate images were built; their source revision plus `source_dirty`
must not be represented as immutable published release provenance. Subsequent
published-base verification records clean source revision `0380e73`, all six
audits and both-platform HTTP acceptance. The PHP base was built from `95b0395`.

## PHP Base Publication

Published and approved `robmoraes/quick-quiz-php-base:8.3.36-alpine3.24-r1`:

- Index digest: `sha256:7e4cd839953eba6479c23b77706d3a98a31aa7181e84efc9a30ef3f6cac033e3`.
- AMD64 and ARM64 manifests are present. `latest` was promoted to that same
  index only after the published-base audit and downstream HTTP acceptance passed.
- All active default consumers pin the same tag/index digest. The audit uses
  this same immutable reference and supports an explicit custom-base override.
- Rebuilt Manager FPM/Nginx candidates from the published base passed six image
  audits, 221 PHPUnit tests/923 assertions and both-platform HTTP acceptance.

Manager 0.15.1 completed the normal PR/merge and app-scoped tag workflow.
Publishing the shared base does not upgrade already built or running Manager
images. Follow the
[base runbook](../../runbooks/manager-php-base-multiarch-release.md) for future updates.

Production inventory, worker replacement, restricted ingress, no direct bypass
and application recovery acceptance remain with the infrastructure owner. See
the [security handoff](../../runbooks/manager-runtime-security.md). Tasks 7, 8
and final closure remain infrastructure-owned; this does not declare the full
production security change complete.

## November Dependency Maintenance — Manager 0.15.2

The [scheduled audit on 2026-11-03](https://github.com/robmoraes/quick-quiz/actions/runs/41663254200)
first blocked the published 0.15.1 images on libexpat findings. The
[2026-11-07 audit](https://github.com/robmoraes/quick-quiz/actions/runs/42380667106)
completed all six platform checks with no scanner errors and reported twelve
Composer findings across eight Symfony packages, plus four HIGH libexpat
advisories on each Manager Nginx architecture. This exercises acceptance A7:
new advisory data can invalidate a previously approved artifact.

The maintenance patch resolves the lock on the actual PHP 8.3.36 base and
updates ten Symfony packages to 7.4.23. Eight are affected packages;
Console and DependencyInjection are required compatibility updates. Other
package versions remain unchanged, with no package added or removed. Symfony's
[7.4.23 release](https://symfony.com/blog/symfony-7-4-23-released) contains the
relevant security corrections.

The Manager Nginx stage retains its pinned upstream, refreshes Alpine packages
and explicitly requires libexpat >=2.10.0-r0. That package fixes
CVE-2026-113351, CVE-2026-115506, CVE-2026-117610 and CVE-2026-118370;
see the [upstream Expat changes](https://github.com/libexpat/libexpat/blob/master/expat/Changes).
The already approved shared PHP base remains pinned to its existing index.
Only Manager FPM/Nginx candidates are rebuilt, with 0.15.2 version defaults and
changelog. No API contract, database migration or new secret is introduced.

Verified on 2026-11-07 with the pinned published PHP base:

| Check | Result |
| --- | --- |
| Full Manager PHPUnit suite on PHP 8.3.36 and dedicated PostgreSQL | 221 tests, 923 assertions; no failures, errors or skips |
| Existing security failure-policy tests | 14 tests; passed |
| Manager FPM and Nginx candidate builds | AMD64 and ARM64; passed |
| Trivy audit of PHP base, FPM and Nginx | All six platform artifacts passed; zero HIGH/CRITICAL findings |
| Production Composer audit | No advisories; no exceptions |
| Nginx package inventory | libexpat 2.10.0-r0 on both architectures |
| Synthetic HTTP acceptance | Both architectures passed login, bearer/CSRF, CRUD, import, session continuity and logout checks |

The [sanitized evidence](evidence/2026-11-07-dependency-maintenance.json) records
the exact lock hash, candidate/platform digests, runtime settings, scanner/database
versions and HTTP results. Raw artifacts are under ignored
`_temp/manager-security-20261107/`. These are uncommitted working-tree candidates,
not published registry releases or production inventory. Release-time audits must
verify the actual published images before the infrastructure owner deploys them.

## libxslt and Node 24 Maintenance — Manager 0.15.3

The [2026-11-11 scheduled audit](https://github.com/robmoraes/quick-quiz/actions/runs/43048704122)
completed all six platform checks and blocked the published 0.15.2 Manager Nginx
image on CVE-2026-87636 and CVE-2026-9947 in libxslt 1.1.43-r3, on AMD64 and
ARM64. PHP base/FPM and production Composer checks passed. The separate Node 20
deprecation warnings named the Docker QEMU and Buildx actions; they did not
cause the image-policy rejection.

The patch requires libxslt >=1.1.43-r4 in the Nginx stage alongside the existing
libexpat floor and prepares Manager 0.15.3 defaults/changelog. The PHP base and
Composer lock remain unchanged. No API contract, migration or secret changes.

Both security and release workflows now pin the following upstream action
commits, whose `action.yml` files declare `using: 'node24'`:

- [QEMU 4.4.0](https://github.com/docker/setup-qemu-action/blob/99012661954931238ded8c8b007157a8430204e1/action.yml):
  `99012661954931238ded8c8b007157a8430204e1`.
- [Buildx 4.4.1](https://github.com/docker/setup-buildx-action/blob/f87e5991a6d7451dcb8d9637bfbc97413f497069/action.yml):
  `f87e5991a6d7451dcb8d9637bfbc97413f497069`.

This changes the runtime of those two CI actions. The application Node runtimes,
workflow permissions, manual PHP base publication and release audit gates are
preserved. Actionlint validates the changed workflows locally; execution of the
new action versions on GitHub remains part of PR/release verification.

Verified locally on 2026-11-11 with the pinned published PHP base:

| Check | Result |
| --- | --- |
| Full Manager PHPUnit suite on PHP 8.3.36 and dedicated PostgreSQL | 221 tests, 923 assertions; no failures, errors or skips |
| Security failure-policy tests | 14 tests; passed |
| Actionlint 1.7.12 on both changed workflows | Passed |
| Manager FPM/Nginx builds | AMD64 and ARM64; passed |
| Trivy audit of PHP base, FPM and Nginx | All six platform artifacts passed; zero HIGH/CRITICAL findings or exceptions |
| Production Composer audit | No advisories; lock unchanged |
| Nginx package inventory | libxslt 1.1.43-r4 and libexpat 2.10.0-r0 on both architectures |
| Synthetic HTTP acceptance | Both platforms passed login, bearer/CSRF, CRUD, multipart import, Redis session continuity and logout checks |

The [sanitized evidence](evidence/2026-11-11-libxslt-node24.json) identifies the
upstream action commits, unchanged lock hash, exact candidate/platform digests,
runtime settings and completed checks. Raw local artifacts remain under ignored
`_temp/manager-security-20261111/`. These are uncommitted working-tree candidates;
the normal PR and release workflow must verify GitHub execution and actual
published artifacts before the infrastructure owner deploys them.

## Manager 0.15.4 local acceptance

The [November 19 audit](https://github.com/robmoraes/quick-quiz/actions/runs/44568692816)
identified outdated PHP, libpq and Nginx in the 0.15.3 images. The replacement
images use [PHP 8.3.37](https://www.php.net/releases/8_3_37.php),
Alpine libpq 18.7-r0 and [Nginx 1.30.7](https://nginx.org/en/security_advisories.html).

| Local check | Result |
| --- | --- |
| PHP base and Manager FPM on AMD64 and ARM64 | PHP 8.3.37, libpq 18.7-r0, PDO PostgreSQL loaded, FPM upload progress off |
| Manager Nginx on AMD64 and ARM64 | nginx 1.30.7-r1, libxslt 1.1.43-r4, libexpat 2.10.0-r0 |
| Audit of all six platform images | Zero HIGH or CRITICAL findings, zero exceptions, zero production Composer advisories |
| PHPUnit with a disposable PostgreSQL database | 221 tests, 923 assertions, zero skips |
| Policy and audit unit tests | 14 passed |
| HTTP acceptance on both architectures | Login, bearer authentication, CSRF, CRUD, multipart import, session continuity and logout passed |

The audited base OCI index digest is
`sha256:61f8500bd6b6a1416074db42eb3d40847f3033f5cb333faff5549b0ef760b56b`.
The Manager release workflow verifies the published images separately.

## Manager 0.15.5 local acceptance

The November 23 audit reported CVE-2026-86144 in Alpine libxml2 2.13.9-r2
across the shared PHP base, Manager FPM and Manager Nginx on both platforms.
[GitHub Actions audit](https://github.com/robmoraes/quick-quiz/actions/runs/45248342338)

| Local check | Result |
| --- | --- |
| Package inventory on AMD64 and ARM64 | All six images contain libxml2 2.13.9-r3 |
| Trivy and production Composer audit | Zero HIGH or CRITICAL image findings, zero exceptions and zero Composer advisories |
| Manager PHPUnit with PostgreSQL | 221 tests, 923 assertions, zero skips |
| Security policy and audit tests | 14 passed |
| HTTP acceptance on both platforms | Login, bearer authentication, CSRF, CRUD, multipart import, session continuity after FPM replacement and logout passed |

The audited index for PHP base `8.3.37-alpine3.24-r2` is
`sha256:0441b95273dff50c91c9a0da4d64d9bf8db14bc9c41b78629eaf98e815f1d81a`.

## Manager 0.15.6 local acceptance

The December 29 audit of Manager 0.15.5 identified 15 Alpine CVEs and 63
distinct Composer advisories. The PHP 8.3 security release had advanced to
8.3.38. [Scheduled audit](https://github.com/robmoraes/quick-quiz/actions/runs/52557219943)

| Local check | Result |
| --- | --- |
| PHP base and Manager FPM on AMD64 and ARM64 | PHP 8.3.38, sqlite-libs 3.54.1-r1, required extensions loaded, FPM upload progress off |
| Manager web on both platforms | Nginx 1.30.9-r1 |
| Package inventory across all six images | BusyBox 1.37.0-r35, OpenSSL libraries 3.5.10-r0 and libxml2 2.13.9-r5 |
| Trivy and Composer | Zero HIGH or CRITICAL image findings, zero exceptions and zero advisories in the full or production Composer audits |
| PHPUnit with disposable PostgreSQL on AMD64 | 221 tests, 923 assertions, zero skips |
| Authenticated Redis 7.4 on AMD64 | Predis 3.9.0 read a session created by 2.4.1, updated it with the expected prefix and TTL in database 1, and removed it on logout |
| Security policy and audit tests | 14 passed |
| HTTP acceptance on both platforms | Login, bearer authentication, CSRF, browser CRUD, multipart import, session continuity after FPM replacement, logout and secure cookies passed |

The published Docker Hub index for `robmoraes/quick-quiz-php-base:8.3.38-alpine3.24-r1` matches the audited OCI archive at
`sha256:24fdc03f380a775c3904b3f58006384fa05230fb432212a9217100d4f6cd16c3`.
The published platform manifests also matched the audited images.

- `linux/amd64` — `sha256:a6e2cc65651a50a38290092a17ed6adcf2e46c86011f46b7862e07b8d76813ed`
- `linux/arm64` — `sha256:3aa485b599880d7c0f58bd8bd620b967c42c0790408e81d126ed00a452e0a228`
