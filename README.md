# EDAUtils release bundles

Free and commercial EDA utilities for RTL and IP integration, published as ready-to-run
Linux x86_64 bundles: SystemVerilog, Verilog and VHDL parsers and converters, IP-XACT
(IEEE 1685) tools, UPF (IEEE 1801) and SDC tools, Liberty and VCD parsers, SoC
integration and RTL hierarchy manipulation, testbench and register-model generators.

- Downloads: https://edautils.ai/
- Documentation: https://edautils.com/ (AI SDK: https://edautils.ai/)
- Latest release: [RELEASE_20261208](../../releases/tag/RELEASE_20261208)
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

### baya-shell (`baya-shell`)

Complete SoC integration solution with Tcl API (Recommended)

Keywords: SoC integration tool, RTL hookup, IP assembly, IP-XACT design, Verilog VHDL integration, Tcl API, free EDA tool

- Asset: `baya-shell-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=BayaShell
- Documentation: https://edautils.com/

### compareconnectivitydatabase (`compareconnectivitydatabase`)

Diff the connectivity of two designs: genconnectiondb writes each design's connection database and compareconnectiondb reports every connection added, removed or changed -- did a restructuring change the design?

Keywords: connectivity compare, netlist diff, restructuring check

- Asset: `compareconnectivitydatabase-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Compareconnectivitydatabase
- Documentation: https://edautils.com/

### compareentities (`compareentities`)

Compare VHDL Entities for port/generics changes between versions

Keywords: VHDL entity compare, port comparison, generics comparison, VHDL diff

- Asset: `compareentities-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Compareentities
- Documentation: https://edautils.com/

### compareipxact (`compareipxact`)

Compare two IP-XACT components or designs and report every difference in ports, parameters, bus interfaces, memory maps and registers.

Keywords: IP-XACT compare, IP-XACT diff, IEEE 1685, component comparison

- Asset: `compareipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Compareipxact
- Documentation: https://edautils.com/

### comparemoduleinterfaces (`comparemoduleinterfaces`)

Compare port/parameter changes between Verilog modules to assess integration impact

Keywords: Verilog module compare, port comparison, parameter comparison, interface diff

- Asset: `comparemoduleinterfaces-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Comparemoduleinterfaces
- Documentation: https://edautils.com/

### comparesdc (`comparesdc`)

Compare two SDC constraint files and report every added, removed or changed constraint and argument -- for reviewing timing-constraint changes between design versions.

Keywords: SDC compare, SDC diff, timing constraints comparison, constraint review

- Asset: `comparesdc-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Comparesdc
- Documentation: https://edautils.com/

### compareupf (`compareupf`)

Compare two UPF power-intent files (IEEE 1801) and report added, removed and changed power domains, supply sets, isolation and retention strategies.

Keywords: UPF compare, UPF diff, power intent comparison, IEEE 1801

- Asset: `compareupf-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Compareupf
- Documentation: https://edautils.com/

### createhierarchy (`createhierarchy`)

Group instances to build new Tile/Partition in SoC

Keywords: create hierarchy, group instances, Verilog partition, RTL restructuring, SoC tile

- Asset: `createhierarchy-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Createhierarchy
- Documentation: https://edautils.com/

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

### designplayer-shell (`designplayer-shell`)

All EDAUtils capabilities in commandline mode - Tcl Shell, Python and Java API

Keywords: IP-XACT tool, IP integration, RTL utilities, Tcl shell, Python API, Java API, EDA command line

