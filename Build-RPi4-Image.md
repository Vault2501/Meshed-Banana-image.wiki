## Build a Modified Raspberry Pi 4 Image with it
Although designed for creating Meshed Banana images, the Armbian Build system can also be used to create images for a lot of other SBCs with reticulum pre installed.
Simply change the `BOARD` environment variable to a different value, and the image will created for this board.

Please note that this has not been tested yet, and you will get the default reticulum configuration file installed, which might require additional configuration step, depending on how you plan to use reticulum

The following guide is an example on how to create images for the Raspberry Pi 4. Be awaere that for Raspberry Pi 4 Armbian, only Ubuntu Releases are currently supported.
A pre built Image using this guide can be downloaded here: [Armbian Ubuntu Jammy minimal RPi4b](https://drive.google.com/file/d/14n4VMyycw8HHTZvUlZXubh2ZRYtxkRc_/view?usp=sharing)

### Install the Armbian Build Bystem
Based on the instructions on [how to build Armbian images](https://docs.armbian.com/Developer-Guide_Build-Preparation/):

- Download a [Ubuntu Jammy image](https://cloud-images.ubuntu.com/releases/22.04/release/) for the hypervisor of your choice (in my case kvm)

  ```bash
  wget https://cloud-images.ubuntu.com/releases/22.04/release/ubuntu-22.04-server-cloudimg-amd64-disk-kvm.img
  ```

- See [Armbian Build System Tipps](Armbian_Build_Tipps) for info on e.g. resizing the image and enabling network

- Boot the image in your hypervisor
  Minimum system requirements:
  - Disk size: 60GB
  - Ram: 8GB 

- Login to the booted system and install the [Armbian build system](https://github.com/armbian/build)

  ```bash
  cd ~
  apt-get -y install git
  git clone https://github.com/armbian/build
  cd build
  ```

- Run a test build without any modifications to make sure all works and to get the `userpatches` directory created

  ```bash
  ./compile.sh  \
      BOARD=rpi4b \
      BRANCH=current \
      RELEASE=jammy \
      BUILD_MINIMAL=yes \
      BUILD_DESKTOP=no \
      KERNEL_ONLY=no \
      KERNEL_CONFIGURE=no \
      COMPRESS_OUTPUTIMAGE=sha,gpg,img
  ```

### Add the Meshed Banana Customisation

- Install the overlay files from this repo inside the `build` directory

  ```bash
  cd ~
  git clone https://github.com/Vault2501/Meshed-Banana-image.git
  cp -r Meshed-Banana-image/userpatches build
  cd build
  ```

- Add `run_scripts.sh` to `userpatches/customize-image.sh`

  You need to add it to the section of the selected RELEASE you want to build. Please see `userpatches/customize-image.sh_example` on how to add it e.g. to buster and bullseye builds

- Build again with the overlay added.

  Notes: 
  - you can change `BUILD_MINIMAL`, `BUILD_DESKTOP` to get e.g. a UI installed.
  - for the Raspberry Pi 4 only Ubuntu releases are supported atm
  - if you change `RELEASE`, make sure you have `run_scripts.sh` added accordingly
  - changing `BRANCH` might make reticuum not work due to different device names

  ```bash
  ./compile.sh  \
      BOARD=rpi4b \
      BRANCH=current \
      RELEASE=jammy \
      BUILD_MINIMAL=yes \
      BUILD_DESKTOP=no \
      KERNEL_ONLY=no \
      KERNEL_CONFIGURE=no \
      COMPRESS_OUTPUTIMAGE=sha,gpg,img
  ```

### First Image Boot
The image will be available at `build/output/images`. Copy it to a micro SD card using dd or any other imager tool and boot it in the Meshed Banana.
Upon first boot, Armbian provides a setup process for configuring the root password, as well creating a user and connecting to wifi. After this setup is finished, logout and login as the newly created user. At this first login, the reticulum files are copied into the users home. After that, please logout and login again, to have the reticulum binaries in your `PATH`.

Here an example of the Armbian first boot

![](https://raw.githubusercontent.com/wiki/Vault2501/Meshed-Banana-image/images/bpi_zero_bootup_new.GIF)


### Creating new Users
If you create a new user that should be setup to use reticulum, you need to use the `adduser` command and **NOT** `useradd`, as the latter won't add the user to required groups. So in order to create new users with everything prepared run this command:
```
adduser USERNAME
```
