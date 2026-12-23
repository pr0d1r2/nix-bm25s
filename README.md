# nix-bm25s

<!-- hallucinogen:autonomy-disclaimer start -->
> Read [LLM-DISCLAIMER](docs/LLM-DISCLAIMER.md) first. This repository is
> tended by an autonomous loop, and that file says what the loop may do here,
> what it may not, and what to check before trusting anything in this tree.
<!-- hallucinogen:autonomy-disclaimer end -->

[![CI](https://github.com/pr0d1r2/nix-bm25s/actions/workflows/ci.yml/badge.svg)](https://github.com/pr0d1r2/nix-bm25s/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/pr0d1r2/nix-bm25s)](LICENSE) [![NixOS 26.05](https://img.shields.io/badge/NixOS-26.05-blue.svg?logo=nixos)](https://nixos.org)

Nix package for [bm25s](https://github.com/xhluca/bm25s) — fast BM25 implementation using sparse matrices. Pre-built binaries served via [cachix](https://pr0d1r2.cachix.org).

## Architecture

```mermaid
flowchart LR
    nixpkgs["nixpkgs"] --> flake["nix-bm25s flake"]
    source["bm25s source"] --> flake
    flake --> package["bm25s package"]
    package --> cache["Cachix binary cache"]
```

The flake combines pinned nixpkgs with the bm25s source to produce the package
for each supported system. Successful builds can be served from Cachix.

## Development architecture

```mermaid
flowchart TD
    flake["nix-bm25s flake"] --> shell["development shell"]
    lefthook["nix-lefthook"] --> shell
    package["bm25s package"] --> shell
    shell --> checks["quality checks"]
    shell --> build["local build and development"]
```

The development shell provides the package together with the generated
lefthook checks used to validate changes.

## Usage

### As a flake input

```nix
{
  inputs.nix-bm25s = {
    url = "github:pr0d1r2/nix-bm25s";
    inputs.nixpkgs.follows = "nixpkgs";
  };

  # In devShell packages:
  nix-bm25s.packages.${system}.default
}
```

## Binary cache

bm25s is cached via [cachix](https://pr0d1r2.cachix.org). The flake includes `nixConfig` with the substituter, so `nix build` pulls pre-built binaries instead of compiling.

To accept the cache without prompts, add to `~/.config/nix/nix.conf`:

```ini
trusted-substituters = https://pr0d1r2.cachix.org
trusted-public-keys = pr0d1r2.cachix.org-1:NfWjbhgAj41byXhCKiaE+av3Vnphm1fTezHXEGsiQIM=
```

## License

MIT
