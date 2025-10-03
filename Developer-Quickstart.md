# Using RobinHood4

If you want to use RobinHood4, the basic installation process is described in the [[Installation]] section.

# Compiling RobinHood4

## Dependencies

For a basic usage with POSIX and MongoDB, here are the dependencies needed:
 - `meson`
 - `gcc`
 - `g++`
 - `libyaml`
 - `libyaml-devel`
 - `check`
 - `check-devel`
 - `mongo-c-driver`
 - `mongo-c-driver-devel`
 - `mongo-c-driver-libs`
 - `which`
 - `mongodb-org`
 - `bc`
 - `sudo`

### MiniYAML

MiniYAML is a required dependency required, but unavailable in the standard repositories like AlmaLinux or EPEL repos.
To install it, either download it from the [Ocean repository](https://ocean.eupex.eu/download/) or compile the [library](https://github.com/robinhood-suite/miniyaml) and install it.

## Compilation

```
meson setup --prefix="/usr" builddir
meson -C builddir compile
```

Additional options can be given to the `setup` command to enable or disable certain plugins with a starting `-D`:
```
meson setup -Dlustre=enabled -Ds3=enabled --prefix="/usr" builddir
```

# Testing

## Database setup

No particular setup is required for the database, beyond starting the MongoDB daemon.
```
systemctl start mongod
```

## Running the tests

```
meson test
```
Will launch all tests in the suite, depending on the plugins/extensions enabled/disabled.

Specific tool suite can be run by using the `--suite` parameter, like so:
```
meson test --suite=rbh-find
```

# Installing the suite via the repo

You can install the suite after compiling the main repository by running:
```
meson -C builddir install
```

# Packaging and generating RPMs

We have added a default specfile for packaging and generating RPMs.
It currently packages with Lustre by default, and MFU/Hestia can be added.

You can generate the RPMs with the following command:
```
meson -C builddir compile rpm
```

To enable/disable certain options, you have to specify during the `meson setup` the corresponding option.
For instance, to build a RPM with MFU enabled, do the following:
```
meson setup -Dmfu=enabled --prefix="/usr" builddir-for-mfu-rpm
meson -C builddir-for-mfu-rpm compile rpm
```