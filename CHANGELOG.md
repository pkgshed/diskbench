# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- wlz:releases -->

<!-- BEGIN wlz:release 0.2.0 -->
## [0.2.0] (2026-12-12)

### Added

* Labels for a run: `--label KEY=VALUE` attaches free text to a run, such as `--label raid=raid10`, and can be repeated. `diskbench` records the labels in `run.json` and in the run archive, where `csv/labels.csv` lists them. A label may not use the key of a setting, such as `ioengine`, which has a flag of its own.
* The run details of the viewer page show the labels of each run. A label with the key of something that `diskbench` detects, such as `os` or `disk`, shows next to the detected value and never replaces it. The other labels have a group of their own.
* With two or more runs on the page, the run details name the settings, the detected facts and the labels in which the runs differ, and mark those rows.
* The **Name runs by** menu of the viewer page calls the runs by something they differ in, such as the I/O engine or a label, in every legend, chip and table. Two runs of one drive then read `libaio` and `io_uring`. The CSV downloads keep the names of the runs.
* `diskbench licences` prints the licence texts of the third-party software in `diskbench`: the Go modules in the binary, and the packages of the viewer page in a build that includes it. `diskbench licenses` is another name for it.
* The viewer page has an About page, which its header links to. It lists the third-party software in `diskbench`: the packages of the viewer page and the Go modules of the binary. Each entry opens to its licence notice. The notices moved there from the footer of the page.
* The viewer page reads the results in plain words. Each test card holds its readings below its charts, closed until the reader opens them: what the numbers show, with the numbers they rest on, and what they likely mean, such as where a sweep stops gaining throughput, how the page cache changes a test, how many synced writes a drive takes, how long the latency tail is, how steady a long run stays, and whether the drive slowed down when it got hot. A conclusion after the tests lists the most notable readings and sums up how each run compares with the baseline. Notices warn about results faster than the link of the disk carries, and about tests that the CPU limited.
* The run details say what an NVMe drive counted written during the run and how far its wear indicator rose.
* In a comparison, a difference smaller than how much the runs varied from second to second shows as a hollow dot in the chart of the tests relative to the baseline, and the test card and the conclusion say so.
* A job file can name the job it varies with the `diskbench:reference` header, such as the same I/O without an added load, or a shorter run of it. The viewer page compares the two: how much a concurrent writer slows reads and flushes down, and how much of the burst speed a sustained run keeps. The reads and flushes under load and the sustained jobs of the suite name their twins.
* Each section and test card of the viewer page has an address of its own, such as `#random-performance--4-kib-random-write-qd32`. The link button next to the title of a test card shows it in the address bar. A shared address leads to its test once the reader opens the archives. The links of the sidebar, the conclusion, and the overview change the address too, so Back returns to where you were.

### Changed

* **Breaking:** `--name TEXT` names a run, and `--label` now takes a label as `KEY=VALUE`. Replace `--label TEXT` with `--name TEXT`. `run.json` and the run document of an archive hold the name of a run as `name` instead of `label`, in schema version 2. `diskbench` and the viewer page still read the run directories and the archives of version 0.1.0.
* **Breaking:** A `diskbench` that `go install` builds no longer includes the viewer page, and `diskbench serve` fails in it with a message that says so. The release archives and the container image include the viewer page. To look at runs, install one of them.
* The viewer page shows the open runs in a sidebar on the left, which stays in view while the page scrolls. Each run has a card with its colour, its name, its score against the baseline, and a **…** menu that hides or shows the run, shows only this run, makes it the baseline or removes it from the page. While the runs are named by something else, such as the I/O engine, a card says what the page shows its run as. **Add runs** ends the list. The sidebar also holds the view settings and a list of the sections of the page, and it collapses to a strip of run colours. The run chips, the **Baseline** menu and the score tiles of the overview are gone.
* The viewer page has a bar across its top with the name and version of `diskbench`, the links between the pages and the theme switch. It stays at the top while the page scrolls. A build between releases shows **development build** and names its version on hover. The title of each page and its content sit in a framed panel below the bar. In the viewer, the sidebar is a framed panel of its own beside it, which reaches down to the bottom of the window.
* The controls of the viewer page are rebuilt on accessible components and get icons. The theme switch shows icons, the **Name runs by** and **Latency percentile** selects match the page in light and dark, and every button that shows only an icon names itself in a hint on hover and on keyboard focus.
* The footer of the viewer page keeps only the note on what latencies and throughput units mean. The credits of the chart and interface libraries are gone, because the About page lists every package with its licence.
* The viewer page sets all of its text in the Commit Mono font, the text of its charts too. The font comes with the page, so the page loads nothing from elsewhere.
* The **Over time** heading of a test card in the viewer page no longer explains how to zoom the timelines. The report guide describes it.

