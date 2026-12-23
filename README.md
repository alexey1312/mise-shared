# mise-shared

Shared [mise](https://mise.jdx.dev) tool lists for my repositories.

| File | Tools |
| --- | --- |
| `base.toml` | hk, pkl, dprint, arbitre |
| `swift.toml` | SwiftFormat, SwiftLint, xcsift |

## Use the lists

Add this to `mise.toml`. Replace `<commit>` with the full commit SHA of a tag. A tag can move, a commit cannot.

```toml
min_version = "2026.12.15"
include = [
  "git::https://github.com/alexey1312/mise-shared.git//base.toml?ref=<commit>",  # v1.0.0
  "git::https://github.com/alexey1312/mise-shared.git//swift.toml?ref=<commit>", # v1.0.0
]

[settings]
lockfile = true
```

This command prints the commit of a tag:

```sh
git ls-remote https://github.com/alexey1312/mise-shared refs/tags/v1.0.0
```

- `min_version` is necessary. An old mise ignores `include` and does not install the shared tools.
- An entry in the `[tools]` section of the repository replaces the shared entry.
- `disable_tools = ["dprint"]` in `[settings]` turns off a shared tool.

## Move a repository to the lists

1. Remove the shared tools from `[tools]`.
2. Set the same hk version in `hk.pkl` and in `mise.lock`. mise does not change `hk.pkl`.
3. Run `mise plugins ls`. Uninstall old plugins of the shared tools, for example `swiftformat`.
   If a plugin is installed, `mise.lock` records it, and the install fails on other machines.
4. Delete `mise.lock` and run `mise lock --bump`. Without `--bump`, mise takes the versions that are already installed on your machine.
5. Commit `mise.lock`. If the repository has npm or PyPI tools, also commit `.mise/locks`.
   Do not let a formatter change the files in that folder.

## GitHub Actions

- The lists are public, so CI does not need a token.
- `jdx/mise-action` installs with `--locked` if the repository has a `mise.lock`.
- On a self-hosted runner, set `MISE_OVERRIDE_TOOL_VERSIONS_FILENAMES: none`.
  Otherwise the install fails on the tools in `~/.tool-versions` of the runner.
- Do not set `MISE_GITHUB_GITHUB_ATTESTATIONS: false`. `mise.lock` can require this check.

## Update

- New tool versions in a repository: run `mise lock --bump` and commit `mise.lock`.
- New ranges or tools: change the lists here and add a new tag. Then change the commit in each repository.
