This document provides additional information and examples for OpenCore end-user configuration file format, used to set up the correct functionalities of the macOS operating system and should not be considered a substitute to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs).

## Recomended Editor

We recommend using [Visual Studio Code](https://code.visualstudio.com) with the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python).

![Visual Studio Code](./images/vscode-setup.png)

You can install Visual Studio Code with [Homebrew](https://brew.sh):

```sh
~$ brew install --cask visual-studio-code
```

## Repo Clone

To clone the repository, run:

```sh
~$ git clone https://github.com/axivo/opencore.git
~$ cd opencore
```

To clone a specific release, run:

```sh
~$ git clone -b <release tag> --single-branch https://github.com/axivo/opencore.git
```

The `<release tag>` can be [1.0.7](./../releases/tag/1.0.7), for example.

## OpenCore Components

The following OpenCore components are installed by default:

- [AppleMCEReporterDisabler](../../../acidanthera/bugtracker/issues/424#issuecomment-535624313) (optional, for dual processors)
- [OpenCorePkg](../../../acidanthera/OpenCorePkg)
  - [OcBinaryData](../../../acidanthera/OcBinaryData), needed for OpenCanopy

OpenCanopy is a graphical OpenCore user interface that runs in `External PickerMode` and relies on `OpenCorePkg OcBootManagementLib`, similar to the built-in text interface. See the [bugtracker issue](../../../acidanthera/bugtracker/issues/759) details for current development status.

## Default Settings

There are no `default` values within OpenCore. Only `failsafe`, which tries to reduce the harm on your system when the configuration is corrupted.

The goal is to make the OpenCore configuration as user-friendly as possible, while understanding the settings to be applied. Therefore, [`OpenCoreBuild` class](Configuration%3A-OpenCoreBuild) contains a list of all OpenCore settings updated by repo maintainers, while `setup.py` contains only a list changed settings. This results in a very compact file, easy to read and understand by end-user.

## Custom Settings

### Variable `kexts`

Contains a list of kext dictionaries, which will configure and add the kexts into EFI tree. Example of installing `Lilu` and `WhateverGreen` kexts:

```python
kexts = [
    {
        'project': 'Lilu',
        'repo': 'acidanthera',
        'version': '1.4.9'
    },
    {
        'project': 'WhateverGreen',
        'repo': 'acidanthera',
        'version': '1.4.4'
    }
]
```

The `project`, `repo` and `version` keys defines the Github download link for [each specified kext](Configuration%3A-Class-OpenCoreBuild#method-install_kextself-repo-project-version-debugfalse).

### Variable `settings`

Contains a list of dictionaries with new properties and values applied to default OpenCore settings. For a detailed explanation of each section, property and value, please refer to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs). Example of updating the default `PlatformInfo` section settings:

```python
'PlatformInfo': {
    'Automatic': False,
    'CustomMemory': False,
    'DataHub': {},
    'Generic': {},
    'Memory': {},
    'PlatformNVRAM': {},
    'SMBIOS': {},
    'UpdateDataHub': False,
    'UpdateNVRAM': False,
    'UpdateSMBIOS': False,
    'UpdateSMBIOSMode': 'Create'
}
```

We will update only the `SMBIOS` and `UpdateSMBIOS` property values, into `setup.py` file:

```python
settings = {
    'PlatformInfo': {
        'SMBIOS': {
            'BoardProduct': 'Mac-27AD2F918AE68F61',
            'FirmwareFeatures': build.unhexlify('03 54 0C E0'),
            'FirmwareFeaturesMask': build.unhexlify('3F FF 1F FF')
        },
        'UpdateSMBIOS': True
    }
}
```

This will make the default `PlatformInfo` section settings look like:

```python
'PlatformInfo': {
    'Automatic': False,
    'CustomMemory': False,
    'DataHub': {},
    'Generic': {},
    'Memory': {},
    'PlatformNVRAM': {},
    'SMBIOS': {
        'BoardProduct': 'Mac-27AD2F918AE68F61',
        'FirmwareFeatures': build.unhexlify('03 54 0C E0'),
        'FirmwareFeaturesMask': build.unhexlify('3F FF 1F FF')
    },
    'UpdateDataHub': False,
    'UpdateNVRAM': False,
    'UpdateSMBIOS': True,
    'UpdateSMBIOSMode': 'Create'
}
```

## File `setup.py`

To create your directory tree and `config.plist`, run:

```sh
~$ python setup.py
```

This will create the following tree, with all required files:

```txt
Volumes
└── EFI
    └── EFI
        ├── BOOT
        └── OC
            ├── ACPI
            ├── Bootstrap
            ├── config.plist
            ├── Drivers
            ├── Kexts
            │   ├── AppleMCEReporterDisabler.kext
            │   │   └── Contents
            ├── Resources
            │   ├── Audio
            │   ├── Font
            │   ├── Image
            │   └── Label
            └── Tools
```

You can validate the `config.plist` file with the following command:

```sh
~$ ./ocvalidate Volumes/EFI/EFI/OC/config.plist
```

Once the directory tree is created the configuration validated, update the EFI contents where your OpenCore based operating system resides:

```sh
~$ diskutil list /dev/disk0
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *500.1 GB   disk0
   1:                        EFI ⁨EFI⁩                     209.7 MB   disk0s1
   2:                 Apple_APFS ⁨Container disk2⁩         499.9 GB   disk0s2

~$ sudo diskutil mount /dev/disk0s1
Password:
Volume EFI on /dev/disk0s1 mounted

~$ ls -lh /Volumes/EFI/EFI
total 3
drwxrwxrwx  1 floren  staff   512B 19 Nov 17:56 BOOT
drwxrwxrwx  1 floren  staff   1.0K 19 Nov 17:56 OC

~$ rm -rf /Volumes/EFI/EFI
~$ cp -a Volumes/EFI/EFI /Volumes/EFI/

~$ sudo diskutil unmount /dev/disk0s1
Volume EFI on disk0s1 unmounted
```
