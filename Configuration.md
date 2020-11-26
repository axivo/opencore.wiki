This document provides additional information and examples for OpenCore end-user configuration file format, used to set up the correct functionalities of the macOS operating system and should not be considered a substitute to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs).

## Recomended Editor

We recommend using [Visual Studio Code](https://code.visualstudio.com) with the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python).

![Visual Studio Code](./images/vscode.png)

You can install Visual Studio Code with [Homebrew](https://brew.sh):

```sh
~$ brew cask install visual-studio-code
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

The `<release tag>` can be [1.0.5](./../releases/tag/1.0.5), for example.

## OpenCore Components

The following OpenCore components are installed by default:

- [AppleMCEReporterDisabler](https://github.com/acidanthera/bugtracker/issues/424#issuecomment-535624313) (optional, for dual processors)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
  - [OcBinaryData](https://github.com/acidanthera/OcBinaryData), needed for OpenCanopy

OpenCanopy is a graphical OpenCore user interface that runs in `External PickerMode` and relies on `OpenCorePkg OcBootManagementLib`, similar to the built-in text interface. See the [bugtracker issue](https://github.com/acidanthera/bugtracker/issues/759) details for current development status.

## OpenCore Settings

There are no `default` values within OpenCore. Only `failsafe`, which tries to reduce the harm on your system when the configuration is corrupted.

The goal is to make the OpenCore configuration as user-friendly as possible, while understanding the settings to be applied. Therefore, `OpenCoreBuild` class contains a list of all OpenCore settings updated by repo maintainers, while `setup.py` contains only a list changed settings. This results in a very compact file, easy to read and understand by end-user.

## AXIVO Settings

### Variable `kexts`

Contains a list of kext dictionaries, which will configure and add the kexts into EFI tree. Example of installing `Lilu` and `Whatevergreen` kexts:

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

### Variable `settings`

Contains a list of dictionaries with new properties and values applied to default OpenCore settings. For a detailed explanation of each section, property and value, please refer to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs). Example of updating the default `PlatformInfo` settings:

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

We will update only the `SMBIOS` and `UpdateSMBIOS` values into `setup.py` file:

```python
'PlatformInfo': {
    'SMBIOS': {
        'BoardProduct': 'Mac-7BA5B2D9E42DDD94',
        'FirmwareFeatures': build.unhexlify('03 54 0C E0'),
        'FirmwareFeaturesMask': build.unhexlify('3F FF 1F FF')
    },
    'UpdateSMBIOS': True
}
```

This will make the default OpenCore `PlatformInfo` settings look like:

```python
'PlatformInfo': {
    'Automatic': False,
    'CustomMemory': False,
    'DataHub': {},
    'Generic': {},
    'Memory': {},
    'PlatformNVRAM': {},
    'SMBIOS': {
        'BoardProduct': 'Mac-7BA5B2D9E42DDD94',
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

Create the `setup.py` file containing all required customizations at the repo root, then execute it into a terminal:

```sh
~$ python --version
Python 2.7.16
~$ git clone https://github.com/axivo/opencore.git
~$ cd opencore
~$ vi setup.py
~$ python setup.py
* OpenCore 0.6.3
  - cleaning directory... OK
  - downloading component... OK
  - building files structure... OK
  - cleaning directory... OK
  - installing AppleMCEReporterDisabler... OK
  - copying OcBinaryData files... OK
* Lilu 1.4.9
  - downloading component... OK
  - building files structure... OK
* NightShiftEnabler 1.0.0
  - downloading component... OK
  - building files structure... OK
* WhateverGreen 1.4.4
  - downloading component... OK
  - building files structure... OK
* OpenCore Configuration
  - generating config.plist... OK
* Miscellaneous
  - fixing file permissions... OK
```
