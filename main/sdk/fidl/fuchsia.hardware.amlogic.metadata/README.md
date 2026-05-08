<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.amlogic.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### OperatingPoint  {#OperatingPoint data-text="OperatingPoint"}
*Defined in [fuchsia.hardware.amlogic.metadata/cpu.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/cpu.fidl;l=24)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OperatingPoint.freq_hz">
            <td><code>freq_hz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="OperatingPoint.volt_uv">
            <td><code>volt_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="OperatingPoint.pd_id">
            <td><code>pd_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Performance domain ID.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PerformanceDomain  {#PerformanceDomain data-text="PerformanceDomain"}
*Defined in [fuchsia.hardware.amlogic.metadata/cpu.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/cpu.fidl;l=8)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PerformanceDomain.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A unique identifier that maps this performance domain to its
operating points.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PerformanceDomain.core_count">
            <td><code>core_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of logical processors in this performance domain.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PerformanceDomain.relative_performance">
            <td><code>relative_performance</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>An integer in the range [0-255] that defines the relative performance
of this domain compared to others in the system.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PerformanceDomain.name">
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>A friendly name for this performance domain.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SpiConfig  {#SpiConfig data-text="SpiConfig"}
*Defined in [fuchsia.hardware.amlogic.metadata/spi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/spi.fidl;l=11)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SpiConfig.bus_id">
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SpiConfig.cs">
            <td><code>cs</code></td>
            <td>
                <code>vector&lt;uint32&gt;:4</code>
            </td>
            <td><p>The index of the GPIO to use for each SPI device. GPIOs are expected to be fragments named
&quot;gpio-cs-n&quot;, where n is the valued stored in <code>cs</code>.
Alternatively, entries may be set to <code>CS_CLIENT_MANAGED</code> to indicate that the client driver
will manage the cs GPIO for this chip (or that cs isn't needed).</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SpiConfig.clock_divider_register_value">
            <td><code>clock_divider_register_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The clock divider register value (NOT the actual clock divider) to use for SCLK.
If <code>use_enhanced_clock_mode</code> is true:
- <code>clock_divider_register_value</code> is written to ENHANCE_CNTL, and must be in [0, 255].
- The bus clock frequency is: core clock / (2 &#42; (<code>clock_divider_register_value</code> + 1))
If <code>use_enhanced_clock_mode</code> is false:
- <code>clock_divider_register_value</code> is written to CONREG, and must be in [0, 7].
- The bus clock frequency is: core clock / (2 ^ (<code>clock_divider_register_value</code> + 2))</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SpiConfig.use_enhanced_clock_mode">
            <td><code>use_enhanced_clock_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the SPI driver uses the enhanced clock mode instead of the regular clock mode.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SpiConfig.client_reverses_dma_transfers">
            <td><code>client_reverses_dma_transfers</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the client is responsible for reversing the endianness of transfers when using DMA.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SpiConfig.delay_control">
            <td><code>delay_control</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The value to use for the dlyctl field in TESTREG. The default value should work for
low-speed peripherals.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### VoltageTableEntry  {#VoltageTableEntry data-text="VoltageTableEntry"}
*Defined in [fuchsia.hardware.amlogic.metadata/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/power.fidl;l=8)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="VoltageTableEntry.microvolt">
            <td><code>microvolt</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="VoltageTableEntry.duty_cycle">
            <td><code>duty_cycle</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### AmlI2cDelayValues  {#AmlI2cDelayValues data-text="AmlI2cDelayValues"}


*Defined in [fuchsia.hardware.amlogic.metadata/i2c.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/i2c.fidl;l=9)*
<p>One struct must be present for each bus managed by this driver.
Default register values are preserved if delay values are not set.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AmlI2cDelayValues.quarter_clock_delay">
<td><h3 id="AmlI2cDelayValues.quarter_clock_delay" class="add-link hide-from-toc">1</h3></td>
            <td><code>quarter_clock_delay</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="AmlI2cDelayValues.clock_low_delay">
<td><h3 id="AmlI2cDelayValues.clock_low_delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>clock_low_delay</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>

### CpuMetadata  {#CpuMetadata data-text="CpuMetadata"}


*Defined in [fuchsia.hardware.amlogic.metadata/cpu.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/cpu.fidl;l=34)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CpuMetadata.performance_domains">
<td><h3 id="CpuMetadata.performance_domains" class="add-link hide-from-toc">1</h3></td>
            <td><code>performance_domains</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PerformanceDomain'>PerformanceDomain</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="CpuMetadata.operating_points">
<td><h3 id="CpuMetadata.operating_points" class="add-link hide-from-toc">2</h3></td>
            <td><code>operating_points</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OperatingPoint'>OperatingPoint</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerMetadata  {#PowerMetadata data-text="PowerMetadata"}


*Defined in [fuchsia.hardware.amlogic.metadata/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/power.fidl;l=14)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerMetadata.voltage_table">
<td><h3 id="PowerMetadata.voltage_table" class="add-link hide-from-toc">1</h3></td>
            <td><code>voltage_table</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VoltageTableEntry'>VoltageTableEntry</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerMetadata.voltage_pwm_period">
<td><h3 id="PowerMetadata.voltage_pwm_period" class="add-link hide-from-toc">2</h3></td>
            <td><code>voltage_pwm_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CS_CLIENT_MANAGED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/spi.fidl;l=6">CS_CLIENT_MANAGED</a></td>
                <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_DELAY_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/spi.fidl;l=7">DEFAULT_DELAY_CONTROL</a></td>
                <td>
                    <code>21</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_CS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/spi.fidl;l=8">MAX_CS_COUNT</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PERFORMANCE_DOMAIN_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.amlogic.metadata/cpu.fidl;l=6">MAX_PERFORMANCE_DOMAIN_NAME_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
