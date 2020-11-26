This wiki page will detail the required steps needed to generate a basic OpenCore tree and configuration for macOS Big Sur operating system.

## Setup

In the learning example listed below, we will create a setup file which implements the following customizations:

- OpenCanopy implementation on a black boot screen
- NVMe external disks displayed as internal disks (system specific device path)

To create your directory tree and `config.plist`, run:

```sh
~$ python setup.py
```

This will create the following tree, with all required files:

```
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

Once the directory tree is created, update the EFI contents where your OpenCore based operating system resides:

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
Volume EFI on /dev/disk0s1 unmounted
```

## File `setup.py`

Please note the following configuration will not allow you to boot into Catalina or Mojave, if you have multiple disks set. Create the `setup.py` file into repo root, with the content listed below:

```python
#!/usr/bin/env python

from opencore.build import OpenCoreBuild


if __name__ == '__main__':
    build = OpenCoreBuild('Volumes/EFI')

    kexts = []

    settings = {
        'DeviceProperties': {
            'Add': {
                'PciRoot(0x0)/Pci(0x7,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)': {
                    'built-in': build.unhexlify('00')
                },
                'PciRoot(0x0)/Pci(0x7,0x0)/Pci(0x0,0x0)/Pci(0x8,0x0)/Pci(0x0,0x0)': {
                    'built-in': build.unhexlify('00')
                }
            }
        },
        'Kernel': {
            'Add': build.configure_kexts([i['project'] for i in kexts]),
            'Emulate': {
                'Cpuid1Data': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 80 00 00 00 00'),
                'Cpuid1Mask': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00'),
                'DummyPowerManagement': False
            }
        },
        'Misc': {
            'Boot': {
                'PickerMode': 'External',
                'ShowPicker': True,
                'Timeout': 10
            }
        },
        'NVRAM': {
            'Add': {
                '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': {
                    'DefaultBackgroundColor': build.unhexlify('00 00 00 00'),
                    'UIScale': build.unhexlify('01')
                },
                '7C436110-AB2A-4BBB-A880-FE41995C9F82': {
                    'run-efi-updater': 'No'
                }
            },
            'Delete': {
                '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': [
                    'DefaultBackgroundColor',
                    'UIScale',
                ],
                '7C436110-AB2A-4BBB-A880-FE41995C9F82': [
                    'run-efi-updater'
                ]
            }
        },
        'PlatformInfo': {
            'SMBIOS': {
                'BoardProduct': 'Mac-27AD2F918AE68F61',
                'FirmwareFeatures': build.unhexlify('03 54 0C E0'),
                'FirmwareFeaturesMask': build.unhexlify('3F FF 1F FF')
            },
            'UpdateSMBIOS': True
        }
    }

    build.write_tree(kexts)
    build.write_plist(settings)
    build.run_misc_tasks()
```

## Variable `kexts`

Contains a list of kext dictionaries, which will configure and add the kexts into EFI tree. If you want to install `Lilu` and `WhateverGreen` kexts for example, use the following format:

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

The `project`, `repo` and `version` keys define the Github download link for [each specified kext](Configuration%3A-OpenCoreBuild#method-install_kextself-repo-project-version-debugfalse).

## Variable `settings`

Contains a list of dictionaries with new properties and values applied to default OpenCore settings. For a detailed explanation of each section, property and value, please refer to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs).

### Section `DeviceProperties`

Device properties are part of the IODeviceTree (gIODT) plane of macOS I/O Registry.

#### Property `Add`

In this example, we change the device properties of two NVMe drives from `external` to `internal`. We use [`build.unhexlify()` method](Configuration%3A-OpenCoreBuild#method-unhexlifyself-string) to transform the `Hex` value into a `Base64 Data` value and insert it into `config.plist` file.

The following dictionary format is used:

```python
'DeviceProperties': {
    'Add': {
        'Device Path': {
            'built-in': build.unhexlify('00')
        }
    }
}
```

You can find the `Device Path` with [Hackintool](../../../headkaze/Hackintool):

![Device Path](./images/hackintool-device-path.png)

### Section `Kernel`

TODO

### Section `Misc`

TODO

### Section `NVRAM`

TODO

### Section `PlatformInfo`

TODO
