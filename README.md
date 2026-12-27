# AUR packages

The source of [every package](https://aur.archlinux.org/packages?SeB=m&K=Notes) Notes keeps up to date on the
[Arch User Repository](https://aur.archlinux.org).

## Add a package

Put a recipe in `packages/NAME/PKGBUILD` and push it to `main`. That is all: it is on the AUR about a minute later, and follows
every new GitHub release from then on.

```sh
pkgname=example-bin
pkgdesc='What it does, in one line'
arch=('x86_64')
url='https://github.com/OneNoted/example'
license=('MIT')
depends=('glibc')
provides=('example')
conflicts=('example')
options=('!debug')
source=("$url/releases/download/v$pkgver/example-$pkgver-linux-x86_64.tar.gz")

package() {
  install -Dm755 example "$pkgdir/usr/bin/example"
  install -Dm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
```

Leave out `pkgver`, `pkgrel` and the checksums. They are filled in from the newest release of the repository in `url`.

In `depends`, list the programs it starts, such as `curl`, and the libraries it only loads while running, such as
`vulkan-icd-loader`. If a library it links to is missing, the build stops and names it.

Before anything is published, it is built and installed in a clean Arch system, where `example --version` has to print the new
version. If the program can't do that, or you want to check more, put the commands in `packages/NAME/test`. They get the version
as `$1`. Any other file in the folder is published with the recipe.

To try it first:

```sh
podman run --rm -v "$PWD:/aur:ro" archlinux:base-devel /aur/scripts/build NAME
```

## Change or remove one

Push a change and it is published with a higher `pkgrel`. Remove the folder and the package stays on the AUR as it is.

New releases are picked up every hour. `gh workflow run packages.yml -R OneNoted/aur` looks right away.

## License

[0BSD](LICENSE), like the AUR asks for. Patches keep the license of the project they change.
