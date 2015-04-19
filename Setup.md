**Environment**: *VirtualBox guest (32-bit) running Ubuntu 14.10 Desktop*

We'll be putting all the sdr-related things in a `~/sdr` directory.

- create `sdr` directory
    ```
    mkdir ~/sdr
    cd ~/sdr
    ```

## RTL-SDR Setup

> Reference: [rtl-sdr](http://sdr.osmocom.org/trac/wiki/rtl-sdr)

- install [libusb-1.0](http://www.libusb.org/wiki/libusb-1.0)
    ```
    sudo apt-get install libusb-1.0
    ```

- install [git](http://git-scm.com/)
    ```
    sudo apt-get install git
    ```

- download, build, and install [rtl-sdr](http://git.osmocom.org/rtl-sdr/)
    ```
    # clone git repository
    git clone git://git.osmocom.org/rtl-sdr.git
    
    # build
    cd rtl-sdr
    mkdir build
    cd build
    cmake ../ -DINSTALL_UDEV_RULES=ON
    make

    # install
    sudo make install
    sudo ldconfig
    ```

## GNU Radio Setup

> Reference: [GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR)

```
cd ~/sdr
```

- install GNU Radio

    > this takes a long time!

    ```
    sudo apt-get install gnuradio
    ```

## ADS-B

- download and install [dump1090](https://github.com/antirez/dump1090)
    ```
    cd ~/sdr
    
    # clone git repository
    git clone https://github.com/antirez/dump1090

    # install
    cd dump1090
    make
    ```

- run `dump1090`
    ```
    # normal mode
    ./dump1090

    # raw mode
    ./dump1090 --raw

    # interactive mode
    ./dump1090 --interactive
    ```


## Scanners

### `gr-scan` GNU Radio Signal Scanner

> Reference: [gr-scan](http://www.techmeology.co.uk/gr-scan/)

Dependencies:
- gnuradio
- osmosdr
- gnuradio-core
- gnuradio-osmosdr
- boost_system

#

```
cd ~/sdr
```

- download the [`gr-scan` source archive](http://www.techmeology.co.uk/gr-scan/gr-scan-2012082301.tar.gz)
    ```
    wget http://www.techmeology.co.uk/gr-scan/gr-scan-2012082301.tar.gz
    ```

- extract the archive
    ```
    tar -xzf gr-scan-2012082301.tar.gz
    ```

- install `gr-scan`
    ```
    cd gr-scan-2012082301
    make
    ```

----------

- mount VM shared drive
    ```
    sudo mount -t vboxsf SHARE_NAME ~/MOUNT_DIR
    ```
