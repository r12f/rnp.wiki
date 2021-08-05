# How to install Rnp

We currently support multiple ways for installing Rnp.

## 1. Download the binary package from Github releases

The latest release of Rnp can be found here: <https://github.com/r12f/rnp/releases>.

Rnp has almost no external dll/lib dependencies other than C runtime, so we can simply download the binary package and unpack it to use.

## 2. Install via package managements

If you prefer to install via package managements, we current support the following package managements:

### 2.1. Via chocolatey on windows

```cmd
choco install rnp-cli
```

### 2.2. Via winget on windows

```cmd
winget install rnp
```

### 2.3. Via apt on linux

Before using apt to install Rnp, we need to add our deb source list first.

```bash
echo "deb [trusted=yes] https://repo.r12f.com/apt/ /" > ~/r12f.list
sudo mv ~/r12f.list /etc/apt/sources.list.d/r12f.list
```

Then we can start update the apt package cache and install the latest version:

```bash
sudo apt update
sudo apt install rnp
```

If you prefer apt-get, it also works:

```bash
sudo apt-get update
sudo apt-get install rnp
```

## 3. Install via crate.io

If you have rust installed on your machine, you can also install directly by getting the crate and compile by yourself.

```bash
cargo install rnp
```
