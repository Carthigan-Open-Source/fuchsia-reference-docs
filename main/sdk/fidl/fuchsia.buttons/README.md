<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.buttons

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>





## **TABLES**

### AdcButtonConfig  {#AdcButtonConfig data-text="AdcButtonConfig"}


*Defined in [fuchsia.buttons/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/metadata.fidl;l=10)*
<p>Analog-to-Digital Converter Buttons</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdcButtonConfig.channel_idx">
<td><h3 id="AdcButtonConfig.channel_idx" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ADC Channel Index to read button value on.</p>
</td>
        </tr>
        <tr id="AdcButtonConfig.release_threshold">
<td><h3 id="AdcButtonConfig.release_threshold" class="add-link hide-from-toc">2</h3></td>
            <td><code>release_threshold</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If press_threshold &lt;= value &lt;= release_threshold, button is pressed. Otherwise, not pressed.</p>
</td>
        </tr>
        <tr id="AdcButtonConfig.press_threshold">
<td><h3 id="AdcButtonConfig.press_threshold" class="add-link hide-from-toc">3</h3></td>
            <td><code>press_threshold</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>

### Button  {#Button data-text="Button"}


*Defined in [fuchsia.buttons/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/metadata.fidl;l=24)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Button.types">
<td><h3 id="Button.types" class="add-link hide-from-toc">1</h3></td>
            <td><code>types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#ConsumerControlButton'>ConsumerControlButton</a>&gt;</code>
            </td>
            <td><p>Button Types. A single button may affect multiple things and thus have multiple
functionalities. For example, a privacy switch that mutes both the camera and mic may map to
the combination of fuchsia.input.report.ConsumerControlButton.MIC_MUTE and CAMERA_DISABLE.</p>
</td>
        </tr>
        <tr id="Button.button_config">
<td><h3 id="Button.button_config" class="add-link hide-from-toc">2</h3></td>
            <td><code>button_config</code></td>
            <td>
                <code><a class='link' href='#ButtonConfig'>ButtonConfig</a></code>
            </td>
            <td><p>Button Config.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.buttons/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/metadata.fidl;l=34)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.polling_rate_usec">
<td><h3 id="Metadata.polling_rate_usec" class="add-link hide-from-toc">1</h3></td>
            <td><code>polling_rate_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Polling Rate in usec if exists.</p>
</td>
        </tr>
        <tr id="Metadata.buttons">
<td><h3 id="Metadata.buttons" class="add-link hide-from-toc">2</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Button'>Button</a>&gt;</code>
            </td>
            <td><p>Buttons.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ButtonConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ButtonConfig data-text="ButtonConfig"}
*Defined in [fuchsia.buttons/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/metadata.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ButtonConfig.adc">
<td><h3 id="ButtonConfig.adc" class="add-link hide-from-toc">1</h3></td>
            <td><code>adc</code></td>
            <td>
                <code><a class='link' href='#AdcButtonConfig'>AdcButtonConfig</a></code>
            </td>
            <td><p>ADC Buttons.</p>
</td>
        </tr>
</table>



