<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.legacy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 17</span></div>



## **STRUCTS**

### BindInstruction  {#BindInstruction data-text="BindInstruction"}
*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=25)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BindInstruction.op">
            <td><code>op</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes the operation and execution conditions</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BindInstruction.arg">
            <td><code>arg</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes the arguments</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BindInstruction.debug">
            <td><code>debug</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bitfield that encodes debugging information</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceProperty  {#DeviceProperty data-text="DeviceProperty"}
*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=35)*
<p>This has the same structure as zx_device_prop_t.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceProperty.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceProperty.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DevicePropertyList  {#DevicePropertyList data-text="DevicePropertyList"}
*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=53)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DevicePropertyList.props">
            <td><code>props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceProperty'>DeviceProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DevicePropertyList.str_props">
            <td><code>str_props</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceStrProperty'>DeviceStrProperty</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceStrProperty  {#DeviceStrProperty data-text="DeviceStrProperty"}
*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=48)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DeviceStrProperty.key">
            <td><code>key</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DeviceStrProperty.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#PropertyValue'>PropertyValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### CompositeFragmentInfo  {#CompositeFragmentInfo data-text="CompositeFragmentInfo"}


*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=90)*
<p>Information for a composite node's fragment in DFv1.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeFragmentInfo.name">
<td><h3 id="CompositeFragmentInfo.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="CompositeFragmentInfo.bind_rules">
<td><h3 id="CompositeFragmentInfo.bind_rules" class="add-link hide-from-toc">2</h3></td>
            <td><code>bind_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BindInstruction'>BindInstruction</a>&gt;[256]</code>
            </td>
            <td></td>
        </tr>
</table>

### CompositeInfo  {#CompositeInfo data-text="CompositeInfo"}


*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=96)*
<p>Information for a legacy composite in DFv1.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeInfo.name">
<td><h3 id="CompositeInfo.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the composite node.</p>
</td>
        </tr>
        <tr id="CompositeInfo.fragments">
<td><h3 id="CompositeInfo.fragments" class="add-link hide-from-toc">2</h3></td>
            <td><code>fragments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CompositeFragmentInfo'>CompositeFragmentInfo</a>&gt;</code>
            </td>
            <td><p>A list of composite fragment information.</p>
</td>
        </tr>
        <tr id="CompositeInfo.properties">
<td><h3 id="CompositeInfo.properties" class="add-link hide-from-toc">3</h3></td>
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#NodeProperty'>NodeProperty</a>&gt;[64]</code>
            </td>
            <td><p>The node properties in the composite node.</p>
</td>
        </tr>
        <tr id="CompositeInfo.matched_driver">
<td><h3 id="CompositeInfo.matched_driver" class="add-link hide-from-toc">4</h3></td>
            <td><code>matched_driver</code></td>
            <td>
                <code><a class='link' href='../fuchsia.driver.framework/'>fuchsia.driver.framework</a>/<a class='link' href='../fuchsia.driver.framework/#DriverInfo'>DriverInfo</a></code>
            </td>
            <td><p>Information about the driver matched to the legacy composite node.</p>
</td>
        </tr>
        <tr id="CompositeInfo.primary_fragment_index">
<td><h3 id="CompositeInfo.primary_fragment_index" class="add-link hide-from-toc">5</h3></td>
            <td><code>primary_fragment_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>This is the primary fragment. If it is unavailable the first fragment at index 0
is the primary fragment.</p>
</td>
        </tr>
</table>

### CompositeParent  {#CompositeParent data-text="CompositeParent"}


*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=116)*
<p>A parent to a composite that is defined by a legacy composite.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeParent.composite">
<td><h3 id="CompositeParent.composite" class="add-link hide-from-toc">1</h3></td>
            <td><code>composite</code></td>
            <td>
                <code><a class='link' href='#CompositeInfo'>CompositeInfo</a></code>
            </td>
            <td><p>Information about the legacy composite node that this is a parent of.</p>
</td>
        </tr>
        <tr id="CompositeParent.index">
