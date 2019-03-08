Manual is here:
https://nixos.org/nixos/manual/index.html

## [Ad-Hoc Package Management](https://nixos.org/nixos/manual/index.html#sec-ad-hoc-packages)
#### Install by the attribute name, e.g.: `nixos.thunderbird`
```sh
$ nix-env -Ai nixos.thunderbird
```
#### Upgrade a package, e.g.: `nixos.thunderbird`
```sh
$ nix-channel --update nixos  # First update the channel.
$ nix-env -Ai nixos.thunderbird  # Update just this package.
```
#### Upgrade all packages for which there is a newer version:
```sh
$ nix-env -u '*'
```
#### Uninstall a package:
```sh
$ nix-env -e thunderbird
```
#### Rollback an undesirable *nix-env* action:
```sh
$ nix-env --rollback
```