### Removed

* `diskbench report`, and the `report` directory that a run wrote, with its `index.html`, `report.json` and CSV files. A run now leaves its run directory and its run archive. To look at a run, start `diskbench serve` and open the archive in its page. To compare runs, open their archives in the same page. The CSV files of a run are in the `csv` directory of its archive.
* `diskbench viewer`, which wrote the viewer page to a file. Use `diskbench serve` instead.

### Fixed

* `go install github.com/pkgshed/diskbench/cmd/diskbench@latest` installs `diskbench`. Go refused the module of 0.1.0, because file names in its test data held colons.

<!-- wlz:data date=2026-12-12 hash=h1:feXNcKsvhyRtkhWESEb/iA
Added:
  - body: "* Labels for a run: `--label KEY=VALUE` attaches free text to a run, such as `--label raid=raid10`, and can be repeated. `diskbench` records the labels in `run.json` and in the run archive, where `csv/labels.csv` lists them. A label may not use the key of a setting, such as `ioengine`, which has a flag of its own."
  - body: |-
      * The run details of the viewer page show the labels of each run. A label with the key of something that `diskbench` detects, such as `os` or `disk`, shows next to the detected value and never replaces it. The other labels have a group of their own.
      * With two or more runs on the page, the run details name the settings, the detected facts and the labels in which the runs differ, and mark those rows.
  - body: "* The **Name runs by** menu of the viewer page calls the runs by something they differ in, such as the I/O engine or a label, in every legend, chip and table. Two runs of one drive then read `libaio` and `io_uring`. The CSV downloads keep the names of the runs."
  - body: "* `diskbench licences` prints the licence texts of the third-party software in `diskbench`: the Go modules in the binary, and the packages of the viewer page in a build that includes it. `diskbench licenses` is another name for it."
  - body: "* The viewer page has an About page, which its header links to. It lists the third-party software in `diskbench`: the packages of the viewer page and the Go modules of the binary. Each entry opens to its licence notice. The notices moved there from the footer of the page."
  - body: |-
      * The viewer page reads the results in plain words. Each test card holds its readings below its charts, closed until the reader opens them: what the numbers show, with the numbers they rest on, and what they likely mean, such as where a sweep stops gaining throughput, how the page cache changes a test, how many synced writes a drive takes, how long the latency tail is, how steady a long run stays, and whether the drive slowed down when it got hot. A conclusion after the tests lists the most notable readings and sums up how each run compares with the baseline. Notices warn about results faster than the link of the disk carries, and about tests that the CPU limited.
      * The run details say what an NVMe drive counted written during the run and how far its wear indicator rose.
      * In a comparison, a difference smaller than how much the runs varied from second to second shows as a hollow dot in the chart of the tests relative to the baseline, and the test card and the conclusion say so.
  - body: "* A job file can name the job it varies with the `diskbench:reference` header, such as the same I/O without an added load, or a shorter run of it. The viewer page compares the two: how much a concurrent writer slows reads and flushes down, and how much of the burst speed a sustained run keeps. The reads and flushes under load and the sustained jobs of the suite name their twins."
  - body: "* Each section and test card of the viewer page has an address of its own, such as `#random-performance--4-kib-random-write-qd32`. The link button next to the title of a test card shows it in the address bar. A shared address leads to its test once the reader opens the archives. The links of the sidebar, the conclusion, and the overview change the address too, so Back returns to where you were."