- Asset: `designplayer-shell-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=DesignplayerShell
- Documentation: https://edautils.com/

### edautils-expert-systems (`edautils-expert-systems`)

Rule-based CDC, RDC and Lint Expert Systems: for every violation a CDC, RDC or Lint tool reports, a verdict (FIX_RTL, WAIVE as a proposal that needs your written reference, FIX_CONSTRAINT or NEEDS_REVIEW) with the rule that fired and its derivation, decided from the elaborated design, the SDC, the designer's intent file and your company methodology. Reads native, Synopsys VC and Siemens Questa report layouts. Independent bundle: works with or without the EDAUtils AI SDK and the FECAD flow, installs its own Python and yosys into a local directory (or system-wide), ships examples with goldens and an evaluation licence.

Keywords: CDC analysis, RDC analysis, lint waiver, clock domain crossing, reset domain crossing, CDC sign-off, rule based expert system, VC CDC report analysis, Questa CDC report analysis, SpyGlass lint analysis, CDC waiver proposal, EDA expert system, free CDC tool

- Asset: `edautils-expert-systems-20261118.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=EdautilsExpertSystems
- Documentation: https://edautils.ai/expert-systems.html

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

### findinstsornets (`findinstsornets`)

Find instances or nets by name or pattern across a Verilog design hierarchy and print their full hierarchical paths.

Keywords: find instance, find net, hierarchical path, Verilog search, design query

- Asset: `findinstsornets-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Findinstsornets
- Documentation: https://edautils.com/

### flatteninstances (`flatteninstances`)

Flatten selective hierarchies in SoC keeping RTL intent intact

Keywords: flatten instances, selective flatten, Verilog hierarchy, RTL flattening

- Asset: `flatteninstances-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Flatteninstances
- Documentation: https://edautils.com/

### flattenverilog (`flattenverilog`)

Flatten all RTL hierarchies in a module

Keywords: flatten Verilog, RTL flattening, hierarchy removal, Verilog netlist

- Asset: `flattenverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Flattenverilog
- Documentation: https://edautils.com/

### genconnectiondb (`genconnectiondb`)

Extract a Verilog/SystemVerilog design's connectivity -- instances, parameter maps, port-to-port and constant connections -- into a Baya connection database (XML and JSON) for querying, diffing or replaying as Baya Tcl.

Keywords: connectivity database, netlist connectivity, Baya connection DB

- Asset: `genconnectiondb-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genconnectiondb
- Documentation: https://edautils.com/

### gendocipxact (`gendocipxact`)

Generate IP documentation (HTML/ODT) from an IP-XACT component: ports, parameters, bus interfaces, memory maps and registers.

Keywords: IP-XACT documentation, register documentation, IP datasheet generator, IEEE 1685

- Asset: `gendocipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Gendocipxact
- Documentation: https://edautils.com/

### gendocverilog (`gendocverilog`)

Generate IP documentation from Verilog definition

Keywords: Verilog documentation, IP documentation generator, module datasheet, port documentation

- Asset: `gendocverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Gendocverilog
- Documentation: https://edautils.com/

### genregistercmodel (`genregistercmodel`)

Generate C model from IP-XACT Register definition

Keywords: C header generator, register C model, IP-XACT registers, firmware header

- Asset: `genregistercmodel-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genregistercmodel
- Documentation: https://edautils.com/

### genregisterdochtml (`genregisterdochtml`)

Generate HTML register documentation from an IP-XACT register definition: address maps, registers, fields and reset values.

Keywords: register documentation, HTML register map, IP-XACT registers, register datasheet

- Asset: `genregisterdochtml-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genregisterdochtml
- Documentation: https://edautils.com/

### genregisteruvmmodel (`genregisteruvmmodel`)

Generate UVM register model from IP-XACT Register File

Keywords: UVM register model, uvm_reg generator, IP-XACT to UVM, RAL model

- Asset: `genregisteruvmmodel-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genregisteruvmmodel
- Documentation: https://edautils.com/

### genwrapperverilog (`genwrapperverilog`)

Generate Verilog wrapper with simple Verilog-95 ports by flattening complex ports

Keywords: Verilog wrapper generator, port flattening, Verilog-95 wrapper, SystemVerilog to Verilog ports

- Asset: `genwrapperverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genwrapperverilog
- Documentation: https://edautils.com/

### genwrappervhdl (`genwrappervhdl`)

Generate VHDL wrapper on top of Verilog module or VHDL entity

Keywords: VHDL wrapper generator, mixed language wrapper, VHDL on Verilog, entity wrapper

