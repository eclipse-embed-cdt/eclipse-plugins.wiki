# Welcome to the GNU ARM Eclipse Plug-ins wiki!

These plug-ins provide Eclipse CDT (C/C++ Development Tooling) extensions for **GNU ARM toolchains like GNU Tools for ARM Embedded Processors**, **Linaro**, etc.

In short, the GNU ARM Eclipse plug-ins allow to create, build, debug and in general to **manage ARM and AArch64 projects** (executables and static/shared libraries, in both 32 and 64-bits versions) with the Eclipse framework (currently tested up to Eclipse 4.4 Luna). The plug-ins run on **Windows**, **GNU/Linux** and **OS X**. For more details please visit the [Features](Features) page.

## How to use
### [Features](Features)

### [Downloads](Downloads)

### [Install](Install)
  * [Overview](Install)
  * [Eclipse plug-ins install](Plugins-install)
  * [Toolchain(s) install](Toolchain-install)
  * [Windows build tools (make & rm) install](https://github.com/gnuarmeclipse/windows-build-tools/wiki/Install)
  * Debugging
    * [Overview](Debugging-install)
    * [SEGGER J-Link install](JLink-install)
    * [OpenOCD install](OpenOCD-install)
    * [QEMU install](QEMU-install)

### Important
  * [Workspace preferences](Workspace-preferences)
  * [Toolchain path](Toolchain-path)
  * [Project portability](Project-portability)

### Tutorials
  * [Create a Blinky ARM test project](Tutorial-Blinky)
  * [Create a Hello ARM test project](Tutorial-Hello)

### How to use
  * [The managed build plug-in](Managed-build)
  * [The packs manager (CMSIS)](Packs-manager)
  * [Assign a device](Project-device)

### [Templates](Templates)
  * [Overview](Templates)
  * [Cortex-M template](Cortex-M-template)
  * [STM32Fxx templates](STM32Fxx-templates)
  * [Freescale KLxx templates](Freescale-KLxx-templates)

### [Debugging](Debugging)
  * [Overview](Debugging)
  * [The SEGGER J-Link plug-in](J-Link-debugging)
  * [The OpenOCD plug-in](OpenOCD-debugging)
  * [The QEMU plug-in](QEMU-debugging)
  * [The peripheral registers view (CMSIS)](Peripheral-registers)

### Advanced
* [Headless builds](Headless-builds)

### Support
* [Known issues](Known-issues)
* [FAQ](FAQ)
* [GitHub tickets](GitHub-tickets)

## Under the hood
### Runtime preferences
* [How Eclipse runtime preferences and defaults work](Eclipse-runtime-preferences)
* [ilg.gnuarmeclipse.managedbuild.cross](Preferences-ilg.gnuarmeclipse.managedbuild.cross) persistent values & toolchain ids
* [ilg.gnuarmeclipse.debug.gdbjtag.jlink](Preferences-ilg.gnuarmeclipse.debug.gdbjtag.jlink) persistent values (workspace)
* [ilg.gnuarmeclipse.debug.gdbjtag.openocd](Preferences-ilg.gnuarmeclipse.debug.gdbjtag.openocd) persistent values (workspace)
* [ilg.gnuarmeclipse.debug.gdbjtag.qemu](Preferences-ilg.gnuarmeclipse.debug.gdbjtag.qemu) persistent values (workspace)

### Debugging options
* [How Eclipse debugging options work](Eclipse-debugging-options)
* [Platform tracing facility](https://wiki.eclipse.org/FAQ_How_do_I_use_the_platform_debug_tracing_facility)

### GNU ARM Eclipse extension points
The GNU ARM Eclipse plug-ins define several custom extension points, to facilitate the integration with third-party plug-ins.
* [ilg.gnuarmeclipse.debug.core.cprojectExtra](Extension-ilg.gnuarmeclipse.debug.core.cprojectExtra) (C Project Extra Data Manager)
* [ilg.gnuarmeclipse.debug.core.svdPath](Extension-ilg.gnuarmeclipse.debug.core.svdPath) (SVD Path Manager)

## Miscellaneous
* [Eclipse Development Tips & Tricks](Eclipse-tips-tricks)
* [PAD file](PAD-file)

## How to build
How to build the plug-ins from sources and publish them.
* [Prerequisites](Build-prerequisites)
* [How to build](Build-procedure)
* [How to publish](Publish-procedure)
* [Development environment](Development-environment)
* [Change log](Change-log) ([2014](Change-log-2014)) ([2013](Change-log-2013)) ([v0.5.x](Change-log-v05x))

## Hardware
* [J-Link and STM32 boards](J-Link-STM32-boards) (how to build a cable to connect the J-Link to STM32 DISCOVERY and NUCLEO boards)

## References

### Eclipse
*   [Eclipse.org Wiki](http://wiki.eclipse.org/Main_Page)
*   [Eclipse User Interface Guidelines](http://wiki.eclipse.org/User_Interface_Guidelines)
*   [SWT Widgets](http://www.eclipse.org/swt/widgets/)
*   [Eclipse Luna documentation](http://help.eclipse.org/luna/index.jsp)
*   [Introduction to Programming with DSF](http://help.eclipse.org/luna/topic/org.eclipse.cdt.doc.isv/guide/dsf/intro/dsf_programming_intro.html)
*   [CDT DSF debug](http://wiki.eclipse.org/CDT/cdt-debug-dsf-gdb-extensibility)

### Other
*   [ARM CMSIS](http://www.keil.com/pack/doc/cmsis/General/html/index.html)
*   [ARM Connected Community: ARM & Keil Tools](http://community.arm.com/groups/tools/blog)
*   [Google Groups: CMSIS](https://groups.google.com/forum/#!forum/cmsis)
*   [Forge site support \#6343 Project description not propagated to all tools](https://sourceforge.net/p/forge/site-support/6343/)

### Installers
*   [NSIS](http://nsis.sourceforge.net/Main_Page)
*   [Single Package](http://blogs.msdn.com/b/windows_installer_team/archive/2009/09/02/authoring-a-single-package-for-per-user-or-per-machine-installation-context-in-windows-7.aspx)

### Articles

-   [GNU ARM Eclipse: open source tools with (experimental) CMSIS Pack support](http://community.arm.com/groups/tools/blog/2014/07/17/gnu-arm-eclipse-open-source-tools-with-experimental-cmsis-pack-support)

### References to GNU ARM Eclipse

- [Getting Started With STM32 Nucleo Development](http://www.amazon.com/Getting-Started-STM32-Nucleo-Development-ebook/dp/B00WBU4BPW)

## Releases
* [latest release](Release-v2.9.3-201508190739) [(download)](https://github.com/gnuarmeclipse/gnuarmeclipse/releases/tag/v2.9.3-201508190739)
* [older releases](Releases)

## [About](About)

