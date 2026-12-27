# AUR packages

The source of every package OneNoted publishes to the
[Arch User Repository](https://aur.archlinux.org).

| Package | What it installs |
| --- | --- |
| [ghf-bin](https://aur.archlinux.org/packages/ghf-bin) | [ghf](https://github.com/OneNoted/ghf), which counts a repository's code and finds its useless tests |
| [blud-bin](https://aur.archlinux.org/packages/blud-bin) | [blud](https://github.com/OneNoted/blud), an unofficial native app for T3 Code |
| [grayscale-bin](https://aur.archlinux.org/packages/grayscale-bin) | [Grayscale](https://github.com/OneNoted/grayscale), a native Tailscale app |
| [openai-codex-reasoning](https://aur.archlinux.org/packages/openai-codex-reasoning) | [Codex CLI](https://github.com/openai/codex) with raw reasoning traces turned on |
| [wayland-use](https://aur.archlinux.org/packages/wayland-use) | [Wayland Use](https://github.com/OneNoted/wayland-use), which lets AI agents use windows on your Hyprland desktop while you work in others |

Wayland Use builds its experimental plugin against the installed Hyprland
headers. Rebuild `wayland-use` after updating Hyprland. To load the plugin
for a session, run `hyprctl plugin load /usr/lib/wayland-use/wayland-use-hyprland.so`.

## How a package gets published

Every four hours, and on every push to `main`, one workflow looks at all packages. For each one it:

1. runs its `update`, which looks for a new upstream release;
2. compares the result with what the AUR has, and stops there if nothing differs;
3. builds it in a clean Arch container, installs it, runs its `test` and removes it;
4. pushes it to the AUR if it passed, and commits the new version here.

Every package is built and published on its own, so a slow or failing one doesn't hold up the others. The builds never see the AUR
key, and what gets published is set aside before any upstream code runs.

Pull requests go through the same build without publishing. To rebuild a
package that hasn't changed, run the workflow by hand and name it.

## Adding a package

Make a folder in `packages/` with the AUR package's name:

| File | What it's for |
| --- | --- |
| `PKGBUILD` | The package. `.SRCINFO` is made for you |
| `update` | Edits `PKGBUILD` when upstream has a new release, and otherwise does nothing |
| `test` | Runs with the package installed, and gets the version as its argument |
| `with` | Optional. Extra packages the test needs, one per line |
| `env` | Optional. Environment for the test build only, such as less optimisation for a big package. People who install it get the full build |
| `hold` | Optional. Builds the package but doesn't publish it. Holds the reason |

Anything else in the folder, such as a patch, is published next to the `PKGBUILD`.

Try it before you push:

```sh
podman run --rm -v "$PWD:/aur:ro" -v /tmp/ready:/ready archlinux:base-devel /aur/scripts/build NAME /ready
```

## License

[0BSD](LICENSE), like the AUR asks for. Patches keep the license of the project they change.