- Asset: `genwrappervhdl-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Genwrappervhdl
- Documentation: https://edautils.com/

### ipxact-shell (`ipxact-shell`)

All IP-XACT utilities in commandline with Tcl/Python API

Keywords: IP-XACT, IEEE 1685, IP-XACT editor, IP-XACT generator, Tcl API, Python API

- Asset: `ipxact-shell-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=IpxactShell
- Documentation: https://edautils.com/

### ipxact2tcl (`ipxact2tcl`)

Turn an IP-XACT 1685-2009 component into the ipxact-shell Tcl commands that rebuild it, so the component can be edited and regenerated as a script.

Keywords: IP-XACT to Tcl, IP-XACT component script, IEEE 1685

- Asset: `ipxact2tcl-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxact2tcl
- Documentation: https://edautils.com/

### ipxact2tlm (`ipxact2tlm`)

Generate a SystemC TLM-2.0 model skeleton from an IP-XACT component: registers, memory maps and bus interfaces as TLM sockets.

Keywords: IP-XACT to TLM, SystemC TLM generator, TLM-2.0, virtual platform, IEEE 1685

- Asset: `ipxact2tlm-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxact2tlm
- Documentation: https://edautils.com/

### ipxact2verilog (`ipxact2verilog`)

Generate Verilog module from IP-XACT definition

Keywords: IP-XACT to Verilog, module generator, IEEE 1685, RTL from IP-XACT

- Asset: `ipxact2verilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxact2Verilog
- Documentation: https://edautils.com/

### ipxact2vhdlentity (`ipxact2vhdlentity`)

Generate VHDL entity from IP-XACT Component definition

Keywords: IP-XACT to VHDL, entity generator, IEEE 1685

- Asset: `ipxact2vhdlentity-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxact2Vhdlentity
- Documentation: https://edautils.com/

### ipxactcoherencychecker (`ipxactcoherencychecker`)

Check an IP-XACT component against its RTL for coherency: ports, parameters and bus interfaces that disagree between the two are reported.

Keywords: IP-XACT coherency, IP-XACT vs RTL check, IP packaging verification, IEEE 1685

- Asset: `ipxactcoherencychecker-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactcoherencychecker
- Documentation: https://edautils.com/

### ipxactinterface2svinterface (`ipxactinterface2svinterface`)

Generate SystemVerilog interfaces from IP-XACT bus and abstraction definitions.

Keywords: IP-XACT to SystemVerilog interface, bus definition, abstraction definition, SystemVerilog interface generator

- Asset: `ipxactinterface2svinterface-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactinterface2svinterface
- Documentation: https://edautils.com/

### ipxactlint (`ipxactlint`)

Lint IP-XACT (IEEE 1685-2009/2014/2022) documents against the Semantic Consistency Rules of IEEE 1685 Annex B and the schema identity constraints XSD validation does not enforce; every finding names the file, line, SCR and a fix, with waiver files and CI exit codes.

Keywords: IP-XACT lint, IEEE 1685 semantic consistency rules, SCR checker, IP-XACT 2009 2014 2022, register map checker

- Asset: `ipxactlint-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactlint
- Documentation: https://edautils.com/ipxactlint.html

### ipxactreg2verilog (`ipxactreg2verilog`)

Generate synthesizable Verilog RTL for the registers and address blocks of an IP-XACT component, with a bus interface for register access.

Keywords: register RTL generator, IP-XACT registers to Verilog, memory map RTL, IEEE 1685

- Asset: `ipxactreg2verilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactreg2verilog
- Documentation: https://edautils.com/

### ipxactreg2xlsreg (`ipxactreg2xlsreg`)

Export the registers of an IP-XACT address block to an Excel register spreadsheet for review and documentation.

Keywords: IP-XACT to Excel, register spreadsheet, register export, IEEE 1685

