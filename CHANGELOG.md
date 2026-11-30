# Changelog

## 0.0.4 - 2026-11-29

- Name each device from its newest DHCP lease so renamed hosts stop flipping back to old names. A device whose newest lease has expired keeps its client-list name and IP.
- List devices that hold an unexpired lease but are missing from the router client list.
- Rebuild grpcurl 1.9.4-3 with Go 1.27.4 and patched x/net, x/crypto and OpenTelemetry trace, fixing GO-2026-6599, GO-2026-6600, GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610, GO-2026-6611, GO-2026-6612, GO-2026-6613, GO-2026-6617, GO-2026-6809, GO-2026-6859 and GO-2026-6974.

## 0.0.3 - 2026-10-06

- Rebuild grpcurl with Go 1.27.1 and patched crypto dependencies.
- Bundle the patched client with Homebrew and require the rebuilt APT package.
- Add strict vulnerability scans before publishing releases.
- Remove the legacy `get_clients.sh` wrapper.

## 0.0.2 - 2026-10-06

- Add signed APT packages for Ubuntu and Debian on amd64 and arm64.
- Publish `grpcurl` in the same feed for a complete package installation.

## 0.0.1 - 2026-10-06

- Add the `starlink` command with table and JSON output.
- Support hostname or IP sorting and configurable router endpoints.
- Add Homebrew installation with Bash and Zsh completions.
