[![Build Status](https://travis-ci.com/AliceO2Group/ReadoutCard.svg?branch=master)](https://travis-ci.com/AliceO2Group/ReadoutCard)
[![JIRA](https://img.shields.io/badge/JIRA-Report%20issue-blue.svg)](https://alice.its.cern.ch/jira/secure/CreateIssue.jspa?pid=11700&issuetype=1) [![](http://ali-ci.cern.ch/repo/buildstatus/AliceO2Group/ReadoutCard/master/build_ReadoutCard_o2-dataflow.svg)](https://ali-ci.cern.ch/repo/logs/AliceO2Group/ReadoutCard/master/latest/build_ReadoutCard_o2-dataflow/fullLog.txt)

ReadoutCard (RoC) module
===================

Table of Contents
===================
1. [Introduction](#introduction)
2. [Usage](#usage)
  * [Addressing](#addressing)
  * [DMA channels](#dma-channels)
  * [Card Configurator](#card-configurator)
  * [BAR interface](#bar-interface)
  * [Parameters](#parameters-1)
  * [Utility programs](#utility-programs)
  * [Logging](#logging)
  * [Exceptions](#exceptions)
  * [Python interface](#python-interface)
3. [Installation](#installation)
4. [Implementation notes](#implementation-notes)
5. [Known issues](#known-issues)


Introduction
===================
The ReadoutCard module`*` is a C++ library that provides a high-level interface for accessing and controlling 
high-performance data acquisition PCIe cards.

Included in the library are several supporting command-line utilities for listing cards, accessing registers, 
performing tests, maintenance, benchmarks, etc. See the section 'Utility programs' for more information. 

If you are just interested in reading and writing to the BAR, without particularly high performance requirements,
feel free to skip ahead to the section "Python interface" for the most convenient way to do so.

The library currently supports the C-RORC and CRU cards.

`*` *Formerly known as the RORC module*

## Terminology
The following table provides an overview of the units in the memory layout that you might encounter 

| Unit | Description | Typical size |
| --- | --- | --- |
| Channel buffer | A typically large buffer for DMA transfers from one DMA channel. Typically created by readout process by allocating hugepages | Several GiB |
| Hugepage       | A large CPU MMU page | 2 MiB or 1 GiB |  
| Superpage      | A physically contiguous subdivision of a hugepage (1 MiB multiple). It is passed to the driver, which will fill it with DMA pages without further intervention | 2 MiB |
| DMA page       | The unit of individual DMA transfers used by the card | 8 KiB for CRU, configurable for C-RORC |

### The MMU, hugepages, and the IOMMU
Most x86-64 CPUs have an MMU that supports 4 KiB, 2 MiB and 1 GiB page sizes. 
4KB is the default, while the bigger ones are referred to as hugepages in Linux.
Since the cards can have DMA page sizes larger than 4KiB (the CRU's is 8KiB for example),
a 4KiB page size can easily become problematic if they are at all fragmented.
The roc-dma-bench program uses hugepages to ensure the buffer's memory is more contiguous and the DMA scatter-gather 
list is small.

But hugepages have to be allocated in advance. And they're not really needed with the IOMMU enabled 
(note: the IOMMU has an impact on DMA throughput and CPU usage).
With an enabled IOMMU, the ReadoutCard library will be able to present any user-allocated buffer that was registered
with the channel as a contiguous address space to the card, simplifying DMA buffer management.

When implementing a readout program with the ReadoutCard library, it is practically mandatory to either 
enable the IOMMU, or allocate the DMA buffer using hugepages.

Note that an IOMMU may not be available on your system.

For more detailed information about hugepages, refer to the linux kernel docs: 
  https://www.kernel.org/doc/Documentation/vm/hugetlbpage.txt
  
For information on how to configure the IOMMU and hugepages for the purposes of this library, 
see the "Installation" section.


Usage
===================
For a simple usage example, see the program in `src/Example.cxx`.
For high-performance readout, the benchmark program `src/CommandLineUtilities/ProgramDmaBench.cxx` may be more
instructive.

Addressing
----------
ReadoutCard addresses the cards on the level of a PCIe _endpoint_.

A physical CRU is split into two logical endpoints, with each one addressing 12 of its 24 links. Endpoint 0 sees virtual links 0-11 (physical links 0-11) while endpoint 1 sees virtual links 0-11 (physical links 12-23).
Each endpoint publishes two BAR interfaces; BAR 0 for DMA orchestration and BAR 2 for everything else.
Each endpoint corresponds to a separate DMA channel.

A physical CRORC corresponds to a single endpoint, addressing its 6 links, with each one having its own BAR interface and DMA channel.

| Card        | CRU  |              | CRORC |
| ----------- | ---- | ------------ | ----- |
| Endpoint    | 0    |    1         |   0   |
| Link #      | 0-11 | 0-11 (12-23) |  0-5  |
| BAR #       | 0/2  | 0/2          |  0-5  |
| DMA Channel | 0    | 0            |  0-5  |



ReadoutCard provides several ways to address a card endpoint:

1) By the "Sequence ID"; a string with a '#' prefix followed by the sequence number which corresponds to an endpoint (e.g. `#2`).
2) By the "PCI Address"; a string following the format "[bus]:[device].[function]", made up of the PCI values which correspond to an endpoint (e.g. `3b:00.0`).
3) By the "Serial-Endpoint ID"; a string following the format "[serial]:[endpoint]", made up of the card's unique serial number and its endpoint (e.g. `1024:1`).

Addressing information is provided by the [roc-list-cards](https://github.com/AliceO2Group/ReadoutCard#roc-list-cards) tool, as shown below:

```
$ roc-list-cards
============================================================================
  #   Type   PCI Addr   Serial   Endpoint   NUMA  FW Version   UL Version
----------------------------------------------------------------------------
  0   CRORC  d8:00.0    2942     0          1     v2.7.0       n/a
  1   CRU    3b:00.0    1041     0          0     f0e4f4fa     f0e4f4fa
  2   CRU    3c:00.0    1041     1          0     f0e4f4fa     f0e4f4fa
  3   CRU    af:00.0    1239     0          1     v3.9.1       f71faa86
  4   CRU    b0:00.0    1239     1          1     v3.9.1       f71faa86
============================================================================
```

Any of the above options can be used to specify an endpoint for all the relevant [command-line utility programs](https://github.com/AliceO2Group/ReadoutCard#utility-programs), as an argument to the `--id` command-line option.

The same strings are used for the [`CardId`](https://github.com/AliceO2Group/ReadoutCard#card-id) parameter when using the ReadoutCard library.

DMA channels
-------------------
Clients can acquire a lock on a DMA channel by instantiating a `DmaChannelInterface` implementation through 
the `ChannelFactory` class. Once this object is constructed, it will provide exclusive access to the DMA channel.

The user will need to specify parameters for the channel by passing an instance of the `Parameters` 
class to the factory function. 
The most important parameters are the card ID (either a serial number or a PCI address), the channel number, and the
buffer parameters.
The serial number and PCI address (as well as additional information) can be listed using the `roc-list-cards` 
utility.
The buffer parameters specify which region of memory, or which file to map, to use as DMA buffer.
See the `Parameters` class's setter functions for more information about the options available, or the
[Parameters](#parameters-1) section of this README.

Once a DMA channel has acquired the lock, clients can call `startDma()` and start pushing superpages to the driver's
transfer queue.
The user can check how many superpage slots are still available with `getTransferQueueAvailable()`.
For reasons of performance and simplicity, the driver operates in the user's thread and thus depends on the user calling `fillSuperpages()` periodically.
This function will start data transfers, and users can check for arrived superpages using `getReadyQueueSize()`.
If one or more superpage have arrived, they can be inspected and popped using the `getSuperpage()` and 
`popSuperpage()` functions.

DMA can be paused and resumed at any time using `stopDma()` and `startDma()`

### Data Source

#### CRU

The `Data Source` parameter for the CRU DMA Channel should be used as follows:

| `DataSource`        | Data Source |
| ------------------- | ----------- |
| `Fee`               | FEE (GBT)   |
| `Ddg`               | DDG (GBT)   |
| `Internal`          | DG          |

#### CRORC

| `DataSource`        | Data Source |
| ------------------- | ----------- |
| `Fee`               | FEE (GBT)   |
| `Siu`               | SIU         |
| `Diu`               | DIU         |
| `Internal`          | DG          |


Card Configurator
-------------------
The `CardConfigurator` class offers an interface to configure the Readout Card. In
order to configure the CRU or CRORC, one has to create a `CardConfigurator` object. The constructor can either be called with a list of
parameters, or a path to a configuration file, specifying these parameters.

The constructor also takes an optional `ConfigureOptions` struct (see [ConfigureOptions.h](include/ReadoutCard/ConfigureOptions.h)),
which controls *how* the configuration is applied, as opposed to the `Parameters`, which define *what* is configured:

| Field         | Values                 | Default | Description                                                                                       |
| ------------- | ---------------------- | ------- | ------------------------------------------------------------------------------------------------- |
| `force`       | `true`, `false`        | `false` | Rewrite all settings, even if the card state already matches the requested configuration         |
| `clockConfig` | `Yes`, `No`, `Only`    | `Yes`   | CRU clock (TTC) configuration: run it with the rest, skip it, or run only the clock configuration |

```cpp
ConfigureOptions options;
options.force = true;
options.clockConfig = ConfigureOptions::ClockConfig::No;
CardConfigurator(parameters, options);
```

### CRU Parameters

The `CardConfigurator` utilizes the `Parameters` class, the same class where Parameters are specified for DMA channels. For the
Card Configurator, the parameters need to be initialized for the card on BAR2. The command that
achieves that is `makeParameters(cardId, 2)`. Refer to the [Parameters](#parameters-1) section for more information.

The Parameters that affect the configuration of the CRU, their possible values (in ()) and their default values (in []) are as follows:

`AllowRejection (true | false) [false]`

`CruId (0x0-0xffff) [0x0]`

`Clock (LOCAL | TTC) [LOCAL]`

`DatapathMode (PACKET | STREAMING) [PACKET]`

`DownstreamData (CTP | PATTERN | MIDTRG) [CTP]`

`GbtMode (GBT | WB) [GBT]`

`GbtMux (TTC | DDG | SWT | TTCUP |UL) [TTC]`

`LinkLoopbackEnabled (true | false) [false]`

`PonUpstreamEnabled (true | false) [false]`

`OnuAddress (0-4294967296) [0]`

`DynamicOffsetEnabled (true | false) [false]`

`TriggerWindowSize (0 - 65535) [1000]`

`GbtEnabled (true | false) [true]`

`UserLogicEnabled (true | false) [false]`

`DropBadRdhEnabled (true | false) [false]`

To set any of the above parameters the usual template can be followed.

```
params.set[ParamName](Parameters::[ParamName]::fromString(paramValueString));
params.set[ParamName](Parameters::[ParamName]::type::[paramValue]);
```

For example, to set the `Clock` one can use on of the following:

```
params.setClock(Parameters::Clock::fromString(clockString));
params.setClock(Parameters::Clock::type::Local);
```

The above parameters will be set for the enabled links, as specified by the `LinkMask` parameter. See the [LinkMask](#linkmask) section
for more info.

Note that for `AllowRejection`, `LinkLoopbackEnabled`, `PonUpstreamEnabled`, `DynamicOffsetEnabled`, `GbtEnabled`, `UserLogicEnabled`, `DropBadRdhEnabled` it is sufficient to do the following, as they are simply booleans.

```
params.setAllowRejection(true);
params.setLinkLoopbackEnabled(true);
params.setPonUpstreamEnabled(true);
params.setDynamicOffsetEnabled(true);
...
```

Likewise for `OnuAddress`, passing the int is enough.

```
params.setOnuAddress(42)
```

### CRORC Parameters

The CRORC parameters which can be defined from configuration file are: `crorcId`, `dynamicOffset`, `timeframeLength`.


### Configuration File

The string containing the path to the configuration file has to start with "file:", otherwise the
`CardConfigurator` will disregard it as invalid. Parameters are split between "global" and "per-link". 

The "global" parameters are:

```
clock
cruId
datapathMode
loopback
gbtMode
downstreamData
ponUpstream
onuAddress
dynamicOffsetEnabled
triggerWindowSize
gbtEnabled
UserLogicEnabled
DropBadRdhEnabled
```

The "per link" parameters are
```
enabled
gbtMux
```

The configuration file separates the parameter into three groups.

1. `[cru]`

    This parts concerns global (i.e. non-link specfic) cru configuration.

2. `[links]`

    This part refers to all the links. Configuration that goes in this group will be applied to all links, unless specifically
    setting parameters for individual links in the next section. For example to enable all links with SWT MUX by default:

    ```
    [links]
    enabled=true
    gbtMux=swt
    ```

3. `[link*]`

    This part configures only the individual link and __overrides__ any previous parameters for the specific link. For example:
    ```
    [link4]
    enabled=true
    gbtMux=ttc
    ```

An example configuration file is provided with [cru_template.cfg](cru_template.cfg).

---

An example of using the `CardConfigurator`, with `Parameters` or a config file, can be found in [ProgramConfig.cxx](src/CommandLineUtilities/ProgramConfig.cxx)

BAR interface
-------------------
Users can also get a limited-access object (implementing `BarInterface`) from the `ChannelFactory`. 
This provides an interface to reading and writing registers to the BAR.
Currently, there are no limits imposed on which registers are allowed to be read from and written to, so it is still a
"dangerous" interface. But in the future, protections may be added.

Parameters
-------------------
The `Parameters` class holds parameters used for the DMA Channel, the BAR and the Card Configurator. In order to instanciate a
`Parameters` object one needs to specify at the minimum the card ID and the channel number (i.e. the BAR# to access on the CRU).
(To be updated with CRORC. Please assume for now that everything below is CRU-specific.)

### Card ID
To make an instance of the `Parameters` class the card ID has to be passed to `makeParameters()` as a `Parameters::CardIdType` object. To construct this from a string one has to use the function `Parameters::cardIdFromString(cardIdString)`.

### Channel Number
The BAR to access. Normally DMA transactions are done through BAR0 and configuration and status reports are done through BAR2.
Also needs to be passed to `makeParameters()` resulting in the following call:
```
Parameters params = Parameters::makeParameters(cardId, channelNumber);
```

### BufferParameters
The parameters of the user-provided DMA buffer. Can be a memory address, or a file.

```
params.setBufferParameters(buffer_parameters::Memory {address, size});
params.setBufferParameters(buffer_parameters::File {pathString, size});
```

### LinkMask 
The link mask indicates which links to use. The `LinkMask` has to be set through a string that may contain comma separated
integers or ranges. For example: `0,1,2,8-10` or `0-19,21-23`.

```
params.setLinkMask(LinkMaskFromString(linkMaskString));
```

### FirmwareCheck
The firmware check parameter is by default enabled. It can be used to disable the firmware check when opening a DMA channel.
```
params.setFirmwareCheckEnabled(true);
```

### Other parameters
Operations on all other parameters can be done through setter, getter and getterRequired() functions, as seen in [Parameters.h](include/ReadoutCard/Parameters.h)

Utility programs
-------------------
The module contains some utility programs to assist with ReadoutCard debugging and administration.
For detailed information and usage examples, use a program's `--help` option.

Most programs will also provide more detailed output when given the `--verbose` option.

### roc-bar-stress
Tool to stress BAR accesses and evaluate performance.

### roc-bench-dma
DMA throughput and stress-testing benchmarks.
It may use files in these directories for DMA buffers: 
* `/var/lib/hugetlbfs/global/pagesize-2MB`
* `/var/lib/hugetlbfs/global/pagesize-1GB`
The program will report the exact file used. 
They can be inspected manually if needed, e.g. with hexdump: `hexdump -e '"%07_ax" " | " 4/8 "%08x " "\n"' [filename]`

The data source is selected with `--data-source`. The default is `INTERNAL`, i.e. the on-card data generator, which does not
depend on the links or on the CTP emulator. For a CRU to receive data from the links (as readout does), use `--data-source=FEE`;
the card must have been configured with `o2-roc-config`, and triggers must be provided, e.g. by `o2-roc-ctp-emulator`, once the DMA is started.

The `--bar-hammer` option (CRU only) additionally stresses the BAR with repeated writes while the DMA is running, and reports the
BAR write throughput. It writes to the CRU ID field (bits 27:16) of the BSP user control register (BAR 2, address 0x18), cycling through
all values, leaving the other bits untouched; the original value is restored at the end of the test.

Example usage, with a CRU receiving data from link 0 (using the same configuration as the readout test setup):
```
# configure the card (once): local clock, link 0, streaming mode, GBT loopback, 32 HBF per timeframe
o2-roc-config --id=af:00.0 --links=0 --clock=local --bypass --data=streaming --loop --dyn --force --tf=32

# start the benchmark, reading 10 GB from the links, and stressing the BAR in parallel
o2-roc-bench-dma --id=af:00.0 --data-source=FEE --bytes=10G --bar-hammer

# in another terminal, once "Starting DMA" is displayed: start the triggers (continuous mode)
o2-roc-ctp-emulator --id=af:00.0 --trigger-mode=continuous
# ... and stop them when done (the benchmark ends by itself once --bytes is reached)
o2-roc-ctp-emulator --id=af:00.0 --eox
```
Remove `--bar-hammer` for a pure DMA benchmark. Use `--help` for the full list of options, e.g. to disable the data checks.


### roc-cleanup
In the event of a serious crash, such as a segfault, it may be necessary to clean up and reset.
This tool serves this purpose and is intended to be run as root. Be aware that this will make every
running instance of readout.exe or roc-bench-dma fail.

### roc-config
Configures the CRU. Can be executed with a list of parameters, or with a [configuration file](#configuration-file). Uses the [Card Configurator](#card-configurator). For more details refer to the `--help` dialog of the binary.

The `--clock-config` option (`yes`, `no`, `only`; default `yes`) sets when the CRU clock is configured. The clock
configuration (clock selection, TTC/PON calibration and GBT calibration) is slow, so it can be done separately from the
rest of the configuration:
* `yes`: the clock is configured together with the other settings.
* `no`: the clock configuration is skipped, and only the other settings are configured.
* `only`: only the clock is configured, and the other settings are left untouched.

When `--force` is not set, only the settings selected by `--clock-config` are compared with the current card state to decide
whether reconfiguring is needed. Example:
```
o2-roc-config --id=b0:00.0 --tf=32 --clock-config=only   # configure the clock
o2-roc-config --id=b0:00.0 --tf=32 --clock-config=no     # configure the rest, without touching the clock
```

### roc-example
The compiled example of `src/Example.cxx`
 
### roc-flash
Flashes firmware from a file onto the card.
Note that it is not advised to abort a flash in progress, as this will corrupt the firmware present on the card. 
Please commit to your flash.

Once a flash has completed, the host will need to be rebooted for the new firmware to be loaded.

Currently only supports the C-RORC.

### roc-flash-read
Reads from the card's flash memory.

Currently only supports the C-RORC.

### roc-list-cards
Lists the readout cards present on the system along with information documented in the following table. Every entry represents
an endpoint. For every physical card present in the system, two endpoint entries should be extended for the CRU and one for the
CRORC.

| Parameter    | Description                                                                           |
| ------------ | ------------------------------------------------------------------------------------- |
| `#`          | Sequence ID. Used for addressing within `ReadoutCard` (int)                           |
| `Type`       | The card type (`CRU` or `CRORC`)                                                      |
| `PCI Addr`   | PCI address of the card                                                               |
| `Serial`     | The serial of the card (3-5 digit int)                                                |
| `Endpoint`   | Endpoint ID (`0/1` for a CRU, `0` for a CRORC)                                        |
| `NUMA`       | NUMA node of the card (`0` or `1`)                                                    |
| `FW Version` | Firmware version installed (`vx.y.z` if identified and supported, git hash otherwise) |
| `UL Version` | User Logic version installed (git hash)                                               |

Output may be in ASCII table (default), or JSON format (`--json-out` option).

### roc-metrics
Outputs metrics for the ReadoutCards. Output may be in an ASCII table (default) or in JSON (`--json-out` option) format.

Parameter information can be extracted from the monitoring table below.

#### Monitoring metrics

To directly send metrics to the Alice O2 Monitoring library, the argument `--monitoring` is necessary.

###### Metric: `"card"`

| Value name                | Value | type   |
| ------------------------- | ----- | ------ |
| `"pciAddress"`            | -     | string |
| `"temperature"`           | -     | double |
| `"droppedPackets"`        | -     | int    |
| `"ctpClock"`              | -     | double |
| `"localClock"`            | -     | double |
| `"totalPacketsPerSecond"` | -     | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::ID`       | ID of the card        |
| `tags::Key::Type`     | Type of the card      |

### roc-pkt-monitor
Monitors packet statistics per link and per CRU wrapper. Output may be in an ASCII table (default) or in JSON (`json-out` option)
format.

Parameter information can be extracted from the monitoring table below.

#### Monitoring metrics

To directly send metrics to the Alice O2 Monitoring library, the argument `--monitoring` is necessary.

##### CRORC

###### Metric: `"link"`

| Value name              | Value  | Type     |
| ----------------------- | ------ | -------- |
| `"pciAddress"`          | -      | string   | 
| `"acquisitionRate"`     | -      | int      |
| `"packetsReceived"`     | -      | uint64_t |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::CRORC`    | ID of the CRORC       |
| `tags::Key::ID`       | ID of the link        |
| `tags::Key::Type`     | `tags::Value::CRORC`  |

##### CRU

###### Metric: `"link"`

| Value name       | Value  | Type   |
| ---------------- | ------ | ------ |
| `"pciAddress"`   | -      | string |
| `"accepted"`     | -      | int    |
| `"rejected"`     | -      | int    |
| `"forced"`       | -      | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::CRU`      | ID of the CRU         |
| `tags::Key::ID`       | ID of the link        |
| `tags::Key::Type`     | `tags::Value::CRU`    |

###### `Metric: `"wrapper"`

| Value name                 | Value  | Type   |
| -------------------------- | ------ | ------ |
| `"pciAddress"`             | -      | string |
| `"dropped"`                | -      | int    |
| `"totalPacketsPerSec"`     | -      | int    |
| `"forced"`                 | -      | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::CRU`      | ID of the CRU         |
| `tags::Key::ID`       | ID of the link        |
| `tags::Key::Type`     | `tags::Value::CRU`    |

### roc-reg-[read, read-range, write]
Writes and reads registers to/from a card's BAR. 
By convention, registers are 32-bit unsigned integers.
Note that their addresses are given by byte address, and not as you would index an array of 32-bit integers.

### roc-reg-modify
Modifies certain bits of a card's register through the BAR.

### roc-reset
Resets a card channel

### roc-run-script
*Deprecated, see section "Python interface"*
Run a Python script that can use a simple interface to use the library.

### roc-setup-hugetlbfs
Setup hugetlbfs directories & mounts. If using hugepages, should be run once per boot.

### roc-status
Reports status on the card's global and per-link configuration. Output may be in an ASCII table (default) or in JSON (`--json-out` option) format.

Parameter information can be extracted from the monitoring tables below. Please note that for "UP/DOWN" and "Enabled/Disabled"
states while the monitoring format is an int (0/1), in all other formats a string representation is used.

#### Monitoring status

To directly send metrics from `roc-status` to the Alice O2 Monitoring library, the argument `--monitoring` is necessary. The
metric format for the CRORC and the CRU is different, as different parameters are relevant for each card type.

##### CRORC

###### Metric: `"CRORC"`

| Value name             | Value                    | Type   |
| ---------------------- | ------------------------ | ------ |
| `"pciAddress"`         | -                        | string |
| `"qsfp"`               | 0/1 (Disabled/Enabled)   | int    |
| `"dynamicOffset"`      | 0/1 (Disabled/Enabled)   | int    |
| `"timeFrameDetection"` | 0/1 (Disabled/Enabled)   | int    |
| `"timeFrameLength"`    | -                        | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::ID`       | ID of the card        | 
| `tags::Key::Type`     | `tags::Value::CRORC`  |

###### Metric: `"link"`

| Value name       | Value              | Type   |
| ---------------- | --------------     | ------ |
| `"pciAddress"`   | -                  | string |
| `"status"`       | 0/1 (DOWN/UP)      | int    |
| `"opticalPower"` | -                  | double |
| `"orbitSor"`     | -                  | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::CRORC`    | ID of the CRORC       |
| `tags::Key::ID`       | ID of the link        |
| `tags::Key::Type`     | `tags::Value::CRORC`  |

##### CRU

###### Metric: `"CRU"`

| Value name                  | Value                   | Type   | 
| --------------------------- | ----------------------- | ------ | 
| `"pciAddress"`              | -                       | string |
| `"CRU ID"`                  | Assigned CRU ID         | int    |
| `"clock"`                   | "TTC" or "Local"        | string |
| `"dynamicOffset"`           | 0/1 (Disabled/Enabled)  | int    |
| `"userLogic"`               | 0/1 (Disabled/Enabled)  | int    |
| `"runStats"`                | 0/1 (Disabled/Enabled)  | int    |
| `"commonAndUserLogic"`      | 0/1 (Disabled/Enabled)  | int    |
| `"timeFrameLength"`         | -                       | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::ID`       | ID of the card        |
| `tags::Key::Type`     | `tags::Value::CRU`    |

###### Metric: `"onu"`

| Value name              | Value                          | Type   | 
| ----------------------- | ------------------------------ | ------ | 
| `"onuDownstreamStatus"` | 0/1 (DOWN/UP)                  | int    |
| `"onuUpstreamStatus"`   | 0/1 (DOWN/UP)                  | int    |
| `"onuStickyValue"`      | 8-bit                          | int    |
| `"onuStickyVaulePrev"`  | 8-bit                          | int    |
| `"onuAddress"`          | ONU Address                    | int    |
| `"rx40Locked"`          | 0/1 (False/True)               | int    |
| `"phaseGood"`           | 0/1 (False/True)               | int    |
| `"rxLocked"`            | 0/1 (False/True)               | int    |
| `"operational"`         | 0/1 (False/True)               | int    |
| `"mgtTxReady"`          | 0/1 (False/True)               | int    |
| `"mgtRxReady"`          | 0/1 (False/True)               | int    |
| `"mgtTxPllLocked"`      | 0/1 (False/True)               | int    |
| `"mgtRxPllLocked"`      | 0/1 (False/True)               | int    |
| `"ponQualityStatus"`    | 0/1 (Bad/Good)                 | int    |
| `"ponRxPower"`          | dBm                            | int    |
| `"glitchCounter"`       |                                | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::ID`       | ID of the card        |
| `tags::Key::Type`     | `tags::Value::CRU`    |

###### Metric: `"fec"`

| Value name                   | Value                      | Type   | 
| ---------------------------- | -------------------------- | ------ | 
| `"clearFecCrcErrors"`        | 0/1 (Good/Bad)             | int    |
| `"latchFecCrcErrors"`        | 0/1 (Good/Bad)             | int    |
| `"slowControlFramingLocked"` | 0/1 (Good/Bad)             | int    |
| `"fecSingleErrorCount"`      | 8-bit counter (0x0 = good) | int    |
| `"fecDoubleErrorCount"`      | 8-bit counter (0x0 = good) | int    |
| `"crcErrorCount"`            | 8-bit counter (0x0 = good) | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::ID`       | ID of the card        |
| `tags::Key::Type`     | `tags::Value::CRU`    |


###### Metric: `"link"`

| Value name       | Value                                                             | Type   | 
| ---------------- | ----------------------------------------------------------------- | ------ | 
| `"pciAddress"`   | -                                                                 | string |
| `"gbtMode"`      | "GBT/GBT" or "GBT/WB"                                             | string |
| `"loopback"`     | 0/1 (Enabled/Disabled)                                            | int    |
| `"gbtMux"`       | "DDG", "SWT", "TTC:CTP", "TTC:PATTERN", "TTC:MIDTRG", or "TTCUP"  | string |
| `"datapathMode"` | "PACKET" or "STREAMING"                                           | string |
| `"datapath"`     | 0/1 (Disabled/Enabled)                                            | int    |
| `"rxFreq"`       | -                                                                 | double |
| `"txFreq"`       | -                                                                 | double |
| `"status"`       | 0/1/2 (DOWN/UP/UP was DOWN)                                       | int    |
| `"opticalPower"` | -                                                                 | double |
| `"systemId"`     | 8-bit hex                                                         | string |
| `"feeId"`        | 12-bit hex                                                        | string |
| `"glitchCounter"`       | -                                                          | int    |
| `"fecCounter"`          | -                                                          | int    |
| `"pktProcessed"`        | -                                                          | int    |
| `"pktErrorProtocol"`    | -                                                          | int    |
| `"pktErrorCheck1"`      | -                                                          | int    |
| `"pktErrorCheck2"`      | -                                                          | int    |
| `"pktErrorOversize"`    | -                                                          | int    |
| `"orbitSor"`            | -                                                          | int    |
| `"rdhCorruptedDropped"` | -                                                          | int    |

| Tag key               | Value                 |
| --------------------- | --------------------- |
| `tags::Key::SerialId` | Serial ID of the card |
| `tags::Key::Endpoint` | Endpoint of the card  |
| `tags::Key::CRU`      | ID of the CRU         |
| `tags::Key::ID`       | ID of the link        |
| `tags::Key::Type`     | `tags::Value::CRU`    |


NB: For link 15 (User Logic), when enabled, the list of values exported is a subset of the metrics above: `"orbitSor"`.

Logging
-------------------
Logging is achieved through the use of the [InfoLogger](https://github.com/AliceO2Group/InfoLogger) library.

Error codes in the range 4000-4999 are assigned to ReadoutCard. These are further partitioned according to components:

### General
| 4000 - 4099 | Full Range |
| ----------- | ---------- |
| 4000 - 4010 | Internal logger |

### PDA
| 4100 - 4199 | Full Range |
| ----------- | ---------- |

### DMA
| 4200 - 4399 | Full Range |
| ----------- | ---------- |
| 4200 - 4239 | General DMA |
| 4250 - 4299 | CRU DMA |
| 4300 - 4349 | CRORC DMA |

### Card Configuration
| 4600 - 4699 | Full Range |
| ----------- | ---------- |
| 4600 - 4649 | CRU |
| 4650 - 4699 | CRORC |

### Cleanup
| 4700 - 4799 | Full Range |
| ----------- | ---------- |

### Reports
| 4800 - 4899 | Full Range   |
| ----------- | ------------ |
| 4800 - 4804 | CTP emulator |
| 4805        | roc status   |

### Unassigned
| Range |
| ----- |
| 4350 - 4599 |
| 4900 - 4999 |


Exceptions
-------------------
The module makes use of exceptions. Nearly all of these are derived from `boost::exception`.
They are defined in the header 'ReadoutCard/Exception.h'. 
These exceptions may contain extensive information about the cause of the issue in the form of `boost::error_info` 
structs which can aid in debugging. 
To generate a diagnostic report, you may use `boost::diagnostic_information(exception)`.      

Python interface
-------------------
If the library is compiled with Boost Python available, the shared object will be usable as a Python library.
It is currently only able to read and write registers.
Example usage:
~~~
import libReadoutCard
# To open a BAR channel, we can use the card's PCI address or serial number
# Here we open channel number 0
bar = libReadoutCard.BarChannel("42:0.0", 0) # PCI address
bar = libReadoutCard.BarChannel("12345", 0) # Serial number

# Read register at index 0
bar.register_read(0)
# Write 123 to register at index 0
bar.register_write(0, 123)
# Modify bits 3-5 to at index 0 to 0x101
bar.register_modify(0, 3, 3, 0x101)

# Print doc strings for more information
print bar.__init__.__doc__
print bar.register_read.__doc__
print bar.register_write.__doc__
print bar.register_modify.__doc__
~~~
Note: depending on your environment, you may have to be in the same directory as the libReadoutCard.so file to import 
it.
You can also set the PYTHONPATH environment variable to the directory containing the libReadoutCard.so file.

Installation
===================
Install the dependencies below and follow the instructions for building the FLP prototype.

Alternatively, you can install the [FLP Suite](https://alice-o2-project.web.cern.ch/flp-suite) to completely set up the system.

Dependencies
-------------------
### Compatibility

In order to use a CRU/CRORC the package versions have to adhere to the following table.

| ReadoutCard | CRU firmware    | CRORC firmware | PDA Driver  | PDA Library  |
| ----------- | --------------- | -------------- | ----------- | ------------ |
| v0.10.*     | v3.0.0/v3.1.0   | -              | v1.0.3+     | v12.0.0      |
| v0.11.*     | v3.0.0/v3.1.0   | -              | v1.0.4+     | v12.0.0      | 
| v0.12.*     | v3.2.0/v3.3.0   | -              | v1.0.4+     | v12.0.0      | 
| v0.13.*     | v3.2.0/v3.3.0   | v2.4.0         | v1.0.4+     | v12.0.0      | 
| v0.14.*     | v3.2.0/v3.3.0   | v2.4.0         | v1.0.4+     | v12.0.0      | 
| v0.14.5     | v3.4.0          | v2.4.0         | v1.0.4+     | v12.0.0      |
| v0.14.5     | v3.5.0          | v2.4.0         | v1.0.4+     | v12.0.0      |
| v0.15.0     | v3.5.1          | v2.4.0         | v1.0.4+     | v12.0.0      |
| v0.16.0     | v3.5.2          | v2.4.0         | v1.0.4+     | v12.0.0      |
| v0.19.2     | v3.5.2          | v2.4.1         | v1.0.4+     | v12.0.0      |
| v0.21.1     | v3.6.1          | v2.6.1         | v1.0.4+     | v12.0.0      |
| v0.22.0     | v3.7.0/v3.8.0   | v2.6.1         | v1.0.4+     | v12.0.0      |
| v0.24.0     | v3.7.0/v3.8.0   | v2.7.0         | v1.1.0+     | v12.0.0      |
| v0.25.1     | v3.9.0/v3.9.1   | v2.7.0         | v1.1.0+     | v12.0.0      |
| v0.26.0     | v3.9.1.         | v2.7.0         | v1.1.0+     | v12.0.0      |
| v0.27.0     | v3.9.1/v3.10.0  | v2.7.0         | v1.1.0+     | v12.0.0      |
| v0.32.1     | v3.9.1/v3.10.0  | v2.7.0/v2.8.0  | v1.1.0+     | v12.0.0      |
| v0.32.2     | v3.9.1-v3.12.0  | v2.7.0-v2.8.1  | v1.1.0+     | v12.0.0      |
| v0.34.0     | v3.13.0         | v2.7.0-v2.8.1  | v1.1.0+     | v12.0.0      |
| v0.35.0     | v3.13.0         | v2.9.0-v2.9.1  | v1.1.0+     | v12.0.0      |
| v0.36.0     | v3.13.0/v3.14.0 | v2.9.0-v2.9.1  | v1.1.0+     | v12.0.0      |
| v0.41.0     | v3.13.0/v3.17.1 | v2.9.0-v2.11.0 | v1.1.0+     | v12.0.0      |

The _PDA Driver_ entry refers to the `pda-kadapter-dkms-*.rpm` package which is availabe through the [o2-daq-yum](http://alice-daq-yum-o2.web.cern.ch/alice-daq-yum-o2/cc7_64/) repo as an RPM.

The _PDA Library_ entry refers to the `alisw-PDA*.rpm` package which is pulled as a dependency of the ReadoutCard rpm.

Both _PDA_ packages can also be installed from source as described on the next section.

For the _CRU firmware_ see the [gitlab](https://gitlab.cern.ch/alice-cru/cru-fw) repo.

Note: The CRU firmware compatibility table has lower precedence to an (optionally present) firmware compatibility json file, which
is always searched for in `/etc/o2.d/readoutcard/o2-roc-fw-list.json`. This is a flat json map, as seen in the example file
[o2-roc-fw-list.json](o2-roc-fw-list.json).

### PDA
The module depends on the PDA (Portable Driver Architecture) library and driver.

For runtime environment, the pda-dkms-adapter RPM provides the kernel module.
It is installed by the FLP suite setup procedure.
If needed, this RPM can be removed/reinstalled. It is available from the usual O2 repositories.

In development mode, the PDA library is built by aliBuild, but the kernel module is still needed in case of accessing hardware.
The kernel module can be installed with the RPM described above, or manually with: 

1. Install dependency packages
  ~~~
  yum install kernel-devel pciutils-devel kmod-devel libtool
  ~~~

2. Download PDA
  ~~~
  git clone https://github.com/AliceO2Group/pda.git
  cd pda
  ~~~

3. Compile
  ~~~
  ./configure --debug=false --numa=true --modprobe=true
  make install #installs the pda library
  cd patches/linux_uio
  make install #installs the pda driver
  ~~~
  
4. Optionally, insert kernel module. If the utilities are run as root, PDA will do this automatically.
  ~~~
  modprobe uio_pci_dma
  ~~~

If PDA is not detected on the system, only a dummy implementation of the ReadoutCard interface will be compiled.


### Hugepages
At some point, we should probably use kernel boot parameters to allocate hugepages, or use some boot-time script, but 
until then, we must initialize and allocate manually.

Either use the script `roc-setup-hugetlbfs.sh` (located in the src directory), or do manually:

1. Install hugetlbfs (will already be installed on most systems)
  ~~~
  yum install libhugetlbfs libhugetlbfs-utils
  ~~~
  
2. Set up filesystem mounts
  ~~~
  hugeadm --create-global-mounts
  ~~~

3. Allocate hugepages
  ~~~
  # 2 MiB hugepages
  echo [number] > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
  # 1 GiB
  echo [number] > /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
  ~~~
  Where [number] is enough to cover your DMA buffer needs.

4. Check to see if they're actually available
  ~~~
  hugeadm --pool-list
  ~~~

Note that after every reboot it is necessary to run the `roc-setup-hugetlbfs.sh` script again or repeat the previous manual steps.


Configuration
-------------------
### IOMMU
To enable the IOMMU, add `iommu=on` to the kernel boot parameters.

### memlimit
DMA buffer registration involves a system call called mlock(2). This locks memory areas in the RAM so that they don't get paged
to swap. Linux users have to abide to a global limit, which can be seen by running `ulimit -l`.

Lift that limit for the pda group by adding the following in `/etc/security/limits.conf`:

~~~
@pda hard memlock unlimited
@pda soft memlock unlimited
~~~

### Permissions
The library must be run either by root users, or users part of the group 'pda'.
The PDA kernel module must be inserted as root in any case.


Implementation notes
===================
Channel classes
-------------------
The `DmaChannelInterface` is implemented using multiple classes.
`DmaChannelBase` takes care of locking and provides default implementations for utility methods.
`DmaChannelPdaBase` uses PDA to take care of memory mapping, registering the DMA buffer with the IOMMU, 
creating scatter-gather lists and PDA related initialization.
Finally, `CrorcDmaChannel` and `CruDmaChannel` take care of device-specific implementation details for the C-RORC and
CRU respectively.

Enums
-------------------
Enums are surrounded by a struct, so we can group both the enum values themselves and any accompanying functions.
It also allows us to use the type of the struct as a template parameter.

Volatile variables
-------------------
Throughout the library, the variables which (may) refer to memory which the card can write to are declared as volatile. 
This is to indicate to the compiler that the values of these variables may change at any time, completely outside of the
control of the process. This means the compiler will avoid certain optimizations that may lead to unexpected behaviour. 

Shared memory usage
-------------------
Shared memory is used in several places:
* C-RORC's FIFO (card updates status of DMA transfers in here)
* DMA buffers (as destination for DMA transfers)

Scatter-gather lists
-------------------
Scatter-gather lists (SGLs) contain a sequence of memory regions that the card's DMA engine can use.
The granularity of the regions is in pages. Without an SGL, the DMA buffer would have to be a contiguous piece of 
physical memory, which may be very difficult to allocate. With an SGL, we can use pages scattered over physical memory.
The regions can also presented in userspace as contiguous memory, thanks to the magic of the MMU.   


Known issues
===================
C-RORC concurrent channels
-------------------
On certain machines, initializing multiple C-RORC channels concurrently has led to hard lockups.
The cause is unknown, but adding acpi=off to the Linux boot options fixed the issue.
The issue has occurred on Dell R720 servers.


Concurrency
===================
Parallel register access to a CRU through ReadoutCard (BAR2): summary of a measurement study.

CRU b0:00.0, FW v3.17.0, Xeon Silver 4108, PCIe reads through the mmap'd BAR (`PdaBar`, no lock).

**Correctness.** No wrong, torn or foreign value in about 10^9 reads and 3x10^7 writes from up to 16 threads or 2 processes. Plain reads and writes need no lock.
One known limitation: read-modify-write (`modifyRegister`) is not atomic, two threads changing different bits of one register at the same moment lost 42-52 % of the updates (0 with a mutex). Not an issue in operation, since only one entity controls the card at a time and higher-level locks keep configuration away from readout start.

Performance
-------------------
| Access pattern | Threads | Aggregate | Latency per access p50 / p99 |
|---|---|---|---|
| Read, one thread | 1 | 1.17 Macc/s | 0.83 us / 0.86 us |
| Read, same register or same link | 2 .. 16 | 1.27 Macc/s (flat) | 1.5 us .. 10 us / 1.6 .. 39 us |
| Read, different registers inside one link | 4 | 2.3 Macc/s | 1.5 us / 5.1 us |
| Read, different links (or other BAR2 regions) | 2 / 4 / 8 / 12 | 2.1 / 4.6 / 6.1 / 6.1 Macc/s | 0.86 / 0.84 / 1.26 / 1.87 us; p99 0.9 .. 2.0 us |
| Read, two processes on disjoint links | 2 x 4 | 6.1 Macc/s | same as threads |
| Read, global mutex around each access | 2 .. 16 | 0.57 - 0.69 Macc/s | 0.9 .. 10 us / 27 .. 150 us |
| Read, per-link mutex, 8 links | 8 | 6.0 Macc/s | 1.26 us / 1.45 us |
| Write (posted), one thread | 1 | up to 2.7 M writes/s | 26 ns / 38 ns (CPU cost) |
| Read right after a write to the same register | 1 | | 0.93 us / 1.0 us |
| Write becomes visible to a read started on another core | 1 reader | | about 0.45 us after the store is issued (bracket: at most 1.3 us p50, 1.8 us p99) |
| Read of other registers while one thread writes flat-out | 4 readers | 0.93 Macc/s (readers only) | 4.4 us / 4.4 us (5x slower) |

Behaviour in one paragraph
-------------------
A BAR read stalls the CPU for about 0.83 us. The card overlaps reads to different link blocks (up to about 5x, ceiling 6.1 Macc/s = 164 ns per read, reached with about 8 threads),
partly overlaps different registers of one link (about 2x) and does not overlap reads of the same register (1x, latency grows linearly with the number of threads).
A global mutex is worse than no parallelism (0.6 vs 1.17 Macc/s, p99 up to 150 us); per-link locking keeps the full 5x. Writes are posted and cheap (tens of ns),
but a flat-out write stream or many busy-pollers share the PCIe link and slow everyone's reads (5x for the write stream). Latency outliers of 0.5-3 ms
(about 1 in 10^7 samples) appear in every configuration, including one thread; they are system noise, not locking.

Recommendation
-------------------
Lock per link around whole SWT/SCA/IC sequences, nothing around single register accesses, and pause in polling loops. (Read-modify-write on shared control registers is not atomic, but operation never has two controllers at once.)
Not tested: the firmware-triggering SC write path (SWT_WR, SCA, IC).