Changed:
  - breaking: true
    body: "* `--name TEXT` names a run, and `--label` now takes a label as `KEY=VALUE`. Replace `--label TEXT` with `--name TEXT`. `run.json` and the run document of an archive hold the name of a run as `name` instead of `label`, in schema version 2. `diskbench` and the viewer page still read the run directories and the archives of version 0.1.0."
  - breaking: true
    body: "* A `diskbench` that `go install` builds no longer includes the viewer page, and `diskbench serve` fails in it with a message that says so. The release archives and the container image include the viewer page. To look at runs, install one of them."
  - body: "* The viewer page shows the open runs in a sidebar on the left, which stays in view while the page scrolls. Each run has a card with its colour, its name, its score against the baseline, and a **…** menu that hides or shows the run, shows only this run, makes it the baseline or removes it from the page. While the runs are named by something else, such as the I/O engine, a card says what the page shows its run as. **Add runs** ends the list. The sidebar also holds the view settings and a list of the sections of the page, and it collapses to a strip of run colours. The run chips, the **Baseline** menu and the score tiles of the overview are gone."
  - body: "* The viewer page has a bar across its top with the name and version of `diskbench`, the links between the pages and the theme switch. It stays at the top while the page scrolls. A build between releases shows **development build** and names its version on hover. The title of each page and its content sit in a framed panel below the bar. In the viewer, the sidebar is a framed panel of its own beside it, which reaches down to the bottom of the window."
  - body: "* The controls of the viewer page are rebuilt on accessible components and get icons. The theme switch shows icons, the **Name runs by** and **Latency percentile** selects match the page in light and dark, and every button that shows only an icon names itself in a hint on hover and on keyboard focus."
  - body: "* The footer of the viewer page keeps only the note on what latencies and throughput units mean. The credits of the chart and interface libraries are gone, because the About page lists every package with its licence."
  - body: "* The viewer page sets all of its text in the Commit Mono font, the text of its charts too. The font comes with the page, so the page loads nothing from elsewhere."
  - body: "* The **Over time** heading of a test card in the viewer page no longer explains how to zoom the timelines. The report guide describes it."
Removed:
  - breaking: true
    body: |-
      * `diskbench report`, and the `report` directory that a run wrote, with its `index.html`, `report.json` and CSV files. A run now leaves its run directory and its run archive. To look at a run, start `diskbench serve` and open the archive in its page. To compare runs, open their archives in the same page. The CSV files of a run are in the `csv` directory of its archive.
      * `diskbench viewer`, which wrote the viewer page to a file. Use `diskbench serve` instead.
Fixed:
  - body: "* `go install github.com/pkgshed/diskbench/cmd/diskbench@latest` installs `diskbench`. Go refused the module of 0.1.0, because file names in its test data held colons."
-->
<!-- END wlz:release 0.2.0 -->

<!-- BEGIN wlz:release 0.1.0 -->
## [0.1.0] (2026-12-12)

### Added

* `diskbench run` benchmarks a directory on a filesystem, or a raw block device with `--destroy-data`, with a suite of fio jobs: peak and sustained throughput, random IOPS, mixed workloads, latency percentiles, queue depth, job count and block size scaling, page cache effects, flush and durability, filesystem metadata, and trim. It refuses a device that is mounted, used as swap, or part of an LVM or RAID stack.
* The profiles `quick`, `standard` and `full` choose the jobs, the working set and the runtimes. `--size`, `--runtime`, `--ramp-time`, `--settle-time` and `--only` adjust a profile, and `--ioengine` selects `libaio` or `io_uring` for the queue depth tests.
* `diskbench plan` shows the jobs of a profile and their duration on a target without running fio, and `diskbench list` shows every profile and job.
* While fio runs, `diskbench` samples the target device once a second from `/proc/diskstats` and reads the drive temperature from the hwmon sensors of the kernel. With `smartctl` installed, it records the health of the drive before and after a run.
* Each run writes an offline HTML report with coordinated charts: run chips that filter every chart, one latency percentile selector for all latency charts, a shared zoom for the timelines of a test, sweep charts that show where latency climbs without more throughput, and consistency notes that estimate the size of the fast write cache. `report.json` and CSV files hold every value.
* Each run also writes a run archive, a `.diskbench.zip` file with the run document, its CSV files and the raw fio data. `diskbench archive` writes the archive of an existing run directory.
* Every report page opens up to eight run archives from your disk, with a button or by drag and drop, and compares them against a baseline with a score per run and per category. `comparison.csv` and `scores.csv` download the comparison.
* `diskbench viewer FILE` writes a report page without runs, and `diskbench serve` serves that page. The archives that you open stay in your browser, because the page may load nothing from the network.
* `diskbench report` builds the report of a run directory again, or a comparison page of up to eight run directories.
* `diskbench export-suite` copies the built-in job files and profiles into a directory, and `--suite` runs your own suite from there.
* Each release on GitHub has archives of `diskbench` for Linux on amd64 and arm64, with their checksums in `checksums.txt`.
* Each release publishes a container image, `ghcr.io/pkgshed/diskbench`, for Linux on amd64 and arm64. It holds `diskbench`, fio and `smartctl`, so a host needs only a container engine such as Docker or Podman.
* The archives, `checksums.txt` and the container image of each release are signed with cosign, without a key, through the GitHub identity of the release workflow. Each signed file has its signature next to it as `FILE.sigstore.json`. To verify a download, see `docs/verify.md`.

