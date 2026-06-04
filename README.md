# PYNQ Image Build for Xilinx ZCU106

This repository documents the process used to build a bootable PYNQ Linux image for the Xilinx ZCU106 development board.

Repository: <https://github.com/DUT-Thacnee/PYNQ-Image-Build-for-Xilinx-ZCU106.git>

## Overview

The goal of this project is to generate a custom SD card image that boots on the ZCU106 and provides a PYNQ-based Linux environment with support for:

- Jupyter
- Python-based FPGA interaction
- Ethernet networking
- FPGA Manager
- XRT/Zocl components
- ZCU106-specific boot files generated from the official AMD/Xilinx BSP

The final generated image is:

```text
ZCU106-3.1.2.img
```

This image contains:

- A FAT boot partition with ZCU106 boot files
- A Linux root filesystem partition based on PynqLinux / Ubuntu 22.04
- PYNQ runtime files
- Ethernet configuration
- ZCU106-specific boot components generated from the official AMD/Xilinx BSP

## Hardware Requirements

The following hardware was used or is required:

- Xilinx ZCU106 development board
- SD card, recommended 16 GB or larger
- Host PC or laptop
- VMware virtual machine environment
- USB-UART cable or onboard USB-UART connection
- JTAG/UART USB cable, if using the onboard debug interface
- ZCU106 power supply
- Ethernet cable, optional but recommended
- SD card reader/writer

Recommended host system resources:

| Resource | Recommendation |
| --- | --- |
| CPU | 8 cores or more |
| RAM | 16 GB or more |
| Disk space | 300 GB or more |

## Software Requirements

Host operating system:

```text
Ubuntu 22.04.3 LTS running inside VMware
```

Main tools used:

| Tool | Version |
| --- | --- |
| Vivado | 2024.1 |
| Vitis | 2024.1 |
| Vitis HLS | 2024.1 |
| PetaLinux | 2024.1 |
| Docker | Required |
| PYNQ | 3.1.2 |
| ZCU106 BSP | 2024.1 |

Important downloaded files:

```text
jammy.aarch64.3.1.0.tar.gz
pynq-3.1.2.tar.gz
xilinx-zcu106-v2024.1-05230256.bsp
```

The final build used a Docker-based PYNQ build environment with AMD/Xilinx tools mounted from the host system.

## Build Process

### 1. Directory Layout

The project used the following main directories:

```text
/PYNQ
/tools
```

- `/PYNQ` contains the PYNQ source tree and ZCU106 board files.
- `/tools` contains AMD/Xilinx tools and installers.

Example layout:

```text
/
|-- PYNQ
|   |-- boards
|   |   `-- ZCU106
|   |       |-- xilinx-zcu106-v2024.1-05230256.bsp
|   |       `-- ZCU106.spec
|   `-- sdbuild
|       |-- prebuilt
|       |   |-- pynq_rootfs.aarch64.tar.gz
|       |   `-- pynq_sdist.tar.gz
|       `-- output
|           `-- ZCU106-3.1.2.img
|
`-- tools
    |-- Xilinx
    |   |-- Vivado
    |   |   `-- 2024.1
    |   |-- Vitis
    |   |   `-- 2024.1
    |   `-- Vitis_HLS
    |       `-- 2024.1
    |-- installers
    |   `-- default
    |       `-- settings.sh
    `-- petalinux
        `-- 2024.1
```

In this setup, PetaLinux was installed under:

```text
/tools/installers/default
```

and mounted into Docker as:

```text
/tools/petalinux/2024.1
```

### 2. Clone PYNQ

```bash
sudo rm -rf /PYNQ

sudo mkdir -p /PYNQ
sudo chown -R $(id -u):$(id -g) /PYNQ

git clone --recursive https://github.com/Xilinx/PYNQ.git /PYNQ
```

Check that the repository is valid:

```bash
test -f /PYNQ/sdbuild/Makefile && echo "OK: /PYNQ repo is valid"
```

### 3. Prepare Prebuilt Files

Create required directories:

```bash
mkdir -p /PYNQ/sdbuild/prebuilt
mkdir -p /PYNQ/boards/ZCU106
```

Copy the PYNQ rootfs:

```bash
cp ~/Downloads/jammy.aarch64.3.1.0.tar.gz \
   /PYNQ/sdbuild/prebuilt/pynq_rootfs.aarch64.tar.gz
```

Copy the PYNQ source distribution:

```bash
cp ~/Downloads/pynq-3.1.2.tar.gz \
   /PYNQ/sdbuild/prebuilt/pynq_sdist.tar.gz
```

Copy the ZCU106 BSP:

```bash
cp ~/Downloads/xilinx-zcu106-v2024.1-05230256.bsp \
   /PYNQ/boards/ZCU106/
