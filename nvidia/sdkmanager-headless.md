# Jetson Orin with JetPack 7.2.1 cli

## Download

You can download and install NVIDIA SDK Manager on a headless Ubuntu PC without a graphical desktop.

SDK Manager supports a command-line interface (CLI), so you can use it entirely over SSH. This is particularly useful for installing JetPack on Jetson devices.

For an Ubuntu 22.04 x86_64 host, the general procedure is:

1. Download the SDK Manager `.deb` package.
2. Install it using `apt`.
3. Run SDK Manager in CLI mode.
4. Download the required JetPack components or flash a connected Jetson device.

## Recommended: Install directly from NVIDIA's repository

For Ubuntu 22.04 x86_64, run these commands over SSH:

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb

sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install sdkmanager
```

* Verify installation:

```bash
sdkmanager --ver
```

* Start the headless interface:

```bash
sdkmanager --cli
```

## Recommended commands

After installing SDK Manager as described above, run:

```
sdkmanager --query interactive
```

## 1. Verify the target identifier

Run over SSH:

```bash
sdkmanager --query non-interactive \
  --login-type devzone \
  --product Jetson \
  --show-all-versions
```

Find the JetPack 7.2.1 entry and its Orin NX target identifier.

## 2. Download JetPack 7.2.1

Assuming the target identifier is `JETSON_ORIN_NX_TARGETS`, use:

```bash
mkdir -p ~/nvidia/sdkm_downloads

sdkmanager --cli \
  --action downloadonly \
  --login-type devzone \
  --product Jetson \
  --version 7.2.1 \
  --target-os Linux \
  --target JETSON_ORIN_NX_TARGETS \
  --download-folder "$HOME/nvidia/sdkm_downloads" \
  --licenses accept \
  --exit-on-finish
```

Important: `JETSON_ORIN_NX_TARGETS` is a proposed identifier, not one I could verify from NVIDIA's documentation. Confirm it using step 1 before running the command.

The command downloads the selected packages without flashing the Jetson or installing target software.

## 3. Verify the downloaded files

```
du -sh ~/nvidia/sdkm_downloads
ls -lh ~/nvidia/sdkm_downloads
```
