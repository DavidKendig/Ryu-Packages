# The Ryū package repository (`ryu/`)

This folder builds the **Ryū package repository**: software that Ryū OS offers on top of Void Linux. It holds the 19 [Craft Apps](https://github.com/storytold) and [Verso](https://github.com/DavidKendig/Verso), the editor.

It lives in **Ryu-Packages**, Ryū OS's fork of [void-packages](https://github.com/void-linux/void-packages). Everything outside `ryu/` is void-packages, kept in step with Void through GitHub's **Sync fork**. Upstream never touches `ryu/`, so syncing doesn't conflict with it. The only other change is one line in the top-level `.gitignore` that lets `ryu/` in. The fork's `srcpkgs/` is the place for xbps-src templates of software built from source.

Ryū OS is built on Void Linux and keeps Void's package manager, **xbps**. The Ryū repository is a second xbps repository next to Void's. On Ryū OS you install from both with one command:

```sh
ryu install photocraft     # not in Void, so it comes from the Ryū repository
ryu install gimp           # Void has it, so it comes from Void
```

## How it fits together

| Part | What it is | Where |
|---|---|---|
| **Void Linux's repository** | About 15,000 packages, used exactly as Void publishes them. | `repo-default.voidlinux.org` |
| **The Ryū repository** | Packages for software Void doesn't have. Each is built from a recipe in this folder by `ryu-repo`, and the repository is signed. | `ryu/packages/`, built into `ryu/out/repo` |
| **`ryu`** | Ryū OS's package command, a front end to xbps. | Ryū OS, `package-manager/rootfs/usr/bin/ryu` |

On Ryū OS, `/usr/share/xbps.d/20-repository-ryu.conf` lists the Ryū repository. xbps reads that folder after `/etc/xbps.d` and in name order, so the Ryū repository always comes after Void's, even if you change Void's mirror. xbps installs a package from the first repository that has it. So:
* **A package Void has always comes from Void.** The Ryū repository can't take it over, and `ryu-repo` refuses a recipe with a name Void already uses.
* **A package Void doesn't have comes from the Ryū repository.** Its dependencies still come from Void.
* **Everything else just works.** Plain `xbps-install`, Ryū Software's **Get** button and `ryu update` all see both repositories, so Ryū packages update the same way Void's do.

## The `ryu` command

| Command | What it does | Underneath |
|---|---|---|
| `ryu install PKG...` | Says where each package comes from (Void Linux or Ryū), then installs. | `xbps-install` |
| `ryu remove PKG...` | Removes packages and the dependencies nothing else needs. It refuses to remove the packages Ryū OS is built from. | `xbps-remove -R` |
| `ryu update [PKG...]` | Updates xbps itself first, then everything from both repositories, or only the packages named. | `xbps-install -Su` |
| `ryu search TEXT` | Searches both repositories, listing Void's matches and Ryū's separately. | `xbps-query -Rs` |
| `ryu info PKG` | Describes a package, says which repository it comes from, and says whether it's installed. | `xbps-query -R` |
| `ryu list [--manual \| --ryu]` | Lists installed packages: all of them, only the ones you chose, or only Ryū's. | `xbps-query -l / -m` |
| `ryu files PKG`, `ryu owner FILE` | Lists a package's files, or finds the package a file belongs to. | `xbps-query -f / -o` |
| `ryu reinstall`, `autoremove`, `clean`, `hold`, `unhold`, `reconfigure`, `refresh`, `repos` | The rest of the everyday xbps tasks. | `xbps-*` |

* `-y` answers yes to every question, and `-n` shows what would happen without doing it.
* Commands that change the system run themselves again through `sudo`, so they ask for your password.
* The `xbps-*` tools keep working underneath.

## Layout

```
ryu-repo                 the builder (build, index, list, keygen, publish)
ryu-repo.conf            settings: output folder, Void repository, signing key, where to publish
packages/<name>/recipe   one recipe per package
packages/<name>/files/   extra files a package needs (installed in /usr/share/licenses/<name>/)
keys/                    the repository's public key, as xbps stores it (made by ryu-repo keygen)
```

## Recipes

A recipe is a short shell file:

```sh
# PhotoCraft, one of the Craft Apps (github.com/storytold).
pkgname=photocraft
short_desc="PhotoCraft: Edit photos and layered PSD documents"
homepage=https://github.com/storytold/photocraft
license="MIT OR Apache-2.0"
github=storytold/photocraft
style=craft
```

| Field | Meaning |
|---|---|
| `pkgname` | The package name. It must match the folder name and must not be a name Void uses. |
| `short_desc` | One line, 80 characters at most. `ryu search` shows it. |
| `homepage`, `license` | As in Void's packages. The license is an SPDX expression. |
| `github` | `OWNER/REPO`. The package follows that repository's **latest release**. The version comes from the release tag: `v0.22.0` becomes 0.22.0. |
| `asset` | A regular expression picking the release file. The `craft` style defaults it to the `-linux-x86_64.tar.gz` file, skipping `-cli-` and `-server-` builds. |
| `style` | How the release is laid out on the system (see below). Alternatively, write a `do_install` function that fills `$DESTDIR` from the download at `$SRCFILE`. |
| `depends` | Extra Void packages to depend on. You rarely need it, because the libraries the programs load are found automatically (see below). |
| `ignore_libs` | Libraries to leave out of that check, for example ones a program only loads when they're present. |
| `revision` | Starts at 1. Raise it to rebuild the same upstream version after changing the recipe. |
| `url`, `version` | Pin one file and version instead of following the latest release. |
| `branch` | For a project without releases: build that branch's newest commit. The version is the project's own, read from `version_file` with the sed expression `version_sed`, plus the commit time (YYYYMMDDHHMM). Every new commit is then an update. |
| `makedepends`, `configure_args`, `make_targets` | For the `cmake` style: the Void packages the build needs (installed on the build host when missing), extra `cmake` arguments, and the Ninja targets to build. |

**Dependencies are worked out from the programs.** `ryu-repo` reads which shared libraries the package's programs need and leaves out the ones the package ships itself. It then looks each library up in Void's package index, which records the libraries each package provides. For example, `libgtk-3.so.0` maps to `gtk+3` and `libasound.so.2` to `alsa-lib`. A library that no Void package provides stops the build with a message, rather than producing a package that won't start.

**The `craft` style** handles a Craft App release tarball:
* The app goes to `/opt/craft/<name>`, as in the Ryū OS image.
* Its programs are linked into `/usr/bin`.
* Its desktop file, icons, AppStream metadata and MIME types are copied into `/usr/share`.
* Its license texts and notices go to `/usr/share/licenses/<name>`.
* The package registers the app's file types when it is installed.

**The `cmake` style** builds a source tarball on the build host and installs it with `cmake --install`, like Verso's recipe:
* It installs missing build dependencies (`makedepends`).
* It configures a Release build for `/usr`, builds `make_targets` with Ninja, and installs into the package.
* Runtime programs the software runs but doesn't link, such as Verso's `git` and `pdftoppm`, go in `depends`.

### Adding a package
1. Create `packages/<name>/recipe`. Copy one of the Craft App recipes or Verso's, or write a `do_install` for another kind of release.
2. Run `ryu-repo build <name>` and fix anything it reports.
3. Run `ryu-repo publish`.

## Building

`ryu-repo` runs as root on Void Linux. In the Ryū OS build distro (WSL), run these from this `ryu/` folder:

```sh
export RYU_OUT=/work/ryu-packages            # build on the distro's own disk, not /mnt/c
./ryu-repo build                              # every recipe; or: ./ryu-repo build photocraft
./ryu-repo list                               # what the repository holds
```

**Checking out on Windows.** void-packages has file names with `:` in them (`common/repo-keys/*.plist`), which Windows can't store. A full checkout therefore fails there, but working on `ryu/` doesn't need one. A sparse checkout of just `ryu/` and the top-level files works, and it downloads only what it shows:

```sh
git clone --filter=blob:none --sparse https://github.com/DavidKendig/Ryu-Packages.git
cd Ryu-Packages
git sparse-checkout set --cone --sparse-index ryu
```

On Linux, a normal clone works. You need one there anyway to build source templates from `srcpkgs/` with `./xbps-src`.

* **What a build does:** it checks each recipe's latest release and builds only what changed. `-f` rebuilds anyway.
* **Indexing:** after building, it indexes the repository, deletes replaced versions and signs everything.
* **Requirements:** it needs xbps, curl, jq, python3, openssl and binutils (`readelf`). The build distro has all of them.

## Signing and publishing

xbps only accepts a remote repository that is signed, so make the signing key once:

```sh
./ryu-repo keygen
```

* **The private key** goes to `~/.config/ryu-packages/signing-key.pem` (`RYU_SIGNING_KEY` to change it). Back it up and never commit it: `.gitignore` excludes `*.pem`.
* **The public key** goes to `keys/` in the form xbps stores trusted keys. Commit that file. Ryū OS installs it into `/var/db/xbps/keys`, so systems trust the repository without asking.
* **The key's file name:** xbps names the file after the key's fingerprint (`aa:bb:….plist`). `keys/` writes it with `-` in place of `:`, which Windows can store, and Ryū OS's build turns the `-` back into `:`.

`./ryu-repo publish` uploads the repository to this project's GitHub release `current`. xbps then reads it from:

```
https://github.com/DavidKendig/Ryu-Packages/releases/download/current
```

To turn it on in Ryū OS, set `RYU_REPO` to that address in Ryū OS's `core/config/build.conf` and rebuild the image. The image then gets `/usr/share/xbps.d/20-repository-ryu.conf` and the public key. While `RYU_REPO` is empty, `ryu` works with Void's repository alone.

Hosting:
* **Public access:** xbps downloads anonymously, so the GitHub repository must stay public for its releases to work as the package source.
* **Size:** each release file can be up to 2 GB, and there is no total limit. The 19 Craft Apps come to roughly 1.5 to 2 GB. GitHub Pages would not fit, because it has a 1 GB site limit.
* **Other hosts:** any static web host works. The repository is just `x86_64-repodata` plus the `.xbps` and `.sig2` files.

### Changing the key
You only need a new key if the old one is lost or someone else got hold of it.

1. Move the old key file away. `keygen` never replaces an existing key.
2. Run `./ryu-repo keygen`, and back up the new key.
3. Run `./ryu-repo index` to sign every package again, then `./ryu-repo publish`. In a new build area, run `./ryu-repo build` instead of `index`.
4. Commit the new file in `keys/` and rebuild the Ryū OS image, so new installs trust the new key.

Systems that are already installed trust the old key. Until they accept the new one, their package lists stop refreshing, for Void's packages too. On each of them, run this once and answer `Y` after checking the fingerprint:

```sh
sudo xbps-install -S
```

## License

The contents of `ryu/` (the recipes, `ryu-repo` and this documentation) are © 2026 David Kendig, under the [MIT License](LICENSE). The rest of the repository is void-packages, under its own license ([COPYING](../COPYING)). Each package keeps its software's own license. The Craft Apps are MIT OR Apache-2.0, © the ArtCraft Team and contributors, and their license texts are installed with each package.
