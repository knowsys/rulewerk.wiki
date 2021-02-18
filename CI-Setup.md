The current Continous Integration (CI) pipeline uses [Github
actions](https://docs.github.com/en/actions) to run tests for each
push and all pull request. Code coverage information is collected and
pushed to
[coveralls.io](https://coveralls.io/github/knowsys/rulewerk).

### Overview

The workflow is described in
[.github/workflows/tests.yml](https://github.com/knowsys/rulewerk/blob/master/.github/workflows/tests.yml). It
uses the `checkout` action to obtain the current source code, and the
`install-nix` and `cachix-action` actions to install the `nix` package
manager, as well as set up the
[cachix](https://app.cachix.org/cache/knowsys) binary cache. Then,
before running the tests, information on the commit being built is
written to environment variables, so it can be passed on to the
`coveralls:report` goal for submitting the code coverage
information. This largely follows this
[approach](https://nix.dev/tutorials/continuous-integration-github-actions.html). The
`nix-shell` environment that the test are run in is declared in
[shell.nix](https://github.com/knowsys/rulewerk/blob/master/shell.nix),
which specifies dependencies on maven, the JDK, and the VLog library,
registers the latter with maven, and installs any Java dependencies.

### Building VLog

VLog (and, particularly, the `jvlog.jar` library) is built as a
[Nix](https://nixos.org/guides/how-nix-works.html) package. Over the
`build-vlog-library.sh` script, this offers some advantages: Nix
packages specify **declaratively** how to build a package, and
building them is **deterministic**. This enables easy caching, since
as long as the inputs do not change, the cache remains
valid. Currently, [KOGNAC](https://github.com/karmaresearch/kognac),
[Trident](https://github.com/karmaresearch/trident/), and
[VLog](https://github.com/karmaresearch/vlog/) all require patches to
their `CMakeLists.txt` to work with the provided `lz4` libraries from
the system.

#### Testing locally

Having installed
[Nix](https://nixos.org/download.html#nix-verify-installation)
locally, run `nix-build` from the
[vlog](https://github.com/knowsys/rulewerk/tree/master/vlog)
directory. This might take some time, but should create (links to)
directories named `result`, `result-2`, and `result-3`, containing the
binaries built for [KOGNAC](https://github.com/karmaresearch/kognac),
[Trident](https://github.com/karmaresearch/trident/), and
[VLog](https://github.com/karmaresearch/vlog/), respectively. Run
`nix-shell` from the [top-level
directory](https://github.com/knowsys/rulewerk/tree/master/) to get a
shell session that has a maven repository with the VLog java library
and all dependencies installed.

#### Updating to a new VLog version

To ensure determinism, the versions of
[KOGNAC](https://github.com/karmaresearch/kognac),
[Trident](https://github.com/karmaresearch/trident/), and
[VLog](https://github.com/karmaresearch/vlog/) used are pinned to
specific git commits. These commits, along with their hashes, are
specified in
[vlog/kognac.nix](https://github.com/knowsys/rulewerk/blob/master/vlog/kognac.nix),
[vlog/trident.nix](https://github.com/knowsys/rulewerk/blob/master/vlog/trident.nix),
and
[vlog/vlog.nix](https://github.com/knowsys/rulewerk/blob/master/vlog/vlog.nix),
respectively. To update to a new version, change the `rev = "…";` and
`sha256 = "…";` lines in the `pkgs.fetchgit` calls in those files. To
compute the sha256 hashes, you can use `nix-prefetch-git`. It might
also be necessary to update the files referenced in the `patches = [ …
];` line, should the `CMakeLists.txt` of these projects change.

### Caching

Caching is provided by the
[cachix](https://app.cachix.org/cache/knowsys) binary cache, which
automatically caches all built Nix artefacts.

#### Updating to a new JDK version

The JDK version is specified in
[vlog/default.nix](https://github.com/knowsys/rulewerk/blob/master/vlog/default.nix),
where `jdk = pkgs.jdk8_headless;` imports the headless version of the
Java 8 JDK from [Nixpkgs](https://github.com/NixOS/nixpkgs). To update
to, e.g., Java 11, change this line to `jdk = pkgs.jdk11_headless;`.

### Coverage

Coverage information is collected by `jacoco-maven-plugin`, configured
in
[pom.xml](https://github.com/knowsys/rulewerk/blob/master/pom.xml). Although
unfortunate, the duplicated exclusions appear to be necessary, since
otherwise the `coveralls-maven-plugin` will be unable to find the
source code for the generated parser code. Coverage information is
aggregated in the `coverage` module, configured in
[coverage/pom.xml](https://github.com/knowsys/rulewerk/blob/master/coverage/pom.xml). To
ensure accurate aggregation, all maven modules need to be registered
as a dependency of the `coverage` module. Coverage information is
pushed to [coveralls.io](https://coveralls.io/github/knowsys/rulewerk)
by the `coveralls-maven-plugin`.

### TODOs

While already working, the process can still be improved:
* Cache maven dependencies: Currently, the build process runs
   completely inside an ephemeral `nix-shell`, starting from an empty
   maven repository. Consequentially, all project dependencies are
   downloaded for each build. Building a repository containing all
   dependencies with `nix-build` would allow those artifacts to be
   cached and thus significantly speed up testing. A possible way to
   achieve this might be
   [mvn2nix](https://github.com/fzakaria/mvn2nix). This might require
   additional steps when upgrading dependencies, since versions will
   need to be pinned to achieve determinism.
* Although `nix` is available for, e.g., macOS, the packages have only
   been tested on Linux and might require adaption to successfully
   build there.
