On Ubuntu 20.04, run the following to download realtek driver and build it:

    sudo apt-get update
    sudo apt-get install build-essential dkms git
    git clone https://github.com/cilynx/rtl88x2bu
    cd rtl88x2bu
    VER=$(sed -n 's/\PACKAGE_VERSION="\(.*\)"/\1/p' dkms.conf)
    sudo rsync -rvhP ./ /usr/src/rtl88x2bu-${VER}
    sudo dkms add -m rtl88x2bu -v ${VER}
    sudo dkms build -m rtl88x2bu -v ${VER}
    sudo dkms install -m rtl88x2bu -v ${VER}
    sudo modprobe 88x2bu

Courtesy of [this link](https://waynekhan.github.io/2020/05/30/asus-usb-ac53-nano-ubuntu.html).
