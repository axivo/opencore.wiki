This wiki page will detail the required steps to generate a basic OpenCore tree and configuration for macOS Big Sur operating system.

## Configuration Setup

In the learning example listed below, we will create a setup file which implements the following customizations:

- OpenCanopy implementation on a black boot screen
- NVMe external disks displayed as internal disks (system specific device path)

The following components will be installed:

- [AppleMCEReporterDisabler](https://github.com/acidanthera/bugtracker/issues/424#issuecomment-535624313) (optional, for dual processors)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
  - [OcBinaryData](https://github.com/acidanthera/OcBinaryData), needed for OpenCanopy

## Clone Repo

See the [global definition](Configuration#repo-clone), for usage.

Create a working branch for your setup:

```sh
~$ git clone https://github.com/axivo/opencore.git
~$ cd opencore
~$ git branch build/big-sur
~$ git checkout build/big-sur
```

## File `setup.py`

See the [global definition](Configuration#file-setuppy), for usage.

Start by editing the `setup.py` file into repo root:

![Visual Studio Code](./images/vscode-setup.png)

Code example, please note the following configuration will not allow you to boot into Catalina or Mojave if you have multiple disks set:

```python
#!/usr/bin/env python

from opencore.build import OpenCoreBuild


if __name__ == '__main__':
    build = OpenCoreBuild('Volumes/EFI')
    build.write_tree()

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
            'Emulate': {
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
                    'UIScale': build.unhexlify('02')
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
    build.write_plist(settings)
    build.run_misc_tasks()
```

## Variable `kexts`

See the [global definition](Configuration#variable-kexts), for usage.

## Variable `settings`

See the [global definition](Configuration#variable-settings), for usage.

### Section `DeviceProperties`

Device properties are part of the IODeviceTree (gIODT) plane of macOS I/O Registry.

#### Property `DeviceProperties` `Add`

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

The above dictionary code will generate into following `config.plist` code:

```xml
<key>DeviceProperties</key>
<dict>
    <key>Add</key>
    <dict>
        <key>Device Path</key>
        <dict>
            <key>built-in</key>
            <data>
            AA==
            </data>
        </dict>
    </dict>
</dict>
```

You can find the `Device Path` with [Hackintool](../../../headkaze/Hackintool):

![Device Path](./images/hackintool-device-path.png)

### Section `Kernel`

This section allows to apply different kinds of kernelspace modifications on Apple Kernel ([XNU](https://opensource.apple.com/source/xnu)).

#### Property `Kernel` `Add`

In this example, we load selected kernel drivers from `/OC/Kexts` directory:

```python
'Kernel': {
    'Add': build.configure_kexts([i['project'] for i in kexts])
}
```

Since there is nothing defined into `kexts` variable, the above dictionary code will generate into following `config.plist` code:

```xml
<key>Kernel</key>
<dict>
    <key>Add</key>
    <array>
        <dict>
            <key>Arch</key>
            <string>x86_64</string>
            <key>BundlePath</key>
            <string>AppleMCEReporterDisabler.kext</string>
            <key>Comment</key>
            <string></string>
            <key>Enabled</key>
            <true/>
            <key>ExecutablePath</key>
            <string></string>
            <key>MaxKernel</key>
            <string></string>
            <key>MinKernel</key>
            <string></string>
            <key>PlistPath</key>
            <string>Contents/Info.plist</string>
        </dict>
    </array>
</dict>
```

#### Property `Kernel` `Emulate`

In this example, we set the failsafe `DummyPowerManagement` value to `False`, making sure `AppleIntelCpuPowerManagement` is enabled:

```python
'Kernel': {
    'Emulate': {
        'DummyPowerManagement': False
    }
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>Kernel</key>
<dict>
    <key>Emulate</key>
    <dict>
        <key>DummyPowerManagement</key>
        <false/>
    </dict>
</dict>
```

### Section `Misc`

TODO

### Section `NVRAM`

TODO

### Section `PlatformInfo`

TODO
