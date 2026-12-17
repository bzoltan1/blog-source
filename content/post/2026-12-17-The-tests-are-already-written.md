---
title : "The tests are already written"
subtitle : "How a self-learning agentic fleet shipped 70 test subpackages"
date : 2026-12-17T05:00:00+02:00
tags : ["openSUSE", "SLES", "SUSE", "Quality engineering", "LLM", "OBS", "openQA"]
type: post
---

Five months ago I wrote about [packaging upstream functional tests]({{< ref "2026-07-25-Enabling-upstream-functional-tests.md" >}}). I enabled 23 packages with installable `-tests` subpackages. I called it a proof of concept, because I knew 23 was not the number that mattered.

Since then they have reached Tumbleweed. They can be installed and run, and three of them already run in openQA. They did not become a maintenance burden, and I will come back to that. The pilot answered the technical question. The bigger question is why this is still not the default.

## The free tests we already have

Many of the upstream projects I touched already had tests. Those projects write tests, run them in CI and fix them when they break. We take the same source, rebuild it with our toolchain, our patches and our flags, and ship it on architectures the upstream CI may never see. Then we sometimes write a separate openQA module that tests the same functionality again.

Often it is duplicated work, and it is the expensive kind, the kind that needs a person to maintain it. Using the tests upstream already wrote is cheaper. It is also more sustainable. When upstream adds a feature and a test for it, we get the test with the next version bump. When we write our own, we get a maintenance bill.

None of this is new. Debian and Ubuntu have packaged tests for years. Fedora does it. I wrote about the gap in [July]({{< ref "2026-07-25-Enabling-upstream-functional-tests.md" >}}). The question was never whether it works. The question was whether we want to do it.

## What maintainers told me

I expected technical objections. Most of what I got was not technical at all.

### Upstream CI already runs them

Upstream CI is valuable and I rely on it. It runs on upstream's machines, with a different kernel, a different toolchain, different libraries and a different configuration. And often only on x86_64, while our customers run openSUSE and SLES on aarch64, ppc64le and s390x.

The test is the same. The environment is not. A green upstream CI is evidence about upstream's environment, not about the binary we ship. That is also why Debian has [autopkgtest](https://wiki.debian.org/autopkgtest) and Fedora runs these suites in its [CI](https://docs.fedoraproject.org/en-US/ci/). Their CI is not upstream's CI either.

### Why do we need to distribute them

Two reasons. The first is selfish. I am in QE. Every hour I spend reimplementing a test that upstream already wrote is an hour I do not spend on something only we can test. The tests are free both as in beer and as in speech. I would like to use them.

The second reason is the customer. Many customers run their own quality control before a service pack or a maintenance update. A version-matched test suite they can install and run on their own systems is a service. Serving customers with good stuff is good business. I am fairly sure there is a clay tablet from Mesopotamia with that advice.

### This will add maintenance work

The pilot is the answer. In five months, none of the 23 packages has needed a fix because of its `-tests` subpackage. The subpackage is opt-in, nothing depends on it, it is not part of the core system, and it can be disabled with one line in the spec. If a test becomes flaky, I will fix it or skip it by name. Turning it off is as easy as turning it on.

The first 23 packages were small. At fleet scale the median change is still modest, about 49 spec lines and 65 runner lines. A few packages need a larger runner, and two maintainers rightly asked whether that scales.

The answer is now part of the fleet. When a package already has an upstream runner, we reuse it, and the packaging change stays small. When it does not, the runner is local to the package and easy to remove. The goal is smaller changes, not larger ones.

If the maintainer still does not want it in their package, there is a clean escape hatch. A separate package that QE owns can carry the tests.

1. Create a new `<name>-tests` package. Use the same upstream tarball and version as the product package.
2. Build only the test binaries. Install them under `%{_libexecdir}/<name>-tests/` and `%{_datadir}/<name>/tests`, and add `Requires: <name> = %{version}`.
3. Install the suite. If it is self-contained, add a `%check` that runs it, so the package is tested at build time too. If it needs the installed system, ship a small runner.
4. Submit it to the devel project or a QE-owned project, with QE as the bugowner.

