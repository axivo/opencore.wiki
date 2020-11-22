This document provides additional information and examples for OpenCore end-user configuration file format, used to set up the correct functionalities of the macOS operating system and should not be considered a substitute to [official documentation](../../../acidanthera/OpenCorePkg/tree/master/Docs).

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

## Default Components

The following OpenCore components are installed by default:

- [AppleMCEReporterDisabler](https://github.com/acidanthera/bugtracker/issues/424#issuecomment-535624313) (optional, for dual processors)
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
  - [OcBinaryData](https://github.com/acidanthera/OcBinaryData), needed for OpenCanopy

OpenCanopy is a graphical OpenCore user interface that runs in `External PickerMode` and relies on `OpenCorePkg OcBootManagementLib`, similar to the built-in text interface. See the [bugtracker issue](https://github.com/acidanthera/bugtracker/issues/759) details for current development status.

## Default Settings

There are no `default` values within OpenCore. Only `failsafe`, which tries to reduce the harm on your system when the configuration is corrupted.

The goal is to make the OpenCore configuration as user-friendly as possible, while understanding the settings to be applied. Therefore, `OpenCoreBuild` class contains a list of all OpenCore settings updated by repo maintainers, while `setup.py` contains only a list changed settings. This results in a very compact file, easy to read and understand by end-user.

## Recomended Editor

We recommend using [Visual Studio Code](https://code.visualstudio.com) with the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python).

![Visual Studio Code](./images/vscode.png)

You can install Visual Studio Code with [Homebrew](https://brew.sh):

```sh
~$ brew cask install visual-studio-code
```
