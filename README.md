# Kali

Multi-platform Docker image and GitHub Action with Kali Linux and a selection of its tools (`nmap`, `smbclient`, `tor`, `openssl`, `python3`...).

Use it as a [GitHub Action](#use-as-a-github-action) or as a [Docker image](https://hub.docker.com/r/leplusorg/kali).

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](kali/Dockerfile)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub-Marketplace-blue)](https://github.com/marketplace/actions/kali-linux-toolbox)
[![Docker Build](https://github.com/leplusorg/docker-kali/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-kali/actions?query=workflow:"Docker"+branch:main)
[![Action Test](https://github.com/leplusorg/docker-kali/actions/workflows/action-test.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-kali/actions?query=workflow:"Action%20Test"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/kali)](https://hub.docker.com/r/leplusorg/kali)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/kali)](https://hub.docker.com/r/leplusorg/kali)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-kali?sort=semver)](https://hub.docker.com/r/leplusorg/kali)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10069/badge)](https://www.bestpractices.dev/projects/10069)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-kali/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-kali)

## Example

**Mac/Linux**

```bash
docker run -it --user="$(id -u):$(id -g)" -v "$(pwd):/tmp" leplusorg/kali
```

Add the `--rm` option if you want to discard the container when you exit it.

**Windows**

In `cmd`:

```batch
docker run -it -v "%cd%:/tmp" leplusorg/kali
```

In PowerShell:

```pwsh
docker run -it -v "${PWD}:/tmp" leplusorg/kali
```

Add the `--rm` option if you want to discard the container when you exit it.

## Use as a GitHub Action

This repository is also a GitHub Action, so you can run any of the tools
bundled in the image (`nmap`, `smbclient`, `openssl`, `tor`, `dig`, `ssh`,
`curl`, `python3`...) directly in a workflow, without writing your own
`docker run` command.

```yaml
jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          # Don't leave the workflow token in .git/config, where the container
          # could read it from the mounted workspace.
          persist-credentials: false
      - name: Scan a host
        uses: leplusorg/docker-kali@e732938b2a4513344d271d142b3b1536127df21e # v2027.1.0
        with:
          network: default
          args: nmap -sV -oN scan.txt scanme.nmap.org
```

Only scan or probe hosts you own or are explicitly authorized to test.
`scanme.nmap.org` above is a host the Nmap project provides for that purpose.

The command runs against your checked-out repository (`$GITHUB_WORKSPACE`),
as the workflow's own user, so any files it produces (such as `scan.txt`
above) are written back next to your sources and owned by the runner user.

### Network access

By default the container runs with **no network access** (`network: none`), so
even a compromised image or a malicious input file could not send anything out
of the runner. Most of the tools in this image are there to talk to something,
so you will usually have to enable the network explicitly, as in the example
above.

Commands that only read local files work with the default:

```yaml
- name: List the addresses of a range
  uses: leplusorg/docker-kali@e732938b2a4513344d271d142b3b1536127df21e # v2027.1.0
  with:
    # A list scan ("-sL") with no name resolution ("-n") sends no packets.
    args: nmap -sL -n 10.0.0.0/24 -oN hosts.txt
```

When a command fails while the network is disabled, the action logs a notice
reminding you of this setting.

### Keeping the workflow token out of the container

The container only sees your workspace, not the workflow's environment or
secrets. However, `actions/checkout` stores the workflow's `GITHUB_TOKEN` in
`.git/config` by default, and that file is inside the mounted workspace. You
can keep the token out of reach in either of these ways:

- **Recommended:** set `persist-credentials: false` on `actions/checkout`, as in
  the examples above, unless a later step needs to push with that token.
- Keep the default `network: none`, so that even if the token can be read it
  cannot be sent anywhere.

Doing both gives the strongest protection. If you need both network access
and persisted credentials, consider running this action before the steps that
need the token, or checking out with a token that has only `contents: read`
permission.

### Choosing the version

The action runs the `leplusorg/kali` image matching the release you pin it to:
`leplusorg/docker-kali@v2027.1.0` runs image `leplusorg/kali:2027.1.0`. The
action reads the version from its own code (the [`VERSION`](VERSION) file,
which is also what names each release), so pinning to the release's full commit
SHA works the same way and is the safest option, since a SHA cannot be moved
like a tag can. That is the form the examples above use:

```yaml
- uses: leplusorg/docker-kali@e732938b2a4513344d271d142b3b1536127df21e # v2027.1.0
```

Because the image version, the GitHub release and the Git tag are always the
same value, pinning the action gives you a reproducible tool set without any
extra configuration, and Dependabot or Renovate can update the pin (using the
trailing `# v2027.1.0` comment) with nothing else to keep in sync.

Versions are calendar versions, `YYYY.M.PATCH`: this image is built from [Kali
Linux rolling](https://www.kali.org/docs/general-use/kali-branches/), whose
base image carries no version of its own, so the image is released every month
with the packages current at that point, and the patch number is only
increased when a second release is needed in the same month. Each release also
moves the shorter `2027.1` and `2027` tags and `latest`, which are convenient
but not reproducible, so pin the full version. `leplusorg/kali:main` is
rebuilt at least once a week from the rolling packages (see [Release
schedule](#release-schedule)), but it is a moving tag, not a release, so it is
not recommended for pinning.

A commit that is not a release (for example a branch, or `@main`) runs the
image named by its own `VERSION` file, which is normally the latest release
before it. If that version has not been released yet (for example on the pull
request that bumps `VERSION`), the action logs a warning and uses the `latest`
image instead. You can always select a specific tag explicitly with the
`version` input:

```yaml
- uses: leplusorg/docker-kali@e732938b2a4513344d271d142b3b1536127df21e # v2027.1.0
  with:
    version: 2027.1.0
    args: nmap -sL -n 10.0.0.0/24 -oN hosts.txt
```

### Inputs

| Input     | Required | Default        | Description                                                                                                        |
| --------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------------------ |
| `args`    | yes      |                | Command to run inside the container. Interpreted by `/bin/sh`, so pipes, redirects and multiple commands work.     |
| `version` | no       | pinned release | Tag of the `leplusorg/kali` image to run, e.g. `2027.1.0`.                                                         |
| `workdir` | no       | `.`            | Directory, relative to the workspace, in which to run the command.                                                 |
| `network` | no       | `none`         | Docker network mode. Set to `default` if the command needs network access (see [Network access](#network-access)). |

### Action security

This action is designed to minimise supply-chain risk for its users:

- It runs a **published, signed** image of `leplusorg/kali`. Set `version` to a
  full version tag such as `2027.1.0` (see [Choosing the
  version](#choosing-the-version)) to pin the single build that was published
  for that release.
- The `args` input is passed to the container through an environment variable
  and is **never interpolated into the runner's shell**, so it cannot inject
  commands into the runner. Your command is only ever evaluated inside the
  sandboxed container.
- The container runs unprivileged (`--security-opt no-new-privileges`, mapped
  to the workflow user), and has **no network access by default**
  (`network: none`), so nothing can be sent out of the runner unless you opt
  in.

For the strongest guarantees, pin the action to the full commit SHA of a
release rather than to a tag or to `@main`, and check out without persisting
the workflow token (see
[Keeping the workflow token out of the container](#keeping-the-workflow-token-out-of-the-container)).

Each `leplusorg/kali` image is published and signed with [Sigstore](#sigstore)
by this repository's own workflow.

### Requirements

The action uses Docker and therefore requires a Linux runner (for example
`ubuntu-latest`) with Docker available, which is the case for GitHub-hosted
Linux runners.

## Release schedule

A new version is released automatically every month, on the third Tuesday. At
14:21 UTC that day, a workflow opens a pull request that bumps the
[`VERSION`](VERSION) file to `YYYY.M.0` for the current month, and the pull
request merges itself once the required checks pass. The merge creates the
`vYYYY.M.0` GitHub release, which builds the image from the release's commit,
with the Kali rolling packages current at that point, and publishes it as
`YYYY.M.0`, moving the `YYYY.M`, `YYYY` and `latest` tags to it. So the
release normally comes out the same day, later only if a check fails and has
to be fixed first.

Additional releases in the same month (`YYYY.M.1` and so on) are only made by
hand, when a fix cannot wait for the next monthly release.

The release notes include a "Security Fixes" section listing the
vulnerabilities the release fixes: the ones that
[OSV-Scanner](https://google.github.io/osv-scanner/) reports in the image of
the previous release but no longer in the new one. Both images are compared
through the SBOMs attached to them, scanned together against the same
vulnerability database. OSV has no data for Kali, so this section covers
the Python and other language packages of the image but not its Kali (deb)
packages.

Between releases, the `main` tag is rebuilt on every change to the `main`
branch and every Sunday (scheduled at 00:21 UTC, although GitHub may start it
later), so that it picks up the latest package updates. The weekly rebuild is
also tagged `nightly`. Both are moving tags, not releases, so they are not
recommended for pinning.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/kali --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/kali --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/kali --certificate-identity-regexp 'https://github\.com/leplusorg/docker-kali/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/kali:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Request new tool

Please use [this link](https://github.com/leplusorg/docker-kali/issues/new?assignees=thomasleplus&labels=enhancement&template=feature_request.md&title=%5BFEAT%5D) (GitHub account required) to request that a new tool be added to the image. I am always interested in adding new capabilities to these images.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
