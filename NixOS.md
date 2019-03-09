Manual is here:
https://nixos.org/nixos/manual/index.html

# [Package Management](https://nixos.org/nixos/manual/index.html#sec-package-management)
* *Declarative*:`nixos-rebuild` will ensure that you get a consistent set of binaries corresponding to `configuration.nix`. Must be a root user to change.
* *Ad hoc* goes through `nix-env` command, allows mixing packages from different Nixpkgs versions. This is the only way non-root users can add packages.

## [Declarative Package Management](https://nixos.org/nixos/manual/index.html#sec-declarative-package-mgmt)
#### Search for an application containing the name "thunderbird".
```sh
$ nix-env -qaP 'thunderbird' --description
nixos.thunderbird  thunderbird-60.5.1  A full-featured e-mail client
```

#### Enable an application in `configuration.nix`
```
environment.systemPackages = [ pkgs.thunderbird ];
```

#### Rebuild
```sh
$ nixos-rebuild switch
```

### [Adding a custom package](https://nixos.org/nixos/manual/index.html#sec-custom-packages)

If you have a`*.nix` file, you can do this:
#### Add a `*.nix` file to configuration.nix
```
environment.systemPackages = [ (import ./my-hello.nix) ];
```
#### Test it:
```sh
$ nix-build my-hello.nix
$ ./result/bin/hello
Hello, world!
```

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

### [Nvidia](https://nixos.org/nixos/manual/index.html#sec-x11-graphics-cards-nvidia)
The driver is under an "unfree" license, so you have to add the following to `configuration.nix` to allow it:
```
  { nixpkgs.config.allowUnfree = true; }
```
#### Enable like so and then reboot:
```
services.xserver.videoDrivers = [ "nvidia" ];
hardware.opengl.driSupport32Bit = true;   # Enables support for 32-bit programs such as Wine.
```

## [Cleaning the Nix Store](https://nixos.org/nixos/manual/index.html#sec-nix-gc)
#### Periodically, you need to run the _garbage collector_ to remove old packages:
```sh
$ nix-collect-garbage
```
#### Occasionally, you wan to t remove old system configurations (you lose the ability to roll back):
```sh
$ nix-collect-garbage -d
```

