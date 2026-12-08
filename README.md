# EDAUtils release bundles

Free and commercial EDA utilities for RTL and IP integration, published as ready-to-run
Linux x86_64 bundles: SystemVerilog, Verilog and VHDL parsers and converters, IP-XACT
(IEEE 1685) tools, UPF (IEEE 1801) and SDC tools, Liberty and VCD parsers, SoC
integration and RTL hierarchy manipulation, testbench and register-model generators.

- Downloads: https://edautils.ai/
- Documentation: https://edautils.com/ (AI SDK: https://edautils.ai/)
- Latest release: [RELEASE_20261115](../../releases/tag/RELEASE_20261115)
- Support: help@edautils.com

## Install and run

```
tar xzf <tool>-<version>.tar.gz
cd <tool>/*/ && source setup_env.sh      # or setup_env.csh
<tool> -help
```

Every bundle needs a Java 11 or newer JRE on PATH (Java 21 recommended) and ships a time-limited evaluation
licence; commercial licences from help@edautils.com.

## Tools in this release

### IP-XACT GUI (Linux) (`designplayer-gui-linux`)

Complete GUI tool to create/modify IP-XACT files with intuitive interface

- Asset: `DesignPlayer-linux.x86_64-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=IpXactGuiLinux
- Documentation: https://edautils.com/

### IP-XACT GUI (Windows) (`designplayer-gui-windows`)

Complete GUI tool to create/modify IP-XACT files with intuitive interface

- Asset: `DesignPlayer-win32.x86_64-20261115.zip` on the release page
- Download page: https://edautils.ai/download?tool=IpXactGuiWindows
- Documentation: https://edautils.com/

### EDAUtils GK (Gate Keeper) (`edautils-gk`)

Gated continuous integration, test and delivery for SoC design teams: developers and AI agents turn in changes instead of pushing, every change is checked on your batch farm before it reaches the golden repository, and failing changes are isolated and returned with the reason. Works with LSF or SLURM. Install with the bundled install.sh; requires the site's Python (3.11+ on the GK server host, 3.6+ on developer desks) and git 2.30+. Ships a 90-day evaluation licence.

Keywords: gated CI for SoC, continuous integration, pre-merge checks, LSF, SLURM, RTL regression gating

- Asset: `edautils-gk-0.1.0-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=EdautilsGk
- Documentation: https://edautils.com/

### FECAD Flow (`fecadflow-bin`)

Flow automation framework for RTL simulation, synthesis, static checks, equivalence checking and DV regression across an IP hierarchy. Standalone Linux executables, no Python installation required.

- Asset: `fecadflow-bin-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=FECADFlowBinaries
- Documentation: https://edautils.com/