<td><h3 id="CompositeParent.index" class="add-link hide-from-toc">2</h3></td>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of this parent in the fragments.</p>
</td>
        </tr>
</table>


## **UNIONS**

### PropertyValue [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PropertyValue data-text="PropertyValue"}
*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=41)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PropertyValue.int_value">
<td><h3 id="PropertyValue.int_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="PropertyValue.str_value">
<td><h3 id="PropertyValue.str_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>str_value</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr>
        <tr id="PropertyValue.bool_value">
<td><h3 id="PropertyValue.bool_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>bool_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="PropertyValue.enum_value">
<td><h3 id="PropertyValue.enum_value" class="add-link hide-from-toc">4</h3></td>
            <td><code>enum_value</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### DeviceFlags [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceFlags data-text="DeviceFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.legacy/legacy_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=58)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceFlags.IMMORTAL">
<td><h3 id="DeviceFlags.IMMORTAL" class="add-link hide-from-toc">IMMORTAL</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="DeviceFlags.MUST_ISOLATE">
<td><h3 id="DeviceFlags.MUST_ISOLATE" class="add-link hide-from-toc">MUST_ISOLATE</h3></td>
            <td>2</td>
            <td><p>This device requires that children are created in a
new driver_host attached to a proxy device</p>
</td>
        </tr>
        <tr id="DeviceFlags.BOUND">
<td><h3 id="DeviceFlags.BOUND" class="add-link hide-from-toc">BOUND</h3></td>
            <td>8</td>
            <td><p>This device is bound and not eligible for binding
again until unbound.  Not allowed on ALLOW_MULTI_COMPOSITE ctx.</p>
</td>
        </tr>
        <tr id="DeviceFlags.DEAD">
<td><h3 id="DeviceFlags.DEAD" class="add-link hide-from-toc">DEAD</h3></td>
            <td>16</td>
            <td><p>Device has been remove()'d</p>
</td>
        </tr>
        <tr id="DeviceFlags.ALLOW_MULTI_COMPOSITE">
<td><h3 id="DeviceFlags.ALLOW_MULTI_COMPOSITE" class="add-link hide-from-toc">ALLOW_MULTI_COMPOSITE</h3></td>
            <td>32</td>
            <td><p>This device is a fragment of a composite device and
can be part of multiple composite devices.</p>
</td>
        </tr>
        <tr id="DeviceFlags.PROXY">
<td><h3 id="DeviceFlags.PROXY" class="add-link hide-from-toc">PROXY</h3></td>
            <td>64</td>
            <td><p>Device is a proxy -- its &quot;parent&quot; is the device it's
a proxy to.</p>
</td>
        </tr>
        <tr id="DeviceFlags.INVISIBLE">
<td><h3 id="DeviceFlags.INVISIBLE" class="add-link hide-from-toc">INVISIBLE</h3></td>
            <td>128</td>
            <td><p>Device is not visible in devfs or bindable.
Devices may be created in this state, but may not
return to this state once made visible.</p>
</td>
        </tr>
        <tr id="DeviceFlags.SKIP_AUTOBIND">
<td><h3 id="DeviceFlags.SKIP_AUTOBIND" class="add-link hide-from-toc">SKIP_AUTOBIND</h3></td>
            <td>256</td>
            <td><p>Device should not go through auto-bind process.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BIND_RULES_INSTRUCTIONS_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=14">BIND_RULES_INSTRUCTIONS_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="DEVICE_PATH_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=11">DEVICE_PATH_MAX</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of bytes in a path</p>
</td>
        </tr>
        <tr id="PROPERTIES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=17">PROPERTIES_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of properties that can be attached to a device</p>
</td>
        </tr>
        <tr id="STR_LENGTH_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=23">STR_LENGTH_MAX</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a string property key and value.</p>
</td>
        </tr>
        <tr id="STR_PROPERTIES_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.legacy/legacy_types.fidl;l=20">STR_PROPERTIES_MAX</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of string properties that can be attached to a device</p>
</td>
        </tr>
</table>