- Asset: `ipxactreg2xlsreg-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactreg2xlsreg
- Documentation: https://edautils.com/

### ipxactreg2xlsxreg (`ipxactreg2xlsxreg`)

EDAUtils ipxactreg2xlsxreg command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `ipxactreg2xlsxreg-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Ipxactreg2xlsxreg
- Documentation: https://edautils.com/

### lib2verilog (`lib2verilog`)

Generate empty Verilog modules (ports only) for every cell in a Liberty .lib library, for netlist compilation without vendor models.

Keywords: Liberty to Verilog, library stub generator, empty module, cell stubs, .lib to Verilog

- Asset: `lib2verilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Lib2verilog
- Documentation: https://edautils.com/

### makestructural (`makestructural`)

EDAUtils makestructural command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `makestructural-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Makestructural
- Documentation: https://edautils.com/

### mergemodules (`mergemodules`)

Pull instances from different modules to build new module, maximizing reuse

Keywords: merge modules, Verilog reuse, module builder, RTL restructuring

- Asset: `mergemodules-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Mergemodules
- Documentation: https://edautils.com/

### parseliberty (`parseliberty`)

Liberty .lib parser implemented in Java

Keywords: Liberty parser, .lib parser, standard cell library, timing library, Java API

- Asset: `parseliberty-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Parseliberty
- Documentation: https://edautils.com/

### parsesdc (`parsesdc`)

Parse an SDC (Synopsys Design Constraints) file with an ANTLR4 grammar and write it back -- a structural front end and Java API for timing-constraint tools.

Keywords: SDC parser, timing constraints, ANTLR SDC grammar

- Asset: `parsesdc-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Parsesdc
- Documentation: https://edautils.com/

### parseupf (`parseupf`)

Parse a UPF (IEEE 1801) power-intent file with an ANTLR4 grammar and write it back, optionally flattened with every sourced file inlined in execution order -- a front end and Java API for UPF tools.

Keywords: UPF parser, IEEE 1801, power intent, ANTLR UPF grammar

- Asset: `parseupf-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Parseupf
- Documentation: https://edautils.com/

### parsevcd (`parsevcd`)

VCD file parser with Java, Python, Tcl support

Keywords: VCD parser, value change dump, waveform parser, IEEE 1364 VCD, Java API

- Asset: `parsevcd-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Parsevcd
- Documentation: https://edautils.com/

### parseverilog (SystemVerilog) (`parseverilog`)

IEEE LRM-compliant SystemVerilog parser with Java, Python, Tcl APIs

Keywords: SystemVerilog parser, Verilog parser, IEEE 1800, Java API, Python API, Tcl API, RTL parser

- Asset: `parseverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=ParseverilogSystemverilog
- Documentation: https://edautils.com/

### parsevhdl (`parsevhdl`)

IEEE LRM-compliant VHDL parser with Java, Python, Tcl APIs

Keywords: VHDL parser, IEEE 1076, VHDL-2008, Java API, Python API, Tcl API

- Asset: `parsevhdl-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Parsevhdl
- Documentation: https://edautils.com/

### preprocessverilog (`preprocessverilog`)

IEEE 1800 SystemVerilog preprocessor: expand `define macros, `include files and `ifdef conditionals and write the preprocessed source.

Keywords: Verilog preprocessor, SystemVerilog preprocessor, macro expansion, ifdef, include

- Asset: `preprocessverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Preprocessverilog
- Documentation: https://edautils.com/

### punchports (`punchports`)

Punch new ports through a Verilog hierarchy: add a port on a sub-module and route it up to the top or across to another instance, with optional feed-through, editing the RTL in place.

Keywords: punch ports, add port through hierarchy, feedthrough, Verilog port routing, RTL editing

- Asset: `punchports-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Punchports
- Documentation: https://edautils.com/

### removeassignments (`removeassignments`)

Remove continuous assignments from Verilog RTL by connecting the driving expression directly, cleaning up wrapper-style assign chains.

Keywords: remove assign, Verilog cleanup, continuous assignment, RTL simplification

