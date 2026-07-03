# What is Wine?

[Wine](https://www.winehq.org/?__cf_chl_f_tk=gnE36Dr_pWuD_7OIMTjEvjDMopsNbyEFQbcLvB00PqQ-1783097356-1.0.1.1-6.4SRcWoF8U21HX9utlFsDmfnlSjIGlE2uHfCG1ic_8) (originally an acronym for "Wine Is Not an Emulator") is a compatibility layer capable of running Windows applications on several POSIX-compliant operating systems, such as Linux, macOS, & BSD. Instead of simulating internal Windows logic like a virtual machine or emulator, Wine translates Windows API calls into POSIX calls on-the-fly, eliminating the performance and memory penalties of other methods and allowing you to cleanly integrate Windows applications into your desktop.

### How to install Wine

Update your machine

```
sudo pacman -Syyu
```
Once you updated the enabled repository you can install `wine` as you would normally do it along with `winetricks`.

```
sudo pacman -S wine winetricks
```

You can check which `wine` version you installed by running;

```
wine --version
```
# Wine prefix

A `Wine prefix` refers to a specific directory created by the `Wine` software that simulates a Windows environment for running Windows applications on Linux. Each prefix can be customized to host different applications, allowing for separate configurations and settings.

### Creating a wine prefix

Create a directory where you want to store all the game files and related.

```
mkdir /path/
```
Now we will turn that directory into a `wine prefix` by using the following command;

```
WINEPREFIX="/path/" winecfg
```
- Replace `/path/` to the actual path of the directory you just created

Once the `winecfg` window appers the prefix is created and you can close the window.

# Winetricks

`Winetricks` is a helper script to download and install various redistributable runtime libraries needed to run some programs in `Wine`.
These may include replacements for components of Wine using closed source libraries.

### Installing components using Winetricks

Let's start by installing the `Core Fonts` and `Tahoma` as an example since many Windows applications rely on Microsoft's default fonts for proper text rendering. (I highly recommend installing these on every `wine prefix`)

```
WINEPREFIX="/path/" winetricks --force corefonts tahoma
```

`Visual C++ Redistributables` are another excellent example because they're among the most commonly required components on many Windows applications and games. So to install the "famous" `Visual C++ Redistributable Runtimes All-in-One`:

```
WINEPREFIX="/path/" winetricks --force vcrun2005 vcrun2008 vcrun2010 vcrun2012 vcrun2013 vcrun2015 vcrun2017 vcrun2019 vcrun2022
```
