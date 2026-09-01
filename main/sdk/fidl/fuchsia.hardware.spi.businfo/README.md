<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.spi.businfo

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




## **ENUMS**

### SpiClockPhase [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SpiClockPhase data-text="SpiClockPhase"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.spi.businfo/businfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi.businfo/businfo.fidl;l=8)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SpiClockPhase.CLOCK_PHASE_FIRST">
<td><h3 id="SpiClockPhase.CLOCK_PHASE_FIRST" class="add-link hide-from-toc">CLOCK_PHASE_FIRST</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="SpiClockPhase.CLOCK_PHASE_SECOND">
<td><h3 id="SpiClockPhase.CLOCK_PHASE_SECOND" class="add-link hide-from-toc">CLOCK_PHASE_SECOND</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### SpiBusMetadata  {#SpiBusMetadata data-text="SpiBusMetadata"}


*Defined in [fuchsia.hardware.spi.businfo/businfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi.businfo/businfo.fidl;l=45)*
<p>Passed to the spi driver in platform device metadata.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiBusMetadata.channels">
<td><h3 id="SpiBusMetadata.channels" class="add-link hide-from-toc">1</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SpiChannel'>SpiChannel</a>&gt;:32</code>
            </td>
            <td></td>
        </tr>
        <tr id="SpiBusMetadata.bus_id">
<td><h3 id="SpiBusMetadata.bus_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the bus that these devices are on. Set as a bind property on the
nodes added by the SPI core driver.</p>
</td>
        </tr>
</table>

### SpiChannel  {#SpiChannel data-text="SpiChannel"}


*Defined in [fuchsia.hardware.spi.businfo/businfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi.businfo/businfo.fidl;l=14)*
<p>Represents a single device on a SPI bus.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SpiChannel.cs">
<td><h3 id="SpiChannel.cs" class="add-link hide-from-toc">1</h3></td>
            <td><code>cs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Chip select number for the device.</p>
</td>
        </tr>
        <tr id="SpiChannel.vid">
<td><h3 id="SpiChannel.vid" class="add-link hide-from-toc">2</h3></td>
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="SpiChannel.pid">
<td><h3 id="SpiChannel.pid" class="add-link hide-from-toc">3</h3></td>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Product ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="SpiChannel.did">
<td><h3 id="SpiChannel.did" class="add-link hide-from-toc">4</h3></td>
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="SpiChannel.cs_polarity_high">
<td><h3 id="SpiChannel.cs_polarity_high" class="add-link hide-from-toc">5</h3></td>
            <td><code>cs_polarity_high</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Chip select polarity: true == high, false == low.</p>
</td>
        </tr>
        <tr id="SpiChannel.word_length_bits">
<td><h3 id="SpiChannel.word_length_bits" class="add-link hide-from-toc">6</h3></td>
            <td><code>word_length_bits</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Size in bits of a single word on the SPI bus.</p>
</td>
        </tr>
        <tr id="SpiChannel.is_bus_controller">
<td><h3 id="SpiChannel.is_bus_controller" class="add-link hide-from-toc">7</h3></td>
            <td><code>is_bus_controller</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Are we in charge of the bus?</p>
</td>
        </tr>
        <tr id="SpiChannel.clock_polarity_high">
<td><h3 id="SpiChannel.clock_polarity_high" class="add-link hide-from-toc">8</h3></td>
            <td><code>clock_polarity_high</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Clock polarity. true == high, false == low.</p>
</td>
        </tr>
        <tr id="SpiChannel.clock_phase">
<td><h3 id="SpiChannel.clock_phase" class="add-link hide-from-toc">9</h3></td>
            <td><code>clock_phase</code></td>
            <td>
                <code><a class='link' href='#SpiClockPhase'>SpiClockPhase</a></code>
            </td>
            <td><p>Clock phase.</p>
</td>
        </tr>
        <tr id="SpiChannel.max_frequency_hz">
<td><h3 id="SpiChannel.max_frequency_hz" class="add-link hide-from-toc">10</h3></td>
            <td><code>max_frequency_hz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum bus frequency in Hz.</p>
</td>
        </tr>
        <tr id="SpiChannel.global_id">
<td><h3 id="SpiChannel.global_id" class="add-link hide-from-toc">11</h3></td>
            <td><code>global_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Unique identifier for the SPI channel.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_SPI_CHANNEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.spi.businfo/businfo.fidl;l=7">MAX_SPI_CHANNEL</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