`re2c-tests` is the working example. It was accepted into [`devel:tools:compiler`](https://build.opensuse.org/project/show/devel:tools:compiler) in [request 1405639](https://build.opensuse.org/request/show/1405639), with the maintainer's package untouched. The cost is a second build and a version to keep in sync. The benefit is that the burden sits with the person who asked for the tests. It is not my favorite path, because it causes fragmentation. I would rather share the maintenance of a single package with QE.

### These tests were not meant to be distributed

Maybe. If they run against the installed package and they pass, they are useful to me. A unit test that also works as a functional test is a functional test. I am not claiming the upstream authors designed them for distribution. I am claiming that if they work, we should not refuse them.

One maintainer put the real objection better than I can. I quote the message without the name. "I am all for having those test suites available for QA to use and I'll happily support any effort you make into this direction. All I am skeptical about is *me* becoming responsible for having to provide that effort." That is not a technical objection. It is a responsibility objection, and it is fair. That is my answer to the question at the start. The missing piece is who takes the responsibility.

Not every reply was that detailed. One was short. The maintainer said that installing test suites is not useful and asked me to stop. That is the maintainer's call, and I stopped on that maintainer's packages.

The separate package is the honest answer. We disagreed on a few packages and moved on. A contribution is a conversation, and not every answer is a yes. I would have liked more yeses. I tried my best to convince people, and I did not always get far, but I respect the reasons. For those cases, the separate package is a way forward.

## From 23 by hand to a fleet

Factory has about 18,600 source packages. I did not try all of them. A `-tests` subpackage for every `foobar` package would be a waste, so I needed a filter.

The first factor was bug history. I scored the Bugzilla history of each candidate. Fixed and verified bugs weighed more than invalid or duplicate ones, recent bugs more than old ones, security and maintenance-update bugs more than ordinary ones. Then I divided by the estimated effort. The ranking is a starting point, not a truth.

A package nobody reports bugs against can be broken and still rank low. The classic returning-plane story is about [survivorship bias](https://en.wikipedia.org/wiki/Survivorship_bias). Here the bias is exposure. The packages with the most reports are often the most used, not the most broken. For this work that bias is useful, because those are also the packages where a regression hurts most.

The second factor was relevance to SLES. A core package that ships in the enterprise product is worth more than a leaf tool.

Then I looked for evidence that tests exist. I scanned the upstream source tree for `tests/`, `test/`, `t/`, `meson test`, `CTest`, `pytest`, autotools `check_PROGRAMS` and `installed-tests`. I cross-checked the Fedora spec and Debian's `debian/rules` to see whether they run or install the suite. And I checked our own spec and build log, because a `%check` section can run zero tests and look perfectly healthy. The list is a hypothesis. The build log is the evidence.

The first pass gave hundreds of candidates. I took a first batch by hand to see the recurring shapes. The table draws examples from the July pilot and the December work.

| Pattern | What it looks like | Example |
|---|---|---|
| A | Flip a build option that is already there | `-Dinstalled-tests=true`, `-DBUILD_TESTING=ON` |
| B | Move test binaries that are already installed out of `-devel` or the main package | `graphene`, `json-glib`, `libxmlb` |
| C | Wrap display-dependent tests so they skip cleanly without a display | `gspell`, `gtksourceview` |
| D | Rewrite build paths baked into `.test` metadata | `libfprint`, `libxmlb` |
| E | Pre-build autotools `check_PROGRAMS` in `%build`, install them from `.libs` | `libcupsfilters`, `libppd` |
| F | Reuse an existing upstream runner instead of writing a new one | `cts-regression` in `pacemaker-cts` |

Pattern F is the one I learned the hard way. More about that below.

After the manual packages I had enough material for a prompt. The July work was manual and does not scale. Fixing two dozen spec files is fun. Fixing hundreds is not. So I took the Hackweek project I wrote about in [the first agentic post]({{< ref "2026-11-23-Enabling-upstream-unit-tests.md" >}}) and [the follow-up]({{< ref "2026-12-04-What-a-fully-agentic-fleet-cannot-do.md" >}}) and turned it into a fleet for functional tests. The model was the same as the unit test enabler, with a worker, a reviewer, a local build gate, and a human at the end.

The worker got one package and a long prompt. It tried to add a `-tests` subpackage with the compiled tests, run them locally, and iterate. The reviewer got the branch in a read-only session and was asked to be strict, to read the diff, read the build log, and refuse claims that the tests run when the log says otherwise. Worker and reviewer went through two or three rounds. Then came a local build with the suite actually running, not just an `Executing(%check)` line. If the build log disagreed with the report, the reviewer sent it back. Then came the request. The first human in the loop was me. I read the diff and the build log. The second was the package maintainer.

Every run wrote a learnings file, whatever the outcome, and every one of them was fed back into the master prompt. The worker and the reviewer started the next package with what the previous ones had learned. The same loop read the maintainers' review comments and request comments and carried the recurring lessons into the next jobs. In November I promoted lessons by hand. Now a curator step does it, and keeps the evidence next to each lesson, so a wrong conclusion does not become a rule for every later run. A fleet that teaches itself is cool.

## How good was the work

I do not trust my own opinion of my changes. The maintainers will carry these packages, so their answers are the better measure.

By mid-December 70 functional `-tests` subpackages had landed through OBS submit requests and git pull requests. I use landed to mean a package that a maintainer or devel project has accepted. The 70 include the 23 pilot packages. The rest landed during the December campaign. So far 32 different package maintainers have helped me land these changes with their reviews and approvals. Thank you to all of them.

I also looked at the review outcome across the campaign.

| Review outcome | Count |
|---|---|
| Functional packages with a final answer | 80 |
| Accepted | 70 |
| Of which accepted right away | 63 |
| Of which accepted after one more round | 7 |
| Declined | 10 |

The success rate was beyond my expectation. The ten declines came from three maintainers. That distribution is not a surprise. This is open source, and the contributor's intention and the project's intention have to match. My intention is installable functional tests. If the maintainer's intention is to keep the packaging infrastructure minimal and provide only the core functionality, we have a mismatch. We both carry on. Not every source package that could provide a `-tests` subpackage will do it, and that is OK.

## How the others do it

I counted binary packages whose name ends in `-test` or `-tests` in the current indexes. The first column is everything. The second removes Perl and Python test packages, so Fedora's auto-split Perl packages do not dominate the comparison.

| Distribution | `-test` / `-tests` binaries | Excluding Perl and Python |
|---|---:|---:|
| Debian sid | 171 | 161 |
| Ubuntu 24.04 | 142 | 134 |
| Fedora 43 | 831 | 137 |
| openSUSE Tumbleweed before this work | 108 | 89 |
| openSUSE Tumbleweed today | 154 | 135 |

Fedora's 831 includes 652 auto-split `perl-*-tests` packages and 42 Python test packages. Excluding those leaves 137. The counts are the same proxy I used in [the July post]({{< ref "2026-07-25-Enabling-upstream-functional-tests.md" >}}). They are binary package names, not a quality score. A distribution can ship test packages nobody runs. Still, the practice is normal and accepted.

Before this work, openSUSE was behind all three. Today Tumbleweed has 154, 46 of them from this work. Another 24 are accepted in devel projects and on their way to Factory. We are ahead of Ubuntu on the raw count, level with Fedora once the auto-split Perl packages are removed, and still behind Debian. Small win, but a real one. It is nice to be able to say we care about quality with packages, not only with words.

## What went wrong

The failures are worth recording, because each one changed the process.

The most useful one was `pacemaker`. I added a `-tests` subpackage with a fresh runner. The package already shipped [`cts-regression`](https://github.com/ClusterLabs/pacemaker/blob/main/cts/cts-regression.in) inside `pacemaker-cts`, a runner that selects the CLI and scheduler tests and runs them against the installed package. Yan Gao pointed this out in [request 1405602](https://build.opensuse.org/request/show/1405602). He was right, and I withdrew the request. The rule now is to list every subpackage's `%files`, not only names matching `-tests`, and reuse an existing upstream runner before writing a new one. An existing entry point already does the job of a new `-tests` package. I missed it.

`gvfs` was a lesson in patch quality. My first version rewrote three installed `.test` files with `sed` in `%install`. The maintainer asked for a proper patch. The current [pull request 14](https://src.opensuse.org/GNOME/gvfs/pulls/14) carries `gvfs-tests-adapt.patch` instead. It is easier to read, easier to rebase and easier to drop.

`opensc` was a real architecture bug. The test printed a `size_t` with `%lu`. That is wrong on i586 and the build rejected it. The fix is one character, `%zu`. I checked it with a local KVM build on x86_64 and i586. The [submit request](https://build.opensuse.org/request/show/1406542) is still open.

`zstd` was process churn. I opened four requests before the change settled, mostly because the runner needed fixes for the test environment. Bernhard Wiedemann improved the runner and added a workaround for `less` 710, which returns exit status 1 for a missing input while the zstd test expects 0. I folded it in and credited him. The final [request 1405945](https://build.opensuse.org/request/show/1405945) is better than my first three. The lesson is not to treat a maintainer's improvement as interference.

The fleet also opened duplicate `pool/` pull requests for packages already submitted to an OBS devel project, and some WIP drafts with a guessed staging project. I am sorry for the noise. I closed those by hand and fixed the orchestrator. The expensive part was not the agent. It was my review capacity.

## What the tests actually cover

Passing tests are not the same as useful tests. After the first batch I wanted to know how much of the shipped code the suites actually touch. I measured the 48 packages whose `-tests` subpackage I could install in the measurement VM.

I used the binary function coverage method that [Andrea Manzini](https://ilmanzo.github.io/post/measuring-test-coverage-with-ebpf/) and I wrote about in [the binary coverage post]({{< ref "2026-08-08-Binary-coverage.md" >}}), and that we use for openQA. Andrea's [`funkoverage`](https://github.com/ilmanzo/BinaryCoverage) attaches eBPF uprobes to function entry points and counts which functions were entered at least once.

This is not absolute coverage. It is function-level coverage, not branch or line coverage. It tells you a function was entered, not which paths through it were exercised. I ran the measurement in throwaway Tumbleweed VMs, on the ELF objects shipped by the product package built from the same source RPM. Test-runner binaries, dependency libraries and shared libraries from other sources are excluded.

| Dataset | Packages | Functions found | Covered | Object-weighted | Mean | Median |
|---|---:|---:|---:|---:|---:|---:|
| Excluding `nix-tests` and `gstreamer-devtools-tests` | 46 | 31,497 | 9,421 | 29.9% | 49.0% | 43.1% |

Object-weighted means covered functions divided by all functions, so big packages count more. The mean is the average of the per-package percentages, and the median is the middle one.

The table excludes `nix-tests` and `gstreamer-devtools-tests` because those two huge, lightly tested codebases would otherwise dominate the denominator. `nix-tests` alone is 23,843 of 62,052 functions, 38.4% of the total, but only 5.0% covered. `gstreamer-devtools-tests` is covered at only 1.7%.

The top of the list looks like this.

| Package | Coverage |
|---|---|
| `libjansson-tests` | 100% |
| `libsamplerate-tests` | 100% |
| `oath-toolkit-tests` | 99.2% |
| `jsoncpp-tests` | 96.2% |
| `libpsl-tests` | 95.5% |
| `librsvg-tests` | 94.0% |
| `munge-tests` | 91.7% |
| `taglib-tests` | 87.3% |
| `libseccomp-tests` | 86.5% |
| `pkgconf-tests` | 83.9% |
| `libmodulemd-tests` | 83.6% |

When I saw the first numbers I jumped for joy because 43% is a really high number. Our openQA integration tests reach 12-17% on the binaries they touch. The numbers are not directly comparable, but the gap is large. This is coverage that did not exist before, on the shipped binaries, from tests we already had. Treat it as one measurement with blind spots, not a verdict.

Coverage is not the same as catching a bug. The local build with the tests running did find a double free in the `dot` 16.1.0 build in Factory, in the graphviz `test_1554` case. That is one concrete bug the suite caught while the build was still in Factory. It is the strongest argument for this work I can give.

## What's next

The remaining 24 accepted packages need to reach Tumbleweed. After that the interesting part starts. I want to wire the rest of these suites into openQA, so the tests run against the installed package on every Factory build instead of only on my laptop.

The openQA module is simple. Install the `-tests` package and the runner, then run the same command the upstream suite expects. For many packages that is [`gnome-desktop-testing-runner`](https://gitlab.gnome.org/GNOME/gnome-desktop-testing) `<name>`. For others it is a small upstream script. Where it makes sense, I want to do it in an agnostic way, so the same module works on openSUSE and SLE. I wrote about that approach in [Speeding up tests]({{< ref "2026-09-28-Speeding-up-tests.md" >}}).

This is not only a plan. Three of the July packages are already wired into openQA with agnostic tests. Each test installs the `-tests` subpackage and runs its suite. They are scheduled in the Tumbleweed jobs on [openqa.opensuse.org](https://openqa.opensuse.org) and run there now.

| Subpackage | Test | Job |
|---|---|---|
| `libsoup-tests` | [`testLibsoup`](https://github.com/os-autoinst/os-autoinst-distri-opensuse/tree/master/data/console/openqa_agnostic/python/testLibsoup) | [6409440](https://openqa.opensuse.org/tests/6409440) |
| `glib-networking-tests` | [`testGlibNetworking`](https://github.com/os-autoinst/os-autoinst-distri-opensuse/tree/master/data/console/openqa_agnostic/python/testGlibNetworking) | [6409440](https://openqa.opensuse.org/tests/6409440) |
| `evolution-data-server-tests` | [`testEvolutionDataServer`](https://github.com/os-autoinst/os-autoinst-distri-opensuse/tree/master/data/console/openqa_agnostic/python/testEvolutionDataServer) | [6409441](https://openqa.opensuse.org/tests/6409441) |

Three packages out of 70 is a small start, but it shows that the path works and that the same pattern fits the rest.

SLE is a separate step. The Factory change comes first. The maintenance request follows, with the test set and the dependencies adapted to the older codestream. That workflow is slower and more gated for a reason, and I do not want to rush it.

And I need to keep watching. A green test today does not prove it stays green. If a test becomes flaky or needs maintenance, I will fix it, skip it by name, or turn the subpackage off. A broken test should never hold up a release or a maintenance update.

The agents are running as I write this, somewhere in the middle of the backlog. I expect about 50 more `-tests` subpackages from them. I will keep the pace to what reviewers can handle. The code that does the work is at [github.com/bzoltan1/test-enabler](https://github.com/bzoltan1/test-enabler).

If the tests are already written, let's use them and ship them.
