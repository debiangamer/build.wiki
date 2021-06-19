**Building**

Use the config/kernel/linux-amlogic-s912-next.config file to configure the kernel. Build with:

./compile.sh  BOARD=sunvellt95zplus BRANCH=edge RELEASE=sid BUILD_MINIMAL=no BUILD_DESKTOP=yes KERNEL_ONLY=no KERNEL_CONFIGURE=no DESKTOP_ENVIRONMENT=xfce DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base DESKTOP_APPGROUPS_SELECTED="browsers editors email multimedia" COMPRESS_OUTPUTIMAGE=sha,gpg,img BUILD_KSRC=no WIREGUARD=no USE_CCACHE=yes EXPERT="yes"

**Updating the kernel**

Copy the kernel package from the output/debs folder to the S912 device. Install it with the sudo dpkg -i package_file command. Move the SD card to the PC and copy uImage and uInitrd... files from ROOTFS/boot to BOOT. Rename the uInitrd... file to uInitrd in the BOOT folder.