- Asset: `removeassignments-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Removeassignments
- Documentation: https://edautils.com/

### removehierarchy (`removehierarchy`)

Remove Verilog RTL hierarchies as specified while maintaining design intent

Keywords: remove hierarchy, ungroup instances, Verilog flatten, RTL restructuring

- Asset: `removehierarchy-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Removehierarchy
- Documentation: https://edautils.com/

### sdc-shell (`sdc-shell`)

SDC constraints parser and Tcl shell: load, query, edit and write back Synopsys Design Constraints (create_clock, set_input_delay, get_ports ...) with a Tcl API.

Keywords: SDC parser, Synopsys Design Constraints, timing constraints, Tcl shell, constraint editor

- Asset: `sdc-shell-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=SdcShell
- Documentation: https://edautils.com/

### sdc2xls (`sdc2xls`)

EDAUtils sdc2xls command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `sdc2xls-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Sdc2xls
- Documentation: https://edautils.com/

### sdc2xlsx (`sdc2xlsx`)

EDAUtils sdc2xlsx command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `sdc2xlsx-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Sdc2xlsx
- Documentation: https://edautils.com/

### sdclint (`sdclint`)

Lint SDC timing constraints: evaluates the decks like a timing tool and checks clocks, generated clocks, IO delays, exceptions and units against a design-independent rule catalogue.

Keywords: SDC lint, timing constraint checker, constraint review

- Asset: `sdclint-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Sdclint
- Documentation: https://edautils.com/

### swapcells (`swapcells`)

Swap library cells or module instances in a Verilog netlist for another cell or module, remapping ports by name -- for library migration and ECO.

Keywords: swap cells, cell replacement, netlist ECO, library migration, Verilog instance swap

- Asset: `swapcells-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Swapcells
- Documentation: https://edautils.com/

### uniquifyverilog (`uniquifyverilog`)

Uniquify Verilog modules, classes, structures, interfaces and packages

Keywords: uniquify Verilog, unique module names, SystemVerilog uniquify, parameterized module

- Asset: `uniquifyverilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Uniquifyverilog
- Documentation: https://edautils.com/

### upf-shell (`upf-shell`)

UPF parser, editor, decompiler, and validator (IEEE 1801-2013 compliant)

Keywords: UPF parser, IEEE 1801, UPF validator, UPF decompiler, power intent, low power

- Asset: `upf-shell-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=UpfShell
- Documentation: https://edautils.com/

### upf2xlsx (`upf2xlsx`)

Bring existing UPF (IEEE 1801) power intent into the xls2upf spreadsheet: evaluates the UPF, follows source/load_upf, and writes one workbook per UPF file that xls2upf turns back into equivalent UPF.

Keywords: UPF to Excel, UPF to spreadsheet, power intent, IEEE 1801, UPF round trip

- Asset: `upf2xlsx-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Upf2xlsx
- Documentation: https://edautils.com/

### upflint (`upflint`)

Lint UPF (IEEE 1801) power intent: evaluates the UPF like a power-intent tool and checks supplies, domains, switches, power states, isolation, level shifting and retention against a rule catalogue, optionally against the RTL.

Keywords: UPF lint, power intent checker, IEEE 1801, low power verification

- Asset: `upflint-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Upflint
- Documentation: https://edautils.com/

### upgradeipxact (`upgradeipxact`)

Upgrade IP-XACT files between schema revisions (SPIRIT 1.4/1.5, IEEE 1685-2009, 2014, 2022).

Keywords: IP-XACT upgrade, IP-XACT 2009 to 2014, IP-XACT 2022, schema migration, IEEE 1685

- Asset: `upgradeipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Upgradeipxact
- Documentation: https://edautils.com/

### validateipxact (`validateipxact`)

IP-XACT syntax and semantics validator

Keywords: IP-XACT validator, IEEE 1685, schema validation, semantic check, IP-XACT 2009 2014 2022

- Asset: `validateipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Validateipxact
- Documentation: https://edautils.com/

### verilog2ipxact (`verilog2ipxact`)

Generate IP-XACT Component from Verilog module with ports and parameters

Keywords: Verilog to IP-XACT, IP-XACT component generator, IEEE 1685, IP packaging

- Asset: `verilog2ipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Verilog2Ipxact
- Documentation: https://edautils.com/

