# PostgreSQL JDBC Driver Support Policy

The PostgreSQL Global Development Group releases a new PostgreSQL server major version about once a year, in this regard, the PostgreSQL JDBC Driver (PgJDBC for short) Team aims to always provide support for every new major version by making continuous testing, this support is focused on the compatibility of existing features, it doesn't imply that every new feature from the server is (or will be) supported by the driver.

> The PgJDBC is a noncommercial, all volunteer, open source project, maintained by community members and released under a permissive license (BSD-2-Clause), and as such, a common misconception is that open source is equivalent to free labour. We (maintainers) are not required to implement your feature requests. We do our best effort to maintain the driver, and we are not paid for it. In this sense, there are higher chances that a feature reaches the driver by providing the feature yourself (previous discussion first) thoroughly vetted by our community of contributors and committers.

The PgJDBC JDBC driver does not have any LTS-like (Long Term Support) branch, each new version replaces the previous one, we don't have the resources to maintain multiple branches at once, but we *might* backport critical bugs or security fixes to the previous major release, so unless you have an unusual requirement (running old/legacy applications or JVMs) we recommend to always update to the latest release.

## Supported PostgreSQL versions
The current version of the driver should be compatible with the following database versions:

| Version        | PgJDBC 42.x        | PgJDBC 43.x        |
|----------------|--------------------|--------------------|
| PostgreSQL 8.2 | :white_check_mark: | :x:                |
| PostgreSQL 8.3 | :white_check_mark: | :x:                |
| PostgreSQL 8.4 | :heavy_check_mark: | :x:                |
| PostgreSQL 9.0 | :heavy_check_mark: | :white_check_mark: |
| PostgreSQL 9.1 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 9.2 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 9.3 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 9.4 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 9.5 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 9.6 | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 10  | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 11  | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 12  | :heavy_check_mark: | :heavy_check_mark: |
| PostgreSQL 13  | :heavy_check_mark: | :heavy_check_mark: |

:heavy_check_mark: Supported.
:x: Not supported.
:white_check_mark: Might work, but we do not provide support.

Previous versions of PgJDBC (<= 42.x) don't follow a strict support policy, but since the next major release (43.0.0) we are going to apply the following support policy:

We support each major PostgreSQL database server that is currently [supported](https://www.postgresql.org/support/versioning/ ), plus 5 years. This means that a major PostgreSQL version will be supported for 10 years after its initial release, after that we are allowed to completely drop support for that version, or in a best-case scenario it might work, but we do not provide support for it.

As an example: PostgreSQL 9.1 end-of-life (EOL) was on October 27, 2016, plus 5 years, so after October 2021 the PgJDBC can remove any Continuous Integration testing on that version without further notice and is considered no longer supported, this can happen even in a minor release of PgJDBC, but the code might be kept until the next major release of PgJDBC, (so it might work, but we do not provide support).

## Supported Java versions
In regards to Java versions, the 42.x branch is the last version that supports Java 6, and Java 7, the version 43.x will supersede the 42.x version, dropping support for Java 6 and 7.

| Version       | 42.x               | 43.x               |
|---------------|--------------------|--------------------|
| Java 6        | :heavy_check_mark: | :x:                |
| Java 7        | :heavy_check_mark: | :x:                |
| Java 8 (LTS)  | :heavy_check_mark: | :heavy_check_mark: |
| Java 9        | :white_check_mark: | :white_check_mark: |
| Java 10       | :white_check_mark: | :white_check_mark: |
| Java 11 (LTS) | :heavy_check_mark: | :heavy_check_mark: |
| Java 12       | :white_check_mark: | :white_check_mark: |
| Java 13       | :white_check_mark: | :white_check_mark: |
| Java 14       | :white_check_mark: | :white_check_mark: |
| Java 15       | :white_check_mark: | :white_check_mark: |

:heavy_check_mark: Supported.
:x: Not supported.
:white_check_mark: Might work, but we do not provide full support.

The current codebase is based on Java 8, and as such, it _should_ be compatible with future Java releases, but now that the java release cadence has changed since Java 9, we aim to provide full support for all Java versions that are marked as an LTS release, currently Java 8, and Java 11. The integration tests run on different Java versions, and on a best-effort basis we try to provide support for all the actively supported Java versions, this means that bug reports can be marked as invalid when a non-LTS Java version is used and is not actively supported (eg. Java 9, 10, 12, 13, 14) **unless** the bug is still reproducible on the latest release of a supported Java version.

## Release cadence
To simplify things we borrow the [roadmap of PostgreSQL](https://www.postgresql.org/developer/roadmap/). The release dates will be just a coincidence and don't imply any sync or compatibility with the PostgreSQL releases.

### Upcoming minor releases
Minor feature releases of PgJDBC are produced every three months on a predictable schedule, the target date for these releases are, unless otherwise stated, the second Thursday of February, May, August, and November. This is not a strict schedule and the release could be delayed for any reason.

The current schedule for upcoming releases is:

* May 13th, 2021
* August 12th, 2021
* November 11th, 2021
* February 10th, 2022

Once a new feature release is made available, it supersedes any previous one.

There is no formal list of feature requirements required for development, and as such, it's possible that some minor release doesn't contain any significant features, and the most common scenario will be that they only contain bug fixes.

If the PgJDBC team determines that a critical bug or security fix is too important to wait until the regularly scheduled minor release, it may make a release available outside of the minor release roadmap with a patch release.

### Next major release

The next major release is planned to be the 43.0.0, the tentative schedule will be on May 13th, 2021, meaning that the date for the minor release will be used for the major release instead.

Major releases don't have a fixed schedule, they might make it every year, or every two or three years, this will depend on the breaking changes that are being targeted, a major release could normally happen every three years to try to not disrupt existing applications so often, anyway since we aim to be fully JDBC compliance, this means that applications using only the JDBC API should not be generally affected.
