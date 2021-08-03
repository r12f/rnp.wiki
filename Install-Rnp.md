# Install by downloading the binary package from Github releases
The latest release of Rnp can be found here: https://github.com/r12f/rnp/releases.

Rnp has almost no external dll/lib dependencies other than C runtime, so we can simply download the binary package and unpack it to use.

# Install via package managements

If you prefer to install via package managements, we current support 3 different ways:

## Install on windows via chocolatey

```
choco install rnp-cli
```

## Install on ubuntu via apt

Before using apt to install Rnp, we need to add the deb source list first.

```bash
echo "deb [trusted=yes] https://repo.r12f.com/apt/ /" > ~/r12f.list
sudo mv ~/r12f.list /etc/apt/sources.list.d
sudo apt update
```

Once it is done, we can use apt to get Rnp installed.
```
sudo apt install rnp
```

## Install via crate.io

```bash
cargo install rnp
```