<!-- wlz:data date=2026-12-12 hash=h1:+9s4oi2Y1T3mkDdvfF/9QQ
Added:
  - body: |-
      * `diskbench run` benchmarks a directory on a filesystem, or a raw block device with `--destroy-data`, with a suite of fio jobs: peak and sustained throughput, random IOPS, mixed workloads, latency percentiles, queue depth, job count and block size scaling, page cache effects, flush and durability, filesystem metadata, and trim. It refuses a device that is mounted, used as swap, or part of an LVM or RAID stack.
      * The profiles `quick`, `standard` and `full` choose the jobs, the working set and the runtimes. `--size`, `--runtime`, `--ramp-time`, `--settle-time` and `--only` adjust a profile, and `--ioengine` selects `libaio` or `io_uring` for the queue depth tests.
      * `diskbench plan` shows the jobs of a profile and their duration on a target without running fio, and `diskbench list` shows every profile and job.
      * While fio runs, `diskbench` samples the target device once a second from `/proc/diskstats` and reads the drive temperature from the hwmon sensors of the kernel. With `smartctl` installed, it records the health of the drive before and after a run.
      * Each run writes an offline HTML report with coordinated charts: run chips that filter every chart, one latency percentile selector for all latency charts, a shared zoom for the timelines of a test, sweep charts that show where latency climbs without more throughput, and consistency notes that estimate the size of the fast write cache. `report.json` and CSV files hold every value.
      * Each run also writes a run archive, a `.diskbench.zip` file with the run document, its CSV files and the raw fio data. `diskbench archive` writes the archive of an existing run directory.
      * Every report page opens up to eight run archives from your disk, with a button or by drag and drop, and compares them against a baseline with a score per run and per category. `comparison.csv` and `scores.csv` download the comparison.
      * `diskbench viewer FILE` writes a report page without runs, and `diskbench serve` serves that page. The archives that you open stay in your browser, because the page may load nothing from the network.
      * `diskbench report` builds the report of a run directory again, or a comparison page of up to eight run directories.
      * `diskbench export-suite` copies the built-in job files and profiles into a directory, and `--suite` runs your own suite from there.
      * Each release on GitHub has archives of `diskbench` for Linux on amd64 and arm64, with their checksums in `checksums.txt`.
  - body: "* Each release publishes a container image, `ghcr.io/pkgshed/diskbench`, for Linux on amd64 and arm64. It holds `diskbench`, fio and `smartctl`, so a host needs only a container engine such as Docker or Podman."
  - body: "* The archives, `checksums.txt` and the container image of each release are signed with cosign, without a key, through the GitHub identity of the release workflow. Each signed file has its signature next to it as `FILE.sigstore.json`. To verify a download, see `docs/verify.md`."
-->
<!-- END wlz:release 0.1.0 -->

<!-- BEGIN wlz:links -->
[0.2.0]: https://github.com/pkgshed/diskbench/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/pkgshed/diskbench/releases/tag/v0.1.0
<!-- END wlz:links -->
