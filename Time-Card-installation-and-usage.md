## System setup
To use the time card, you'll a system with a PCIe slot

I typically use Centos for my setup, so my instructions will be for Centos.

## Kernel installation
In order to build the latest ocp_tap driver and use all the features on the Time Card, I typically build the kernel from scratch.
1. Copy latest github
```
cd ~
git clone https://github.com/opencomputeproject/Time-Appliance-Project
```

2. Install the latest kernel keys and reboot
```
sudo dnf -y install https://www.elrepo.org/elrepo-release-8.el8.elrepo.noarch.rpm
sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
dnf --enablerepo=elrepo-kernel install kernel-ml
reboot
```
3. Install prereqs
```
yum install -y ncurses-devel make gcc bc bison flex elfutils-libelf-devel openssl-devel grub2 i2c-tools git
```
4. Get full kernel source from online. 
```
cd /usr/src/kernels
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.16.tar.xz
tar -xvf linux-5.16.tar.xz
rm linux-5.16.tar.xz
mv linux-5.16/ 5.16.0/
cd 5.16.0/
```
5. Copy existing kernel config to kernel source, edit the /boot/ file to whatever is the latest
```
cp -v /boot/config-5.16.0-1.el8.elrepo.x86_64 .config
vim .config
```
6. Change these kernel build parameters in .config 
```
CONFIG_I2C_XILINX=m
CONFIG_MTD=m
CONFIG_MTD_SPI_NOR=m
CONFIG_SPI=y
CONFIG_SPI_ALTERA=m
CONFIG_SPI_BITBANG=m
CONFIG_SPI_MASTER=y
CONFIG_SPI_MEM=y
CONFIG_SPI_XILINX=m
CONFIG_I2C=y
CONFIG_I2C_OCORES=m
```
6a. Temporary debug step as of 3-17-2022, patch the kernel with these two patches to fix issues with FPGA SPI Flash update
```
patch -p1 < 0001-spi-xilinx-Inhibit-transmitter-while-filling-TX-FIFO.patch
patch -p1 < 0001-spi-nor-Send-soft-reset-before-probing-flash.patch
```
7. Build and install this kernel
```
make bzImage -j4; make modules -j4; make -j4;  make INSTALL_MOD_STRIP=1 modules_install; make install;
```
8. Reboot
```
reboot
```
9. Now kernel is up to date. Copy latest github for most up to date driver and build and install it
```
cd ~/Time-Appliance-Project/Time-Card/DRV/
./remake
modprobe ptp_ocp
```
## Time Card Usage
Time Card is interfaced with via the sysfs.
```
cd /sys/class/timecard/ocp0/
```
