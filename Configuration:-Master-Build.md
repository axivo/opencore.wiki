This wiki page will detail the required steps to generate the latest OpenCore (master build) binaries.

## Master Build

There are cases where advanced users want to experiment with new OpenCore features available only in master repo. To build the latest OpenCore release from master, you will need to install the the following build dependencies:

- acpica
- mtoc
- nasm

You can install them with [Homebrew](https://brew.sh):

```sh
~$ brew install acpica mtoc nasm
```

If the current [OpenCore release](../../../acidanthera/OpenCorePkg/releases) is `0.6.3`, the master build version will be the next scheduled release, for example `0.6.4`. Clone the OpenCore repo and build the binaries:

```sh
~$ git clone https://github.com/acidanthera/OpenCorePkg.git
~$ cd OpenCorePkg
~$ IGNORE_MTOC_VERSION=1 sh build_oc.tool

~$ ls -lh Binaries
total 13168
-rw-r--r--  1 floren  staff   3.6M 28 Nov 23:41 OpenCore-0.6.4-DEBUG.zip
-rw-r--r--  1 floren  staff   2.8M 28 Nov 23:42 OpenCore-0.6.4-RELEASE.zip
```

To generate a basic OpenCore tree and configuration using the new binary, use the following steps:

- Create a new branch:

    ```sh
    ~$ git clone https://github.com/axivo/opencore.git
    ~$ cd opencore
    ~$ git branch build/oc-0.6.4
    ~$ git checkout build/oc-0.6.4
    ```

- Copy the new binary into [`opencore/files` directory](../../opencore/tree/master/files)
- Update the `OpenCoreBuild` `self.version` variable from `0.6.3` to `0.6.4` in [`opencore/build.py` file](../../opencore/blob/master/opencore/build.py)
- Run the `python setup.py` command
