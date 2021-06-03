**Building**

Use the config/kernel/linux-amlogic-s912-next.config.old file to configure the kernel. Build with:

./compile.sh  BOARD=kvim2 BRANCH=edge RELEASE=sid BUILD_MINIMAL=no BUILD_DESKTOP=yes KERNEL_ONLY=no KERNEL_CONFIGURE=yes DESKTOP_ENVIRONMENT=xfce DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base DESKTOP_APPGROUPS_SELECTED="browsers editors email multimedia" COMPRESS_OUTPUTIMAGE=sha,gpg,img EXPERT="yes"