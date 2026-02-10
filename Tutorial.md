# Comprehensive Linux Kernel Build Tutorial for Beginners

This tutorial will guide you through the process of building a Generic Kernel Image (GKI) with KernelSU and SUSFS support, mirroring the automated workflow used in this repository.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Workspace Setup](#workspace-setup)
3. [Source Code Management](#source-code-management)
4. [Applying Patches (KernelSU & SUSFS)](#applying-patches-kernelsu--susfs)
5. [Kernel Configuration](#kernel-configuration)
6. [Building the Kernel](#building-the-kernel)
7. [Packaging](#packaging)
8. [Troubleshooting](#troubleshooting)

---

## 1. Prerequisites

Before starting, ensure you are running a Linux environment.

### Install System Dependencies
Dependencies can vary significantly depending on your Linux distribution or build environment. You may already have everything you need installed!

As you proceed through this tutorial, if you encounter any "command not found" errors, simply use your system's package manager to install the missing tool. Common tools you might need include `git`, `curl`, `python3`, `zip`, and `unzip`.

### Install the `repo` Tool
Android kernel sources are managed by Google's `repo` tool.

```bash
# Create a bin directory for user scripts
mkdir -p ~/bin

# Download repo
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo

# Make it executable
chmod a+x ~/bin/repo

# Add to your PATH
export PATH=~/bin:$PATH
```
*Tip: Add `export PATH=~/bin:$PATH` to your `~/.bashrc` to make it permanent.*

---

## 2. Workspace Setup

Create a dedicated directory for your kernel build. This keeps your system organized.

```bash
mkdir -p ~/android-kernel
cd ~/android-kernel
```

### Kernel version vs Android version
> **Please note: Kernel version and Android version aren't necessarily the same!**
>
> If you find that your kernel version is android12-5.10.101, but your Android system version is Android 13 or other, don't be surprised, because the version number of the Android system isn't necessarily the same as the version number of the Linux kernel. The version number of the Linux kernel is generally correspondent to the version of the Android system that comes with the device when it is shipped. If the Android system is upgraded later, the kernel version will generally not change. So, before flashing anything, always refer to the kernel version!

Define some environment variables to make commands easier to copy-paste. Adjust these versions based on your target device (e.g., Android 14, Kernel 6.1).

```bash
# Choose your kernel from the chart below.

# Example for Android 14, Kernel 6.1
export ANDROID_VERSION="android14"
export KERNEL_VERSION="6.1"
export RELEASE_DATE="2024-09" 

### Kernel Configuration Charts
Refer to the individual charts below to select the exact `ANDROID_VERSION`, `KERNEL_VERSION`, `SUB_LEVEL`, and `RELEASE_DATE` for your specific device.

*   **Android 12**
    *   [Kernel 5.10 Configs](Android12_Kernel5.10)

*   **Android 13**
    *   [Kernel 5.10 Configs](Android13_Kernel5.10)
    *   [Kernel 5.15 Configs](Android13_Kernel5.15)

*   **Android 14**
    *   [Kernel 5.15 Configs](Android14_Kernel5.15)
    *   [Kernel 6.1 Configs](Android14_Kernel6.1)

*   **Android 15**
    *   [Kernel 6.6 Configs](Android15_Kernel6.6)

*   **Android 16**
    *   [Kernel 6.12 Configs](Android16_Kernel6.12)
```

---

## 3. Source Code Management

We will now download the Android kernel source code.

### Initialize the Repository
This command tells `repo` which manifest to use. We use the "common" kernel manifest.

```bash
# Format the branch name
export REPO_BRANCH="common-${ANDROID_VERSION}-${KERNEL_VERSION}-${RELEASE_DATE}"

# Initialize repo
repo init -u https://android.googlesource.com/kernel/manifest -b "${REPO_BRANCH}" --depth=1
```

### Sync the Source
This downloads the actual code. It may take a while depending on your internet speed.

```bash
repo sync -c -j$(nproc --all) --fail-fast --no-tags --no-clone-bundle
```
* `j$(nproc --all)`: Uses all available CPU cores for faster download.

---

## 4. Applying Patches (KernelSU & SUSFS)

Now we will modify the standard kernel to add features like KernelSU (root access) and SUSFS (hiding root).

### Clone Helper Repositories
We need some external scripts and patches.

```bash
# Clone AnyKernel3 (for flashing)
git clone https://github.com/WildKernels/AnyKernel3.git -b gki-2.0

# Clone Kernel Patches
git clone https://github.com/WildKernels/kernel_patches.git
```

### 4.1 Install Wild KernelSU (WKSU)
This script sets up KernelSU in the kernel source tree.

```bash
# Download and run the setup script
# Replace 'canary' with a specific commit hash if needed
curl -LSs "https://raw.githubusercontent.com/WildKernels/Wild_KSU/wild/kernel/setup.sh" | bash -s canary
```

### 4.2 Install SUSFS (Simple Untrusted Storage Filesystem)
SUSFS helps hide root modification traces.

```bash
# Clone SUSFS source
git clone https://gitlab.com/simonpunk/susfs4ksu.git -b "gki-${ANDROID_VERSION}-${KERNEL_VERSION}"

# Copy patches to the common kernel directory
cp susfs4ksu/kernel_patches/fs/* common/fs/
cp susfs4ksu/kernel_patches/include/linux/* common/include/linux/

# Apply the main SUSFS patch
cd common
# Find the correct patch version. The name format might vary slightly.
# Example: 50_add_susfs_in_gki-android14-6.1.patch
patch -p1 < "../susfs4ksu/kernel_patches/50_add_susfs_in_gki-${ANDROID_VERSION}-${KERNEL_VERSION}.patch"
```

### 4.3 Apply Fixes (Important!)
Depending on your specific kernel sub-version, you may need extra patches.
For example, if you are on Android 14 Kernel 6.1:

```bash
# Example fix for specific sub-versions (check build.yml logic for details)
# cp ../kernel_patches/wild/susfs_fix_patches/v2.0.0/a14-6.1/base.c.patch ./
# patch -p1 < base.c.patch
```

### 4.4 Module Check Bypass (Optional but Recommended)
Some devices refuse to load modules if the version string doesn't match perfectly. This "bypass" forces the kernel to load them anyway.

**For Kernel 6.1+:**
Edit `kernel/module/version.c`:
```c
// Search for "bad_version" label
// Change "return 0;" to "return 1;" 
```
*Automation:*
```bash
sed -i '/bad_version:/{:a;n;/return 0;/{s/return 0;/return 1;/;b};ba}' kernel/module/version.c
```

---

## 5. Kernel Configuration

We need to tell the build system to enable our new features.

### Create a Config Fragment
Instead of editing the huge default config, we append a "fragment".

```bash
cat <<EOF > arch/arm64/configs/wild_gki.fragment
# KernelSU Configuration
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y

# KPatch Support
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y

# Filesystem Support
CONFIG_TMPFS_XATTR=y
CONFIG_TMPFS_POSIX_ACL=y
EOF
```

### Set Local Version
To identify your kernel, add a custom suffix.

```bash
# In common/scripts/setlocalversion
# Locate the line echoing the version and append your string
# Or use this command:
sed -i 's/-dirty//' scripts/setlocalversion # Remove "dirty" tag
```

---

## 6. Building the Kernel

Modern Android kernels use **Bazel** for building.

```bash
# Go back to the root of your workspace (parent of common/)
cd ..

# Run the build
# --config=fast: Speeds up build
# --lto=thin: Link Time Optimization (faster build than full LTO)
tools/bazel build --config=fast --lto=thin --defconfig_fragment=//common:arch/arm64/configs/wild_gki.fragment //common:kernel_aarch64_dist
```

*Note: The first build will take a long time (20-60 minutes) as it downloads toolchains and compiles everything. Subsequent builds will be much faster.*

---

## 7. Packaging

Once built, you need to package the kernel into a zip file that can be flashed (e.g., via TWRP or Kernel Flasher).

### Locate the Image
The built kernel image is usually located at:
`bazel-bin/common/kernel_aarch64/Image`

### Create AnyKernel3 Zip
```bash
# Copy the Image to AnyKernel3 folder
cp bazel-bin/common/kernel_aarch64/Image AnyKernel3/Image

# Enter directory
cd AnyKernel3

# Zip it up
zip -r9 ../My-Custom-Kernel.zip *
```

**Congratulations!** You now have a `My-Custom-Kernel.zip` ready to flash.

---

## 8. Troubleshooting

### Common Errors

1.  **"repo: command not found"**
    *   **Fix**: Ensure `~/bin` is in your PATH. Run `export PATH=~/bin:$PATH`.

2.  **"fatal: not a git repository"**
    *   **Fix**: Make sure you run commands inside the correct directory (usually `common/` for git operations, root for `repo sync`).

3.  **Build fails with "glibc" errors**
    *   **Fix**: Your host system's glibc might be too old or too new. The repository includes fixes in `build.yml` (e.g., patching `resolve_btfids`).
    *   *Workaround*: Use Ubuntu 22.04 or a Docker container.

4.  **"Permission denied"**
    *   **Fix**: Check if execution permissions are set (`chmod +x script.sh`).

5.  **Patches fail to apply**
    *   **Fix**: The source code might have changed. Open the `.patch` file and the target file, and manually apply the changes using a text editor.

### Verification
To verify your build was successful:
1.  Check that `My-Custom-Kernel.zip` is roughly 10-30MB.
2.  Unzip it and ensure it contains an `Image` file.
