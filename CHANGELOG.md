# Changelog

All notable changes to vrf-ping are documented here. Releases before this
file was added are described on the GitHub Releases page.

## 3.3.19 - 2026-12-17

- Release builds now pin the amd64 baseline (GOAMD64=v1) explicitly, so
  binaries keep running on old KVM CPU models. No behaviour change.

## 3.3.18 - 2026-12-16

- All code comments are now in English, with an English-only guard
  test and pull request template keeping them that way. No behaviour
  change.

## 3.3.17 - 2026-12-14

- The web server now bounds slow connections with header and idle
  timeouts.
