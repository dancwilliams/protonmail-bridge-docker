# ProtonMail Bridge Docker Container

![build badge](https://github.com/dancwilliams/protonmail-bridge-docker/workflows/build%20from%20source/badge.svg)
![version badge](https://img.shields.io/docker/v/dancwilliams/protonmail-bridge)
![image size badge](https://img.shields.io/docker/image-size/dancwilliams/protonmail-bridge/latest)
![docker pulls badge](https://img.shields.io/docker/pulls/dancwilliams/protonmail-bridge)

An unofficial Docker container for the [Proton Mail Bridge](https://proton.me/mail/bridge), maintained by the community. This is a fork of [shenxn/protonmail-bridge-docker](https://github.com/shenxn/protonmail-bridge-docker), kept up to date and actively maintained.

- **Docker Hub:** [dancwilliams/protonmail-bridge](https://hub.docker.com/r/dancwilliams/protonmail-bridge)
- **GitHub:** [dancwilliams/protonmail-bridge-docker](https://github.com/dancwilliams/protonmail-bridge-docker)
- **GHCR:** `ghcr.io/dancwilliams/protonmail-bridge-docker`

## What's different from upstream

This fork includes fixes and improvements that are not yet merged upstream:

- **Fixes v3.22.0+** — adds missing `libfido2` and `libcbor` runtime dependencies that caused containers to fail to start
- **Auto-updater disabled** — the bridge's built-in self-updater is turned off and any update it previously downloaded is discarded at startup; version management is handled by the container image itself (no more broken arm64 containers due to the launcher running an amd64 download)
- **Long-uptime stability fix** — replaced the fragile stdin pipe with `sleep infinity`, preventing the bridge from detaching after several days of uptime
- **Stale GPG socket cleanup** — removes leftover `S.gpg-agent` sockets on startup, preventing auth failures after container restarts
- **Health check** — Docker reports container health based on whether the SMTP and IMAP ports actually answer (STARTTLS or SSL mode)
- **Automated version tracking** — new Proton Bridge releases are detected within 24 hours of Proton marking them "latest" on GitHub, and the resulting version-bump PR merges itself once the test build passes, triggering a new multi-arch image build

## Migrating to this image

For most users, upgrading is:

```
docker compose pull && docker compose up -d
```

or `docker pull dancwilliams/protonmail-bridge` + container restart. No re-initialization is required.

### Breaking changes

**arm/v7 removed (v3.22.0+)**
32-bit ARM is no longer supported. The upstream `go-libfido2` dependency is incompatible with 32-bit ARM and there is no fix available upstream. Users on arm/v7 hardware should stay on an older image tag or switch to a supported platform.

**Tag format changed**
Tags no longer carry a `-build` suffix. If you were pinning to a tag like `v3.21.2-build`, update your compose file or run command to use `v3.21.2` instead. Users tracking `latest` are unaffected.

**Auto-updater disabled**
The bridge's built-in self-updater downloads Proton's amd64 Linux build into the data volume, and the bridge launcher runs that copy on the next start instead of the image's binaries. On arm64 that meant an `exec format error` crash loop after every upstream release; on amd64 it silently ran a version the image never shipped. The entrypoint now deletes any staged download before launch and, on first start, turns auto-update off in the bridge's settings. Version updates come exclusively through new container image releases, which this repository handles automatically via a daily version check. To re-enable auto-update for some reason, run `init` and use `updates autoupdates enable`; the staged download will still be discarded on each restart.

## Architectures

Images are built for the following platforms from source:

| Architecture | Supported |
|---|---|
| `linux/amd64` | Yes |
| `linux/arm64/v8` | Yes |
| `linux/arm/v7` | No — upstream go-libfido2 dependency does not support 32-bit ARM as of v3.22.0 |
| `linux/riscv64` | Yes |

## Tags

| Tag | Description |
|---|---|
| `latest` | Most recent build of the most recent Proton Bridge version |
| `v3.x.x` | Most recent build of that Proton Bridge version |
| `v3.x.x-N` | Immutable. Container build revision `N` of that Proton Bridge version. Every rebuild of the same upstream version (entrypoint fix, base image update, dependency change) gets the next `N`; a new upstream version restarts at `1`. Pin to this if you need a build that never changes underneath you. |

The version number always matches upstream Proton Bridge. This project never invents its own upstream-looking version (there will not be a `v3.26.1` unless Proton ships one).

## Initialization

Before running the container for the first time, you must initialize it and log in to your Proton account.

**Using `docker run`:**
```
docker run --rm -it -v protonmail:/root dancwilliams/protonmail-bridge init
```

**Using Docker Compose:**
```
docker compose run protonmail-bridge init
```

Wait for the bridge to start, then you will see the [Proton Bridge interactive shell](https://proton.me/support/bridge-cli-guide). Use the `login` command and follow the prompts to add your account. Once logged in, run `info` to see the IMAP/SMTP credentials your mail client will need. Then run `exit` to quit. You may need `CTRL+C` to exit the container entirely.

The credentials shown by `info` are what you enter in your email client — not your Proton account password.

## Run

**Using `docker run`:**
```
docker run -d \
  --name=protonmail-bridge \
  -v protonmail:/root \
  -p 1025:25/tcp \
  -p 1143:143/tcp \
  --restart=unless-stopped \
  dancwilliams/protonmail-bridge
```

**Using Docker Compose:**
```
docker compose up -d
```

See the included [docker-compose.yml](docker-compose.yml) for a working example. It tracks `latest`; to pin a build that never changes underneath you, replace the tag with a `v3.x.x-N` tag from [Tags](#tags).

A running bridge logs almost nothing: a `Starting Proton Mail Bridge` line and usually a dbus `Failed to add test credentials to keychain` warning, which is harmless. The ASCII banner older images printed on every start came from the interactive shell, which now runs only during `init` and once on the first start of a new volume. To check that the bridge works, look for `healthy` in the STATUS column of `docker ps`, then connect your mail client.

## Security

Running the commands above exposes the bridge on all network interfaces. If you are on an untrusted network or a machine with a public IP, restrict the ports to localhost:

```
docker run -d \
  --name=protonmail-bridge \
  -v protonmail:/root \
  -p 127.0.0.1:1025:25/tcp \
  -p 127.0.0.1:1143:143/tcp \
  --restart=unless-stopped \
  dancwilliams/protonmail-bridge
```

If you only need outgoing email (e.g. for notifications), you can omit port `1143` (IMAP) entirely.

### Credential storage

By default, the container stores Protonmail credentials in a `pass` password store backed by a GPG key without a passphrase. This means if the Docker volume is stolen, the credentials can be recovered.

To encrypt the GPG key with a passphrase, set the `KEYRING_PASSPHRASE` environment variable:

**docker run:**

```
docker run -d \
  --name=protonmail-bridge \
  -v protonmail:/root \
  -p 1025:25/tcp \
  -p 1143:143/tcp \
  -e KEYRING_PASSPHRASE=your-passphrase-here \
  --restart=unless-stopped \
  dancwilliams/protonmail-bridge
```

**docker compose:**

```yaml
environment:
  - KEYRING_PASSPHRASE=your-passphrase-here
```

> **Note:** Adopting this on an existing setup requires re-running `init` with the environment variable set. This will regenerate the GPG key and you will need to re-authenticate with Protonmail.

### Running as non-root

By default the container runs as root. To run the bridge as an unprivileged user instead, start it as uid `1000` (the `bridge` user shipped in the image). The volume stays mounted at `/root`, which remains `HOME`.

**docker run:** add `--user 1000:1000` to both the `init` and the run commands.

**docker compose:**

```yaml
user: "1000:1000"
```

A fresh named volume works as is: Docker seeds it from the image's `/root`, which belongs to uid 1000. A bind mount is not seeded, so hand the host directory to uid 1000 beforehand (`chown 1000:1000 <dir>`). A volume created while the container ran as root belongs to root and must be handed over once, with the container stopped:

```
docker run --rm --user 0 -v protonmail:/root --entrypoint chown dancwilliams/protonmail-bridge -R 1000:1000 /root
```

`--user 0` keeps the command working if you adapt it to `docker compose run` with `user:` already set.

If you skip this step, the container stops at startup with an error that shows this command.

Notes:

- The mount point must stay `/root`. The bridge records absolute paths in its vault (the IMAP cache location), so moving the volume elsewhere would orphan the cache of an existing setup.
- Another uid also works if it owns the volume. `HOME` is set to `/root` for any uid.
- Binding the container ports 25 and 143 as non-root relies on `net.ipv4.ip_unprivileged_port_start=0`, which Docker sets by default for containers in their own network namespace. With `--network host`, or on Kubernetes, set that sysctl (it is a safe sysctl in a pod `securityContext`).

### Custom TLS certificate

Bridge generates its own self-signed certificate for IMAP and SMTP with `CN=127.0.0.1` and a single IP SAN. It contains no DNS names, so any client that connects by hostname — another container reaching this one at `proton-bridge` on a shared Docker network, for example — will fail hostname verification.

Bridge can use a certificate you supply instead. Generate one with the SAN you need:

```
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=proton-bridge" \
  -addext "subjectAltName=DNS:proton-bridge"
```

Mount it somewhere that persists across restarts, either inside the existing volume or as a bind mount:

```yaml
volumes:
  - protonmail:/root
  - ./certs:/root/certs:ro
```

Then import it and restart the container:

```
docker compose run --rm protonmail-bridge init
>>> cert import
Enter the path to the cert.pem file: /root/certs/cert.pem
Enter the path to the key.pem file: /root/certs/key.pem
>>> exit
```

The choice is stored in your bridge vault and survives container updates. Clients still need to trust the issuing CA, since the certificate is self-signed.

> **Note:** Bridge stores the *paths* to the certificate and key, not their contents, and re-reads them on every start. If the files are missing or unreadable it logs a single `Failed to read certificate from file, using default` line and silently falls back to the built-in `127.0.0.1` certificate. If hostname verification still fails after importing, check the bridge log before assuming the import did not take.

The port forwarding this image uses for 25 and 143 is a plain TCP proxy, so it passes the TLS handshake and SNI through untouched.

For security vulnerability reporting, see [SECURITY.md](SECURITY.md).

## Kubernetes

There is no officially maintained Helm chart for this image. The previously referenced `k8s-at-home/charts` repository was [archived in 2022](https://github.com/k8s-at-home/charts).

As a community reference, [@sdwilsh](https://github.com/sdwilsh) maintains a [kustomize component for Proton Bridge](https://github.com/sdwilsh/ansible-playbooks/tree/main/kustomization/components/proton-bridge) that you may find useful as a starting point.

For historical context, see upstream issue [#23](https://github.com/shenxn/protonmail-bridge-docker/issues/23) (Helm) and upstream issue [#6](https://github.com/shenxn/protonmail-bridge-docker/issues/6) (non-Helm guide).

### Running `init` on Kubernetes

The bridge is the container's main process, so killing it inside a running pod ends the container and Kubernetes restarts the pod. Only one bridge can use the volume at a time. To run `init` (first login, `cert import`, `telemetry disable`, and so on):

1. Scale the deployment to zero: `kubectl scale deployment/<name> --replicas=0`.
2. Start a one-off pod from the same spec with `args: ["init"]`, `stdin: true` and `tty: true`, mounting the same volume (and the certificate volume, if any), then `kubectl attach -it <pod>`.
3. Run your commands, `exit`, delete the pod, and scale the deployment back to 1.

Replacing a certificate you already imported with `cert import` needs no `init`. Bridge re-reads the files at the stored paths on start, so update the Secret and restart the pod. A Secret mounted with `subPath` does not receive updates, so mount it as a directory.

## Bridge CLI Guide

The `init` step drops you into the bridge CLI, which can also be used to switch between combined and split address mode, configure a proxy, and more. See the [official CLI guide](https://proton.me/support/bridge-cli-guide) for details.

### Telemetry

Bridge sends Proton a daily usage heartbeat (which settings are enabled, address mode, and similar diagnostics). This image leaves that at upstream's default so each user can choose. To turn it off, open the bridge shell and disable it once; the choice is stored in your bridge vault and survives container updates:

```
docker compose run --rm protonmail-bridge init
>>> telemetry disable
>>> exit
```

This covers usage diagnostics only. Crash reports go through a separate channel that the bridge does not expose a switch for.

## Building locally

To build the image yourself:

```
cd build
docker build --build-arg version=v3.22.0 -t protonmail-bridge .
```

Replace `v3.22.0` with the desired [Proton Bridge release tag](https://github.com/ProtonMail/proton-bridge/releases).

## Version updates

This repository checks GitHub's "latest" Proton Bridge release daily. Proton typically promotes a release to "latest" one to two weeks after publishing it, and never promotes some (3.23.0 and 3.24.0 stayed pre-release), so that flag is treated as Proton's stable channel. When a new version is detected, the `VERSION` file is updated in a pull request with auto-merge enabled: if the amd64 test build passes, the PR merges itself and a new multi-arch image is built and pushed to Docker Hub and GHCR. If the test build fails (usually a new system dependency), the PR stays open for a human. Renovate keeps the Debian base image digests in the Dockerfile current; merging one of its PRs rebuilds the current version as the next revision.

## Credits

Originally created by [shenxn](https://github.com/shenxn). Scripts originally based on work by [Hendrik Meyer](https://gitlab.com/T4cC0re/protonmail-bridge-docker).
