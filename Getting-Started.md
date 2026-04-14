## Getting started

This page provides installation and setup instructions for the dependencies required to run SpaceZilla. The steps below describe how to install MBEDTLS, ION‑DTN, pyion, and PySide6 on Ubuntu. These instructions are based on the project’s Quick Start Guide and have been adapted for clarity and consistency.

---

## Contents
* [Prerequisites](#prerequisites)
  * [If you are not using Ubuntu](#if-you-are-not-using-ubuntu)
* [Installing MBEDTLS](#installing-mbedtls)
* [Building MBEDTLS](#building-mbedtls)
* [Installing ION](#installing-ion)
* [Building ION](#building-ion)
* [Installing pyion](#installing-pyion)
* [Building pyion](#building-pyion)
* [Installing PySide6](#installing-pyside6)
* [Running the application](#running-the-application)
* [General notes](#general-notes)

---

## Prerequisites
<!-- Python version, OS requirements, dependencies -->

### If you are not using Ubuntu

SpaceZilla and its dependencies (ION‑DTN, pyion, MBEDTLS) are developed and tested on **Ubuntu Linux**.  
Users who are not running Ubuntu natively have two fully supported options:

#### Windows users (recommended: WSL2)
Windows users should install **Ubuntu through WSL2 (Windows Subsystem for Linux)**.  
WSL2 provides a full Linux environment with near‑native performance and supports all required build tools.

Recommended setup:
1. Enable WSL2 in Windows.
2. Install Ubuntu from the Microsoft Store.
3. Open the Ubuntu terminal and follow this guide exactly as written.

This is the method used by several members of the SpaceZilla team and is fully compatible with ION, pyion, and PySide6.

#### macOS or unsupported Linux users (recommended: VirtualBox)
macOS and non‑Ubuntu Linux users should install Ubuntu inside a **virtual machine**.

Recommended setup:
1. Install Oracle VirtualBox.
2. Download the official Ubuntu `.iso` file.
3. Create a new VM and install Ubuntu.
4. Follow this guide inside the VM.

This method has also been used successfully by the SpaceZilla team and behaves similarly to a native Ubuntu installation.

#### Notes on native macOS or other Linux distributions
* Native macOS builds of ION and pyion are not supported for this project.
* Other Linux distributions may require different package names or build tools.
* Only Ubuntu has been validated for SpaceZilla development.

If you are not using Ubuntu, the recommended approach is:
1. **WSL2 (Windows)**  
2. **VirtualBox VM (macOS or unsupported Linux)**  
3. **Dedicated Ubuntu machine** if available

---

The following packages should be installed before building any components.  
Enter the commands below in a terminal.

To install essential build tools and dependencies:

sudo apt-get update && sudo apt-get install automake autoconf libtool m4 gcc make git

To install a text editor such as Neovim:

sudo apt install neovim

## Installing MBEDTLS

MBEDTLS version 2.28.8 is required for ION’s cryptographic features.

Download the release archive from the official repository:

https://github.com/Mbed-TLS/mbedtls/releases/tag/v2.28.8

Extract the tarball and open a terminal inside the extracted directory.

---

## Building MBEDTLS

The following steps describe how to modify and build MBEDTLS. These instructions include detailed tips for users who may be unfamiliar with terminal editors such as Neovim.

### MODIFY AND BUILD – MBEDTLS

**3a. ENTER THE FOLLOWING:**

nvim include/mbedtls/config.h

We want to uncomment `#define MBEDTLS_NIST_KW_C` in this config file. To do so:

**3b. NAVIGATE to the line with `#define MBEDTLS_NIST_KW_C`**  
***tip*** HIT `/` then TYPE:

NIST_KW_C and HIT `enter`. This should get you close.

**3c. HIT `i`** to enter insert mode, DELETE the `//`’s to uncomment, then HIT `esc`  
to get back to normal mode.

**3d. HIT `:` then TYPE:**

wq and HIT `enter` to write to file and quit nvim.

---

Now back at the top of the MBEDTLS directory:

**4. ENTER THE FOLLOWING:**

make SHARED=1

Once it finishes:

**5. ENTER:** 

make check

This tests the libraries.

Finally:

**6. ENTER:**

sudo make install

*Take note where the libraries and header files get installed.*  
It is recommended to:

ls /usr/local/lib

ls /usr/local/include

Look for files that clearly belong to MBEDTLS.  
If they are present, the installation succeeded.  
If not, locate them manually and keep the directory paths in mind.

## Installing ION
<!-- Steps or references for installing ION -->

Return to the parent directory, then clone the ION‑DTN repository:

git clone https://github.com/nasa-jpl/ION-DTN.git

Enter the repository directory after cloning.

---

## Building ION

To prepare the build system:

autoreconf -fi

To configure ION with MBEDTLS support:

./configure --enable-crypto-mbedtls --enable-bpsec-debugging

The debugging option is optional.

To build ION:

make

To install ION:

sudo make install

To run the test suite:

make test

To update the system’s shared library cache:

sudo ldconfig


### Note on experimental ION builds

Some experimental ION distributions include additional directories such as `custom_files`.  
When using these versions, the configuration step may require additional flags, for example:

./configure --enable-crypto-mbedtls --enable-bpsec-debugging --enable-ewchar CFLAGS="-DGDSLOGGER -DGDSWATCHER -I/path/to/custom_files/"

All other build steps remain the same.

---

## Installing pyion
<!-- Installation instructions -->

## Installing SpaceZilla
<!-- How to clone and run the project -->

## Running the Application
<!-- Commands or steps to launch the GUI -->
