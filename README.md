# par2cmdline

Container images with [par2cmdline](https://github.com/Parchive/par2cmdline), the reference implementation of the PAR 2.0 format. `par2` creates recovery files for a set of files, and later uses them to verify the files and to repair or recreate the ones that are damaged or missing. The default image also contains 7-Zip, for splitting data into archive volumes before protecting them. Ubuntu 26.04 and Alpine 3.24 package par2cmdline 1.1.1; these images compile the current release from its signed tarball on both, and are rebuilt when par2cmdline publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the Parchive project. Report problems with the image in this repository and par2cmdline bugs [upstream](https://github.com/Parchive/par2cmdline/issues).

## Quick start

Create recovery files for an archive:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/par2cmdline \
  create -r10 backup.par2 backup.tar
```

par2 divides the files into blocks (2000 by default) and `-r10` adds recovery blocks amounting to 10% of them; the default is 5%. It writes `backup.par2`, which holds the names and checksums of the files, and recovery files such as `backup.vol000+01.par2` and `backup.vol001+02.par2`, whose names give the number of the first recovery block in the file and how many it holds. Keep them next to the files they protect. Later, check the files and repair them:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/par2cmdline \
  verify backup.par2

docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/par2cmdline \
  repair backup.par2
```

A repair rebuilds as many damaged or missing blocks as there are recovery blocks. It renames each damaged file with a numbered extension, such as `backup.tar.1`, and writes the repaired copy in its place; `-p` deletes those copies and the PAR2 files once the repair succeeds, and `-i` repairs in place without a copy. The exit status says what par2 found:

| Status | Meaning |
|---|---|
| 0 | The files are intact, or the repair succeeded |
| 1 | Files are damaged or missing, and there are enough recovery blocks to repair them (`verify`) |
| 2 | There are not enough recovery blocks; par2 prints how many more it needs |
| 3 | Invalid command line |
| 4 | The PAR2 files do not hold enough information to check the files |
| 5 | The repair finished, but the files still do not match |
| 6 | A file could not be read or written |
| 7 | Internal error |
| 8 | Memory ran out |
| 9 | Stopped by SIGINT or SIGTERM |

The entrypoint runs `par2` under `tini` in `/work`, so paths are relative to the directory you mount. `par2create`, `par2verify` and `par2repair` are links to `par2` that run that operation. `par2 --help` lists every option, and the [par2cmdline README](https://github.com/Parchive/par2cmdline#using-par2cmdline) explains block sizes, recovery file layouts and adding recovery data later.

## Protecting a directory

The PAR2 files record the names of the files relative to the directory they are in, or to the directory given with `-B`. `-R` also takes files from subdirectories. Quote the pattern so that par2 matches it at every depth instead of the shell matching it in one directory:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/par2cmdline \
  create -r10 -R photos/photos.par2 'photos/*.jpg'
```

A set covers at most 32768 source blocks. `verify` and `repair` look for the files under their recorded names, and also scan any files you list after the `.par2` file: their intact blocks count toward a repair, and `repair` renames a complete copy found under another name back to its recorded name. A repair does not write through a symbolic link to a place outside the directory of the set: par2cmdline 1.2.0 fixed this for a dangling link in place of a file, and 2.0.0 for a link in place of a subdirectory ([GHSA-cw55-67pr-cr5w](https://github.com/Parchive/par2cmdline/security/advisories/GHSA-cw55-67pr-cr5w)).

## Memory and threads

par2 starts one thread per CPU it can see and sizes its buffers from the host's total memory. It does not see the limits that `--cpus` and `--memory` set on a container, so pass `-t` (threads) and `-m` (memory in MB) that fit inside them:

```sh
docker run --rm --cpus 4 --memory 2g --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/par2cmdline create -t4 -m1024 -r10 backup.par2 backup.tar
```

`-T` sets how many files are read at the same time, 2 by default. par2 computes CRC32 checksums with PCLMULQDQ on x86-64 and with the CRC32 instructions on arm64 when the CPU has them; the Reed-Solomon code has no SIMD version. par2cmdline-turbo, a separate fork with faster Reed-Solomon code, is not part of these images.

## Split archives (default image)

PAR2 works on any files. A common layout is an archive split into volumes with recovery files for all of them, which the default image makes with 7-Zip:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint sh \
  ghcr.io/randomcontainers/par2cmdline -c '7zz a -v1g backup.7z photos && par2 create -r10 backup.par2 backup.7z.*'
```

When volumes are damaged or lost and the recovery files hold enough blocks, `repair backup.par2` restores them, and `7zz x backup.7z.001` then extracts the archive. Run `7zz` directly with `--entrypoint 7zz`. The [7zip repository](https://github.com/randomcontainers/7zip) describes the formats it reads and writes.

## What is in the image

| | slim | default |
|---|---|---|
| `par2`, with the `par2create`, `par2verify` and `par2repair` links | yes | yes |
| 7-Zip (`7zz` and the `7z` link) | no | yes |

par2 is compiled with the copy of the cxxopts option parser in the release tarball. 7-Zip is the [randomcontainers/7zip](https://github.com/randomcontainers/7zip) build.

Not included: the `libpar2` library and headers for building your own programs, and the man pages. The CMake options and the output of `par2 -V` are in `/usr/local/share/randomcontainers/par2cmdline/buildinfo`.

## Default or slim

Use the default image (`latest`) to split data into 7z volumes and protect them in one container, as shown above. `slim` has only par2. Use it to protect files that are already packed, or as the base of your own image.

The default image includes 7-Zip, which is licensed under the GNU Lesser General Public License (LGPL-2.1-or-later), and its RAR decoders carry the unRAR license restriction. Use `slim` if your policy excludes either. The default image is also published as `ghcr.io/randomcontainers/par2cmdline-7zip`, built in the [par2cmdline-7zip](https://github.com/randomcontainers/par2cmdline-7zip) repository with the same contents and a different digest.

## Tags

`<version>` is a par2cmdline release such as `2.0.0`. `<minor>` and `<major>` are its shorter forms, `2.0` and `2`, and follow the newest release in that series.

| Default (with 7-Zip) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current par2cmdline version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

`verify` only reads, so a read-only mount (`:ro`) is enough for it. `create` and `repair` write next to the files and need a writable mount, and a repair needs room for a second copy of each damaged file unless you pass `-i`.

## Extending the slim image

Use a `slim` tag as the base for your own image. It has no 7-Zip, so 7-Zip updates do not rebuild it. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/par2cmdline:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends rsync \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache rsync`. The entrypoint is `["tini", "--", "par2"]`; set your own `ENTRYPOINT` if your image runs a script. The packages par2 needs are listed in `/usr/local/share/randomcontainers/par2cmdline/runtime-deps`. To pick up new par2cmdline releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/par2cmdline:latest \
  --repo randomcontainers/par2cmdline --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/par2cmdline:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/par2cmdline
```

Images from `ghcr.io/randomcontainers/par2cmdline-7zip` are built in [randomcontainers/par2cmdline-7zip](https://github.com/randomcontainers/par2cmdline-7zip), so use `randomcontainers/par2cmdline-7zip` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/par2cmdline:latest --format '{{ json .SBOM }}'
```

par2 is compiled here, so it is not in the SBOM and image scanners do not check it. Its version is in `/usr/local/share/randomcontainers/par2cmdline/version`.

Before compiling, the build checks the tarball against the SHA-256 recorded in `package.yml` and its signature against Ike Devolder's release signing key in `keys/par2cmdline-release.gpg` (fingerprint `DB22 77BC D500 AA38 2561 0BDD DB32 3392 796C A067`). It then runs upstream's test suite, unit tests and the shell scripts that create, damage and repair sample sets, and stops if any of them fails.

## Updates

The project checks the releases of [Parchive/par2cmdline](https://github.com/Parchive/par2cmdline/releases) several times a day and skips pre-releases. A release is picked up once it is 72 hours old, which leaves time for a quick fix release to replace it. Its tarball is checked against the release's `checksums.sha512`, the new version and the tarball's SHA-256 are committed to `package.yml`, and the images are rebuilt. A release signed with a key that is not in `keys/par2cmdline-release.gpg` fails to build until the key is added, and so does a release that adds a library under `libs/` besides cxxopts, until the build copies its license. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new 7-Zip image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t par2cmdline:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

## Licenses

par2cmdline is licensed under the GNU General Public License, version 2 or later (GPL-2.0-or-later). par2 is compiled with cxxopts, the option parser in the tarball's `libs/cxxopts`, which is under the MIT license, and with the Unicode tables in `src/unicodedata.h`, which are generated from the Unicode Character Database and covered by the Unicode License v3 (Unicode-3.0). The image's license label is `GPL-2.0-or-later AND MIT AND Unicode-3.0`. par2cmdline's `COPYING`, the cxxopts license (`cxxopts-LICENSE`) and `Unicode-3.0` (the Unicode License v3) are in `/usr/local/share/randomcontainers/par2cmdline/licenses/`.

The corresponding source for each image:

- par2cmdline: every version has a GitHub release in this repository, named `v<version>`, with the exact `par2cmdline-<version>.tar.gz` that was compiled and its signature. The build applies no patches. `/usr/local/share/randomcontainers/par2cmdline/source` lists that release and the upstream download URLs.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every CMake option.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The default image adds 7-Zip, licensed under LGPL-2.1-or-later with BSD-licensed parts and the unRAR license restriction; see [randomcontainers/7zip](https://github.com/randomcontainers/7zip#licenses) for its sources and license files. The default image's license label is `GPL-2.0-or-later AND MIT AND Unicode-3.0 AND LGPL-2.1-or-later AND BSD-2-Clause AND BSD-3-Clause AND LicenseRef-7-Zip-unRAR`. The C++ runtime and the other Ubuntu and Alpine packages in the images keep their own licenses.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
