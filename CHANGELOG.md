# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- **The API docs move to docs.langweave.com**, on Cloudflare Workers
  instead of GitHub Pages, through the shared `docs.yml` with `host:
  cloudflare`. `/` and `/langweave` answer with a 301 to
  `/langweave/index.html`, every page gets security headers, a missing
  page gets a 404 status, and doc.langweave.com answers with a 301 to
  the same path on docs.langweave.com.

## [0.0.4] - 2026-11-01

### Changed

- **The MSRV is now Rust 1.89.0** (was 1.87.0), the floor shared by the
  maintainer's Rust crates. `rust-version`, the `build.rs` check (which
  said 1.56 and named the wrong crate), the MSRV CI and nightly jobs,
  the README and the API reference move together.