```

Do not extract the `.tar.gz` files. They should remain compressed.

### 4. Create ZCU106 Board Spec

Create this file:

```text
/PYNQ/boards/ZCU106/ZCU106.spec
```

Content:

```makefile
ARCH_ZCU106 := aarch64
BSP_ZCU106 := xilinx-zcu106-v2024.1-05230256.bsp
FPGA_MANAGER_ZCU106 := 1
STAGE4_PACKAGES_ZCU106 := xrt pynq ethernet
```

This board spec defines:

- `aarch64` architecture for Zynq UltraScale+ MPSoC
- ZCU106 BSP as the hardware platform source
- FPGA Manager support
- PYNQ, Ethernet, and XRT/Zocl-related packages

### 5. Build the PYNQ Docker Image

From the PYNQ SD build directory:

```bash
cd /PYNQ/sdbuild

docker build \
  --build-arg USERNAME=$(whoami) \
  --build-arg USER_UID=$(id -u) \
  --build-arg USER_GID=$(id -g) \
  -t pynqdock:latest .
```

### 6. Run Docker Build Environment

```bash
cd /PYNQ/sdbuild

docker run \
  --init \
  --rm \
  -it \
  -v /tools/Xilinx:/tools/Xilinx:ro \
  -v /tools/installers/default:/tools/petalinux/2024.1:ro \
  -v /PYNQ:/workspace \
  --name pynq-sdbuild-env \
  --privileged \
  pynqdock:latest \
  /bin/bash
```

Inside Docker, source the tool environments:

```bash
sudo ln -sf /bin/bash /bin/sh

source /tools/Xilinx/Vivado/2024.1/settings64.sh
source /tools/Xilinx/Vitis/2024.1/settings64.sh
source /tools/petalinux/2024.1/settings.sh
```

Verify tools:

```bash
vivado -version
which bootgen
which xsct
which petalinux-build
```

### 7. Build Fixes Applied During Development

Several build-environment fixes were required inside the Docker container.

Install missing packages:

```bash
sudo apt update
sudo apt install -y \
  gcc-arm-linux-gnueabihf \
  gcc-multilib \
  diffstat \
  python3-yaml \
  lz4 \
  zstd \
  libncurses5 \
  libncursesw5 \
  libncurses-dev \
  qemu-user-static \
  binfmt-support \
  ca-certificates \
  openssl \
  git \
  curl
```

Register QEMU/binfmt support for AArch64 chroot execution:

```bash
sudo mount -t binfmt_misc binfmt_misc /proc/sys/fs/binfmt_misc 2>/dev/null || true
sudo update-binfmts --enable qemu-aarch64
```

Verify AArch64 chroot support:

```bash
sudo chroot /workspace/sdbuild/build/jammy.ZCU106 /bin/bash -c "uname -m"
```

Expected output:

```text
aarch64
```

Fix GitHub SSL certificate issue:

```bash
sudo update-ca-certificates

unset SSL_CERT_FILE
unset GIT_SSL_CAINFO
unset REQUESTS_CA_BUNDLE
unset CURL_CA_BUNDLE

git config --global --unset-all http.sslCAInfo 2>/dev/null || true
git config --global http.sslCAInfo /etc/ssl/certs/ca-certificates.crt
```

Test GitHub access:

```bash
git ls-remote https://github.com/Xilinx/embeddedsw.git HEAD
```

### 8. Makefile Patches Applied

The PYNQ `sdbuild/Makefile` expected the following command to work:

```bash
vitis -version
```

However, in this environment Vitis 2024.1 uses:

```bash
vitis -v
```

The Makefile check was patched to bypass the broken Vitis version check.

Example patch:

```bash
cd /workspace/sdbuild

cp Makefile Makefile.bak_skip_vitis_check

sed -i '/vitis -v | fgrep/ c\   @echo "Skipping Vitis version check because Vitis 2024.1 CLI does not print version correctly here"; true' Makefile
```

The Makefile also checked for:

```bash
arm-linux-gnueabihf-gcc
```

For this ZCU106 AArch64 build, this check was bypassed:

```bash
cd /workspace/sdbuild

cp Makefile Makefile.bak_skip_arm_gnueabihf

sed -i '/which arm-linux-gnueabihf-gcc/c\   @echo "Skipping arm-linux-gnueabihf-gcc check for ZCU106 aarch64 build"; true' Makefile
```

TODO:

- Convert these manual patches into a tracked patch file under `patches/`.

### 9. Run the Build

Inside Docker:

```bash
sudo ln -sf /bin/bash /bin/sh

