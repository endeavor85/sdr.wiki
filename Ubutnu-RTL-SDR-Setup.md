**Environment**: *VirtualBox guest (62-bit) running Ubuntu 16.04 Desktop*

> An alternative method:
>
> ```sh
> $ source <(curl http://www.sbrac.org/files/build-gnuradio)
> ```
>

We'll be putting all the sdr-related things in a `~/sdr` directory.

- create `sdr` directory

    ```sh
    $ mkdir ~/sdr
    $ cd ~/sdr
    ```

## RTL-SDR Setup

> Reference: [rtl-sdr](http://sdr.osmocom.org/trac/wiki/rtl-sdr)

- install [libusb-1.0](http://www.libusb.org/wiki/libusb-1.0)

    ```sh
    $ sudo apt install libusb-1.0
    ```

- install [git](http://git-scm.com/)

    ```sh
    $ sudo apt install git
    ```

- download, build, and install [rtl-sdr](http://git.osmocom.org/rtl-sdr/)
  - clone git repository

    ```sh
    $ git clone git://git.osmocom.org/rtl-sdr.git
    ```
  - build

        ```sh
        $ cd rtl-sdr
        $ mkdir build
        $ cd build
        $ cmake ../ -DINSTALL_UDEV_RULES=ON
        $ make
        ```
  - install

        ```sh
        $ sudo make install
        $ sudo ldconfig
        ```

## GNU Radio Setup

> Reference: [GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR)

```sh
$ cd ~/sdr
```

- install GNU Radio

    > this takes a long time!

    ```sh
    $ sudo apt install gnuradio
    ```

- download, build, and install [gr-osmosdr](http://sdr.osmocom.org/trac/wiki/GrOsmoSDR) (GNU Radio blocks for RTL-SDR)

    ```sh
    $ git clone git://git.osmocom.org/gr-osmosdr
    $ cd gr-osmosdr
    $ mkdir build
    $ cd build/
    $ cmake ../
    ```

    - you should see `Osmocom RTLSDR` listed under `gr-osmosdr enabled components`.  If not, make sure [rtl-sdr](http://git.osmocom.org/rtl-sdr/) is installed correctly.

    ```sh
    $ make
    $ sudo make install
    $ sudo ldconfig
    ```

## ADS-B

- download and install [dump1090](https://github.com/antirez/dump1090)

    ```sh
    $ cd ~/sdr
    
    # clone git repository
    $ git clone https://github.com/antirez/dump1090

    # install
    $ cd dump1090
    $ make
    ```

- run `dump1090`

    ```sh
    # normal mode
    $ ./dump1090

    # raw mode
    $ ./dump1090 --raw

    # interactive mode
    $ ./dump1090 --interactive
    ```

## `pyrtlsdr` Setup

> Reference [[https://github.com/roger-/pyrtlsdr]]

Python wrappers for `rtlsdr`.

- download from GitHub

    ```sh
    $ cd ~/sdr
    $ git clone https://github.com/roger-/pyrtlsdr.git
    ```

- install

    ```sh
    $ cd pyrtlsdr
    $ sudo python setup.py install
    ```

## `RTL-SDR Scanner` Setup

> Reference: [[https://github.com/EarToEarOak/RTLSDR-Scanner]]

Dependencies:
- `pyrtlsdr`

> run `python ~/sdr/RTLSDR-Scanner/src/rtlsdr_scan_diag.py` to test for missing libraries.

#### Run Scanner (with GUI)

````sh
$ python ~/sdr/RTLSDR-Scanner/src/rtlsdr_scan.py
````

#

- download from GitHub

    ```sh
    $ cd ~/sdr
    $ git clone https://github.com/EarToEarOak/RTLSDR-Scanner.git
    ```

- install

    ```sh
    $ cd RTLSDR-Scanner
    $ sudo python setup.py install
    ```

----------

- mount VM shared drive

    ```sh
    $ sudo mount -t vboxsf SHARE_NAME ~/MOUNT_DIR
    ```
