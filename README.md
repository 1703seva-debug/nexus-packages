# Nexus Packages

Official community package index for Nexus OS / NEX.

## Add this repository in Nexus

Replace `YOUR_GITHUB_USERNAME` with the GitHub account that owns this repository:

```text
nex setup
nex repo add nexus https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/nexus-packages/main/index.nexrepo
nex update
nex search nexfetch
nex install nexfetch
nexfetch
```

## Package format

`index.nexrepo` has one package per line:

```text
name|version|description|direct-raw-file-url
```

Each package URL must serve a plain `.nxs` script directly. Use versioned folders and never replace an old version's content; publish a new directory and update the index entry instead.

## Current packages

- `nexfetch` — displays Nexus OS, Cosmos Gen3, mounted storage devices, and detected network adapter count.
- `hello` — minimal example application.

## Important

NEX currently installs restricted `.nxs` scripts interpreted by Nexus. It does not run Windows `.exe`, Linux ELF, DLL, or arbitrary native binaries. Keep package scripts within the supported NXS command set. Only add packages from repositories you trust.