source /tools/Xilinx/Vivado/2024.1/settings64.sh
source /tools/Xilinx/Vitis/2024.1/settings64.sh
source /tools/petalinux/2024.1/settings.sh

cd /workspace/sdbuild

make BOARDS=ZCU106 2>&1 | tee /workspace/sdbuild/zcu106_build.log
```

The build created:

```text
/workspace/sdbuild/output/ZCU106-3.1.2.img
```

On the host machine, this maps to:

```text
/PYNQ/sdbuild/output/ZCU106-3.1.2.img
```

## Output Files

The final output image:

```text
/PYNQ/sdbuild/output/ZCU106-3.1.2.img
```

Verified file type:

```text
DOS/MBR boot sector
Partition 1: FAT boot partition
Partition 2: Linux root filesystem
```

Image size:

```text
9.0 GB apparent size
6.4 GB disk usage
```

Important files inside the boot partition:

```text
BOOT.BIN
boot.py
boot.scr
image.ub
REVISION
```

### File Descriptions

| File | Purpose |
| --- | --- |
| `BOOT.BIN` | Boot image containing FSBL, PMU firmware, bitstream if included, and U-Boot components |
| `image.ub` | Linux kernel, device tree, and initramfs image bundle |
| `boot.scr` | U-Boot boot script |
| `boot.py` | PYNQ boot-time Python script |
| `REVISION` | Build and board revision metadata |
| `ZCU106-3.1.2.img` | Complete SD card image containing boot and rootfs partitions |

Verified `REVISION` content:

```text
Release 3.1.2 (Carlisle) 2026_06_03 3c77124
Board 2026_06_03 3c77124 https://github.com/Xilinx/PYNQ.git
```

Root filesystem information:

```text
NAME="PynqLinux"
VERSION="3.0 (Carlisle)"
ID=pynqlinux
ID_LIKE=ubuntu
PRETTY_NAME="PynqLinux, based on Ubuntu 22.04"
VERSION_ID="3.0"
UBUNTU_CODENAME=jammy
```

PYNQ-related files found:

```text
/usr/local/share/pynq-venv
/usr/local/bin/pynq_hostname.sh
/etc/profile.d/pynq_venv.sh
/home/xilinx/pynq
/home/xilinx/Welcome to Pynq.html
/home/xilinx/jupyter_notebooks/Welcome to Pynq.ipynb
```

Ethernet configuration:

```text
auto eth0
iface eth0 inet dhcp

auto eth0:1
iface eth0:1 inet static
address xxx.xxx.x.xx
```

## SD Card Preparation

The generated `.img` file already contains both required SD card partitions:

- Partition 1: FAT boot partition
- Partition 2: Linux root filesystem

No manual partitioning is required if flashing the full image.

### Recommended Method

Use a graphical tool such as balenaEtcher.

Select:

```text
ZCU106-3.1.2.img
```

and flash it directly to the SD card.

### Command-Line Method

Identify the SD card device:

```bash
lsblk
```

Flash the image:

```bash
sudo dd if=/PYNQ/sdbuild/output/ZCU106-3.1.2.img of=/dev/sdX bs=4M status=progress conv=fsync
```

Replace `/dev/sdX` with the actual SD card device.

Warning: selecting the wrong device may overwrite the host system disk.

After flashing:

```bash
sync
```

Safely eject the SD card.

## Known Issues

- ZCU106 is not an official prebuilt PYNQ image target in this workflow.
- The image was built using a custom board definition based on the ZCU106 BSP.
- The build required manual dependency fixes inside Docker.
- The PYNQ Makefile Vitis version check did not work with this Vitis 2024.1 CLI behavior.
- The Makefile checked for `arm-linux-gnueabihf-gcc`, which was not required for the ZCU106 AArch64 target and was bypassed.
- PetaLinux emitted this warning:

```text
[WARNING] This is not a supported OS
```

This occurred inside the Docker build environment and did not stop the image generation.

- PetaLinux also emitted:

```text
[INFO] Failed to copy built images to tftp dir: /tftpboot
```

This is not expected to affect SD card boot.

- The image has been structurally verified by mounting it, but full hardware boot verification on the ZCU106 still needs to be completed.

TODO:

- Add UART boot log after testing on hardware.
- Confirm Jupyter service and browser access.
- Confirm overlay loading through PYNQ on ZCU106.

## Build Status

| Item | Status |
| --- | --- |
| Image build | Completed |
| Image file | `/PYNQ/sdbuild/output/ZCU106-3.1.2.img` |
| Boot partition verified | Yes |
| Root filesystem verified | Yes |
| PYNQ files present | Yes |
| Ethernet config present | Yes |
| Hardware boot test | Pending |

