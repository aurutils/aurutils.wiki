AURUTILS
7
2016-12-25
AURUTILS
aurutils
helper tools for the arch user repository
PROGRAMS
========

The below gives a short overview; see the respective documentation for details.

aurbuild(1)

    Build packages to a local repository

aurchain(1)

    Solve and order dependencies using the AUR RPC

aurcheck(1)

    Check packages in a given repository for AUR updates

aurfetch(1)

    Download objects from an AUR repository

aurgrep(1)

    Print lines matching a pattern in the AUR package list

aurqueue(1)

    Order dependencies using .SRCINFO files

aursearch(1)

    Search for AUR packages

aursift(1)

    Filter packages in the Arch Linux repositories

aursync(1)

    Download and build AUR packages automatically

officer(1)

    Run pacman only considering the official repositories

EXIT STATUS
===========

Programs follow a subset of errno(3), or preserve command status where applicable.

See also EXIT STATUS in curl(1), aria2c(1).

CREATING A LOCAL REPOSITORY
===========================

Configure the local repository in a separate pacman configuration, for example in `/etc/pacman.d/custom`:

      [options]
      CacheDir = /var/cache/pacman/pkg
      CacheDir = /var/cache/pacman/custom
      CleanMethod = KeepCurrent

      [custom]
      SigLevel = Optional TrustAll
      Server = file:///var/cache/pacman/custom

Avoid naming the repository *local*, as this name is reserved by pacman.

Include the configuration in `/etc/pacman.conf`:

      # An example of a custom package repository.  See the pacman manpage for
      # tips on creating your own repositories.
      Include = /etc/pacman.d/custom

Add *Include* to the *end* of pacman.conf, where possible.

Create the repository root and database:

      $ sudo install -d /var/cache/pacman/custom -o $USER
      $ repo-add /var/cache/pacman/custom/custom.db.tar

If packages are already available, use repose instead of repo-add:

      $ cd /var/cache/pacman/custom
      $ repose -vf custom.db

Synchronize pacman:

      $ sudo pacman -Syu

Note: It is recommended to use a pacman cache directory (*CacheDir*) as the package pool. This avoids checksum mismatches between built packages and any cached versions.

Tip: Consider separate repositories for different purposes, such as version control packages.

MIGRATING FOREIGN PACKAGES
==========================

If built packages are available, follow the instructions in *Creating a local repository* and move the packages to the new location.

Missing packages may be recreated from system files. Before doing so, it is recommended to check for mismatches between the pacman database and the local filesystem:

      $ pacman -Qqm | paccheck --md5sum --quiet

If mismatches occur, consider rebuilding the respective packages. Otherwise, recreate the packages with *bacman*:

      $ pacman -Qqm | while read -r b; do bacman "$b"; done

Results will be saved to *PKGDEST*, or to the current directory if this variable is not set.

To keep the repository updated when building with *makepkg*, set *PKGDEST*to the cache and create a repose alias:

      $ sudoedit /etc/makepkg.conf
      $ alias custom='repose -vf custom -r /var/cache/pacman/custom'

EXAMPLES
========

Examples below assume that *bash* is used as the interactive shell.

Run actions on the dependency tree of an AUR package:

      $ aurchain foobar | while read -r pkg _; do ... done

Build all packages in the *pkgbuilds* github repository:

      $ git clone https://www.github.com/Earnestly/pkgbuilds
      $ cd pkgbuilds
      $ find -maxdepth 2 -name PKGBUILD -execdir mksrcinfo BSOL;
      $ aurqueue ./* > queue # Remove unwanted targets
      $ aurbuild -d custom -a queue

Print packages from the *custom* repository that are not available in the AUR:

      $ grep -Fxvf <(aurgrep .+) <(pacman -Slq custom)

As above, but for orphaned packages:

      $ pacman -Slq custom | xargs -r aursearch -Fr | BSOL
           jq -r '.[].results[] | select(.Maintainer == null)'

Print Perl modules that are both in the AUR and official repositories:

      $ aurgrep '^perl-.+' > perl.txt
      $ grep -Fxvf <(aursift < perl.txt) perl.txt

Search for packages with both 'wm' and 'git' in the name:

      $ aursearch -P '(?.*=wm)(?.*=git)'

Build *plasma-desktop-git* and its dependencies in an nspawn container:

      $ aursync -c plasma-desktop-git

Build and update all AUR packages in a selected local repository:

      $ aursync -u

As above, but respect packages specified in pacman's IgnorePkg directive:

      $ aursync -u --ignore <(pacconf IgnorePkg | glob2regex.sh)

Update packages from the *custom* repository that are installed on the host:

      $ aursync --repo=custom $(grep -Fxf <(pacman -Qq) <(pacman -Slq custom))

Build a package for a different architecture, here i686:

      $ setarch i686 aursync -c --repo=custom_i686 tclkit

Select a package matching *pony* and build the result:

      $ select a in $(aurgrep pony); do aursync "$a"; break; done

Print packages both in AUR and \[community\] and compare their versions:

      $ aurcheck -d community -a

Check foreign packages for AUR updates:

      $ pacman -Qm | aurcheck

Use helpers wich honor the *PACMAN* variable or cower with a repository:

     $ PACMAN=officer pkgbuilder -Syu
     $ cower --ignorerepo=custom

Note: Unlike *aurcheck*, these only check updates for installed packages.

AUTHORS
=======

[Alad Wenter](mailto:https://github.com/AladW)
