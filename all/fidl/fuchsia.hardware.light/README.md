[TOC]

# fuchsia.hardware.light


## **PROTOCOLS**

## Light {#Light}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#33)*


### GetName {#GetName}

<p>Returns a board specific name for the light.
For example, &quot;mute&quot; for a microphone mute indicator light, &quot;bluetooth&quot; for
Bluetooth pairing light, etc.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]?</code>
            </td>
        </tr></table>

### GetCount {#GetCount}

<p>Returns the total number of physical lights.
This will typically be 1 for a simple LED, but may be greater than one for an array of LEDs
or a more complicated lighting device.
The multiple lights are addressed using &quot;index&quot; parameter in the calls below.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### HasCapability {#HasCapability}

<p>Returns true if the light with given index</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>has</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetSimpleValue {#GetSimpleValue}

<p>Returns the current value (zero or non-zero for simple lights, or 0 - 255 for lights
that support brightness). Returns error for RGB lights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### SetSimpleValue {#SetSimpleValue}

<p>Sets the current value (zero or non-zero for simple lights, or 0 - 255 for lights
that support brightness). Returns error for RGB lights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetRgbValue {#GetRgbValue}

<p>Returns the current RGB value for the light. Returns error for non-RGB lights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Rgb'>Rgb</a></code>
            </td>
        </tr></table>

### SetRgbValue {#SetRgbValue}

<p>Sets the current RGB value for the light. Returns error for non-RGB lights.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Rgb'>Rgb</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetGroupInfo {#GetGroupInfo}

<p>Returns group info for the light group.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#GroupInfo'>GroupInfo</a>?</code>
            </td>
        </tr></table>

### GetGroupCurrentSimpleValue {#GetGroupCurrentSimpleValue}

<p>Returns an array of the current values (bool for on/off).
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'SIMPLE' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;bool&gt;?</code>
            </td>
        </tr></table>

### SetGroupSimpleValue {#SetGroupSimpleValue}

<p>Sets the current values (bool for on/off) through the values array.
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'SIMPLE' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;bool&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetGroupCurrentBrightnessValue {#GetGroupCurrentBrightnessValue}

<p>Returns an array of the current values (0 - 255).
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'BRIGHTNESS' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
        </tr></table>

### SetGroupBrightnessValue {#SetGroupBrightnessValue}

<p>Sets the current values (0 - 255) through the values array.
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'BRIGHTNESS' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetGroupCurrentRgbValue {#GetGroupCurrentRgbValue}

<p>Returns an array of the current RGB values for the light group.
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'RGB' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rgb'>Rgb</a>&gt;?</code>
            </td>
        </tr></table>

### SetGroupRgbValue {#SetGroupRgbValue}

<p>Sets the current RGB value for the light group.
If group_id is invalid, ZX_ERR_INVALID_ARGS will be returned.
If the capability 'RGB' is not supported by this group, returns ZX_ERR_NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rgb'>Rgb</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Rgb {#Rgb}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>red</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>green</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>blue</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GroupInfo {#GroupInfo}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Capability {#Capability}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>BRIGHTNESS</code></td>
            <td><code>0</code></td>
            <td><p>This capability indicates that the light supports setting brightness to a uint8_t value.
If this capability is not supported, the light only supports off and on state.</p>
</td>
        </tr><tr>
            <td><code>RGB</code></td>
            <td><code>1</code></td>
            <td><p>This capability indicates that the light supports setting an RGB value.</p>
</td>
        </tr><tr>
            <td><code>SIMPLE</code></td>
            <td><code>2</code></td>
            <td><p>No capabilities</p>
</td>
        </tr></table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LIGHT_NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#9">LIGHT_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



