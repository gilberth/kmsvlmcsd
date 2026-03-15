# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

[byterover-mcp]

# important
always use byterover-retrieve-knowledge tool to get the related context before any tasks
always use byterover-store-knowledge to store all the critical informations after sucessful tasks

## Project Overview

**vlmcsd** is a KMS (Key Management Service) emulator server written in C that allows activating Microsoft Windows and Office products on a local network. The project generates three binaries: `bin/vlmcsd` (server), `bin/vlmcs` (test client), and `bin/vlmcsdmulti` (multi-call binary).

## Build Commands

The project uses GNU Make. Always use `make` (gmake on BSD systems).

```bash
# Standard build (full features + internal crypto)
make

# Recommended production build
make FEATURES=full CRYPTO=openssl STRIP=1

# With hardware AES acceleration
make FEATURES=full CRYPTO=openssl_with_aes STRIP=1

# Embedded/minimal build
make FEATURES=embedded CRYPTO=internal STRIP=1

# Clean
make clean

# Show all options
make help
```

### Key Build Options

| Option | Values | Description |
|--------|--------|-------------|
| `FEATURES` | `full`, `most`, `embedded`, `autostart`, `inetd`, `minimum`, `fixedepids` | Feature set |
| `CRYPTO` | `internal`, `openssl`, `openssl_with_aes`, `polarssl`, `windows` | Crypto backend |
| `STRIP` | `0`, `1` | Strip debug symbols |
| `CONFIG` | `<file>.h` | Custom config header (default: `src/config.h`) |
| `VERBOSE` | `1`, `3` | Build verbosity |

### Dependencies

```bash
# Ubuntu/Debian
sudo apt-get install -y build-essential gcc make libssl-dev pkg-config
```

## Testing

```bash
# Start server in foreground/debug mode
bin/vlmcsd -D -e

# Test with local client
bin/vlmcs -v localhost

# Test against remote server
bin/vlmcs -v <SERVER_IP>
```

## Docker

```bash
# Build image
docker build -t vlmcsd .

# Run container
docker run -d --name vlmcsd --restart unless-stopped -p 1688:1688 vlmcsd

# With docker-compose
docker-compose up -d

# View logs
docker logs -f vlmcsd

# Test inside container
docker exec vlmcsd /usr/bin/vlmcs -v localhost
```

`Dockerfile.secure` and `docker-compose.secure.yml` provide a hardened variant.

## Architecture

The build system (GNUmakefile) delegates compilation to `src/GNUmakefile`. The source tree is organized as:

- **`src/vlmcsd.c`** – KMS server main entry point
- **`src/vlmcs.c`** – KMS test client
- **`src/kms.c` / `src/kms.h`** – Core KMS protocol implementation
- **`src/kmsdata.c` / `src/kmsdata-full.c`** – KMS activation data (product keys, EPIDs)
- **`src/rpc.c`** – MS-RPC protocol layer
- **`src/network.c`** – Network/socket handling
- **`src/crypto*.c`** – Crypto backends (internal, openssl, polarssl, windows)
- **`src/config.h`** – Compile-time configuration (HWID, version, defaults)

### Configuration

- **`src/config.h`** – Compile-time defaults. Do not modify directly; copy to a custom file and pass `CONFIG=myconfig.h`
- **`etc/vlmcsd.ini`** – Runtime configuration (EPIDs, HWIDs, port, logging)
- **`etc/vlmcsd.kmd`** – KMS data file (product activation data)

### Systemd Service (Ubuntu)

After installation via `scripts/install-ubuntu.sh`:
- Binary: `/usr/local/bin/vlmcsd`
- Config: `/etc/vlmcsd/vlmcsd.ini`
- Logs: `journalctl -u vlmcsd` or `/var/log/vlmcsd.log`
- Port: `1688/tcp`

```bash
sudo systemctl status vlmcsd
sudo systemctl restart vlmcsd
sudo journalctl -u vlmcsd -f
```

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- **`build-ubuntu-x64.yml`** – Builds matrix of `features × crypto` variants, runs functionality tests, publishes artifacts and GitHub Releases on tags
- **`docker-publish.yml`** – Builds and publishes Docker image to `ghcr.io/gilberth/kms`

Releases are triggered by pushing a `v*` tag.
