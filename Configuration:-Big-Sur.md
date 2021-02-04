This wiki page will detail the required steps to generate a basic OpenCore tree and configuration for macOS Big Sur operating system.

## Configuration Setup

In the learning example listed below, we will create a setup file which implements the following customizations:

- OpenCanopy implementation on a black boot screen
- Pulse RX580 GPU hardware acceleration support, through iMacPro hybridization (system specific device path)
- NVMe external disks displayed as internal disks (system specific device path)
- Software Updates enabled (VMM flag set to On with `Cpuid1Mask`)
- Night Shift enabled

The following components will be installed:

- [AppleMCEReporterDisabler](https://github.com/acidanthera/bugtracker/issues/424#issuecomment-535624313) (optional, for dual processors)
- [Lilu](https://github.com/acidanthera/Lilu)
  - [NightShiftEnabler](https://github.com/cdf/NightShiftEnabler)
  - [WhateverGreen](https://github.com/acidanthera/WhateverGreen)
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

OpenCore `0.6.6` code example:

```python
#!/usr/bin/env python

from opencore.build import OpenCoreBuild


if __name__ == '__main__':
    kexts = [
        {
            'project': 'Lilu',
            'repo': 'acidanthera',
            'version': '1.5.1'
        },
        {
            'project': 'NightShiftEnabler',
            'repo': 'cdf',
            'version': '1.1.0'
        },
        {
            'project': 'WhateverGreen',
            'repo': 'acidanthera',
            'version': '1.4.7'
        }
    ]
    build = OpenCoreBuild('Volumes/EFI', kexts)
    build.write_tree()

    settings = {
        'DeviceProperties': {
            'Add': {
                'PciRoot(0x0)/Pci(0x3,0x0)/Pci(0x0,0x0)': {
                    'agdpmod': build.unhexlify('70 69 6B 65 72 61 00'),
                    'rebuild-device-tree': build.unhexlify('00'),
                    'shikigva': build.unhexlify('50'),
                    'unfairgva': build.unhexlify('01 00 00 00')
                },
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
                'Cpuid1Data': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 80 00 00 00 00'),
                'Cpuid1Mask': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 80 00 00 00 00'),
                'DummyPowerManagement': False,
                'MaxKernel': '',
                'MinKernel': ''
            }
        },
        'Misc': {
            'Boot': {
                'PickerMode': 'External'
            }
        },
        'NVRAM': {
            'Add': {
                '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': {
                    'DefaultBackgroundColor': build.unhexlify('00 00 00 00'),
                    'UIScale': build.unhexlify('02')
                }
            },
            'Delete': {
                '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': [
                    'DefaultBackgroundColor',
                    'UIScale'
                ]
            }
        },
        'PlatformInfo': {
            'SMBIOS': {
                'BIOSVersion': '9999.0.0.0.0',
                'BoardProduct': 'Mac-7BA5B2D9E42DDD94'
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

In this example, we change the device properties of two NVMe drives from `external` to `internal`. We use [`build.unhexlify()` method](Configuration%3A-Class-OpenCoreBuild#method-unhexlifyself-string) to transform the `Hex` value into a `Base64 Data` value and insert it into `config.plist` file.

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

![Device Path](./images/hackintool-device-path-ssd.png)

### Section `Kernel`

This section allows to apply different kinds of kernelspace modifications on Apple Kernel ([XNU](https://opensource.apple.com/source/xnu)).

#### Property `Kernel` `Emulate`

In this example, we set the sequence of EAX, EBX, ECX, EDX values to replace CPUID call in XNU kernel with `Cpuid1Data` property, the bit mask of active bits in `Cpuid1Data` with `Cpuid1Mask` property and failsafe `DummyPowerManagement` property value to `False`, making sure `AppleIntelCpuPowerManagement` is enabled:

```python
'Kernel': {
    'Emulate': {
        'Cpuid1Data': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 80 00 00 00 00'),
        'Cpuid1Mask': build.unhexlify('00 00 00 00 00 00 00 00 00 00 00 80 00 00 00 00'),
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
        <key>Cpuid1Data</key>
        <data>
        AAAAAAAAAAAAAACAAAAAAA==
        </data>
        <key>Cpuid1Mask</key>
        <data>
        AAAAAAAAAAAAAACAAAAAAA==
        </data>
        <key>DummyPowerManagement</key>
        <false/>
    </dict>
</dict>
```

### Section `Misc`

#### Property `Misc` `Boot`

In this example, we set the boot picker to OpenCanopy and display it on every OS start for 10 seconds:

```python
'Misc': {
    'Boot': {
        'PickerMode': 'External',
        'ShowPicker': True,
        'Timeout': 10
    }
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>Misc</key>
<dict>
    <key>Boot</key>
    <dict>
        <key>PickerMode</key>
        <string>External</string>
        <key>ShowPicker</key>
        <true/>
        <key>Timeout</key>
        <integer>10</integer>
    </dict>
</dict>
```

### Section `NVRAM`

#### Property `NVRAM` `Add`

In this example, we set the boot graphics variable names and values into AppleNVRAM `4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14` GUID:

```python
'NVRAM': {
    'Add': {
        '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': {
            'DefaultBackgroundColor': build.unhexlify('00 00 00 00'),
            'UIScale': build.unhexlify('02')
        }
    }
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>NVRAM</key>
<dict>
    <key>Add</key>
    <dict>
        <key>4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14</key>
        <dict>
            <key>DefaultBackgroundColor</key>
            <data>
            AAAAAA==
            </data>
            <key>UIScale</key>
            <data>
            Ag==
            </data>
        </dict>
    </dict>
</dict>
```

#### Property `NVRAM` `Delete`

In this example, we unset the boot graphics variable names and values into AppleNVRAM `4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14` GUID:

```python
'NVRAM': {
    'Delete': {
        '4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14': [
            'DefaultBackgroundColor',
            'UIScale'
        ]
    }
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>NVRAM</key>
<dict>
    <key>Delete</key>
    <dict>
        <key>4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14</key>
        <array>
            <string>DefaultBackgroundColor</string>
            <string>UIScale</string>
        </array>
    </dict>
</dict>
```

### Section `PlatformInfo`

#### Property `PlatformInfo` `SMBIOS`

In this example, we set the Mac BIOS firmware version and board ID:

```python
'PlatformInfo': {
    'SMBIOS': {
        'BIOSVersion': '9999.0.0.0.0',
        'BoardProduct': 'Mac-7BA5B2D9E42DDD94'
    }
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>PlatformInfo</key>
<dict>
    <key>SMBIOS</key>
    <dict>
        <key>BIOSVersion</key>
        <string>9999.0.0.0.0</string>
        <key>BoardProduct</key>
        <string>Mac-7BA5B2D9E42DDD94</string>
    </dict>
</dict>
```

#### Property `PlatformInfo` `UpdateSMBIOS`

In this example, we set the Mac BIOS firmware version and board ID:

```python
'PlatformInfo': {
    'UpdateSMBIOS': True
}
```

The above dictionary code will generate into following `config.plist` code:

```xml
<key>PlatformInfo</key>
<dict>
    <key>UpdateSMBIOS</key>
    <true/>
</dict>
```