### verilog2lib (`verilog2lib`)

Generate a Liberty .lib library shell from Verilog modules: one cell per module with its pins and directions.

Keywords: Verilog to Liberty, library generator, .lib generator, cell library

- Asset: `verilog2lib-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Verilog2lib
- Documentation: https://edautils.com/

### verilog2systemc (`verilog2systemc`)

Convert Verilog to SystemC keeping original structure

Keywords: Verilog to SystemC, RTL to SystemC, SystemC generator, HDL conversion

- Asset: `verilog2systemc-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Verilog2Systemc
- Documentation: https://edautils.com/

### verilog2vhdl (`verilog2vhdl`)

Convert Verilog to VHDL while maintaining structure and function

Keywords: Verilog to VHDL, RTL converter, Verilog VHDL translation, HDL conversion

- Asset: `verilog2vhdl-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Verilog2Vhdl
- Documentation: https://edautils.com/

### vhdl2ipxact (`vhdl2ipxact`)

Generate IP-XACT component from VHDL entity

Keywords: VHDL to IP-XACT, IP-XACT component generator, IEEE 1685, IP packaging

- Asset: `vhdl2ipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Vhdl2Ipxact
- Documentation: https://edautils.com/

### vhdl2systemc (`vhdl2systemc`)

Convert VHDL RTL to SystemC keeping the original structure and signal names for correlation and co-simulation.

Keywords: VHDL to SystemC, RTL to SystemC, SystemC generator, HDL conversion

- Asset: `vhdl2systemc-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Vhdl2systemc
- Documentation: https://edautils.com/

### vhdl2verilog (`vhdl2verilog`)

Convert VHDL to Verilog keeping same structure for easy correlation

Keywords: VHDL to Verilog, RTL converter, VHDL Verilog translation, HDL conversion

- Asset: `vhdl2verilog-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Vhdl2Verilog
- Documentation: https://edautils.com/

### vhdltbgen (`vhdltbgen`)

VHDL testbench generator with random test vectors

Keywords: VHDL testbench generator, random test vectors, testbench skeleton

- Asset: `vhdltbgen-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Vhdltbgen
- Documentation: https://edautils.com/

### vlogtbgen (`vlogtbgen`)

Verilog testbench generator with random test vectors

Keywords: Verilog testbench generator, random test vectors, testbench skeleton, SystemVerilog testbench

- Asset: `vlogtbgen-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Vlogtbgen
- Documentation: https://edautils.com/

### xls2ipxact (`xls2ipxact`)

Convert XLS-based register definition to IP-XACT format

Keywords: Excel to IP-XACT, register definition, XLS to IP-XACT, memory map generator

- Asset: `xls2ipxact-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Xls2Ipxact
- Documentation: https://edautils.com/

### xls2sdc (`xls2sdc`)

EDAUtils xls2sdc command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `xls2sdc-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Xls2sdc
- Documentation: https://edautils.com/

### xls2upf (`xls2upf`)

Generate a UPF (IEEE 1801) power-intent file from an Excel spreadsheet of power domains, supply sets, isolation, retention, level shifters and power states.

Keywords: Excel to UPF, UPF generator, power intent, IEEE 1801, low power spreadsheet

- Asset: `xls2upf-20261115.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Xls2upf
- Documentation: https://edautils.com/

### xlsx2ipxact (`xlsx2ipxact`)

EDAUtils xlsx2ipxact command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `xlsx2ipxact-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Xlsx2ipxact
- Documentation: https://edautils.com/

### xlsx2upf (`xlsx2upf`)

EDAUtils xlsx2upf command-line tool (auto-registered by the release pipeline -- edit via Admin > Tools Configuration).

- Asset: `xlsx2upf-20261208.tar.gz` on the release page
- Download page: https://edautils.ai/download?tool=Xlsx2upf
- Documentation: https://edautils.com/
