This wiki page will highlight the required steps needed to generate a basic OpenCore tree and configuration for macOS Big Sur operating system.

## Setup

In the learning example listed below, we will create a setup file which implements the following customizations:

- OpenCanopy implementation on a black boot screen
- NVMe external disks displayed as internal disks (system specific device path)
- Night Shift enabled

To create your directory tree and `config.plist`, run:

```sh
~$ python setup.py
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

Create the `setup.py` file at the repo root, with following content:

```python
#!/usr/bin/env python

from opencore.build import OpenCoreBuild


if __name__ == '__main__':
    build = OpenCoreBuild('Volumes/EFI')

    kexts = [
        {
            'project': 'NightShiftEnabler',
            'repo': 'cdf',
            'version': '1.0.0'
        }
    ]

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

## Settings Explained

TODO
