[TOC]

# fuchsia.hardware.light


## **PROTOCOLS**

## Light {#Light}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#44)*


### GetCurrentBrightnessValue {#fuchsia.hardware.light/Light.GetCurrentBrightnessValue}

<p>Returns the current brightness value (0.0 - 1.0) of the light indicated by index, where 0.0
is minimum brightness and 1.0 is maximum.
If the capability 'BRIGHTNESS' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentBrightnessValue_Result'>Light_GetCurrentBrightnessValue_Result</a></code>
            </td>
        </tr></table>

### GetCurrentBrightnessValue2 {#fuchsia.hardware.light/Light.GetCurrentBrightnessValue2}

<p>Redundant to GetCurrentBrightnessValue for transition.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentBrightnessValue2_Result'>Light_GetCurrentBrightnessValue2_Result</a></code>
            </td>
        </tr></table>

### GetCurrentRgbValue {#fuchsia.hardware.light/Light.GetCurrentRgbValue}

<p>Returns the current RGB value for the single light.
If the capability 'RGB' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentRgbValue_Result'>Light_GetCurrentRgbValue_Result</a></code>
            </td>
        </tr></table>

### GetCurrentSimpleValue {#fuchsia.hardware.light/Light.GetCurrentSimpleValue}

<p>Returns the current value. If the light is ON, the value is True. If the light is OFF,
the value is False.
If the capability 'SIMPLE' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentSimpleValue_Result'>Light_GetCurrentSimpleValue_Result</a></code>
            </td>
        </tr></table>

### GetGroupCurrentBrightnessValue {#fuchsia.hardware.light/Light.GetGroupCurrentBrightnessValue}

<p>Returns an array of the current brightness values (0.0 - 1.0) for the light group, where 0.0
is minimum brightness and 1.0 is maximum.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'BRIGHTNESS' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentBrightnessValue_Result'>Light_GetGroupCurrentBrightnessValue_Result</a></code>
            </td>
        </tr></table>

### GetGroupCurrentBrightnessValue2 {#fuchsia.hardware.light/Light.GetGroupCurrentBrightnessValue2}

<p>Redundant to GetGroupCurrentBrightnessValue for transition.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentBrightnessValue2_Result'>Light_GetGroupCurrentBrightnessValue2_Result</a></code>
            </td>
        </tr></table>

### GetGroupCurrentRgbValue {#fuchsia.hardware.light/Light.GetGroupCurrentRgbValue}

<p>Returns an array of the current RGB values for the light group.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'RGB' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentRgbValue_Result'>Light_GetGroupCurrentRgbValue_Result</a></code>
            </td>
        </tr></table>

### GetGroupCurrentSimpleValue {#fuchsia.hardware.light/Light.GetGroupCurrentSimpleValue}

<p>Returns an array of the current values.If the light is ON, the value is True. If the light
is OFF, the value is False.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'SIMPLE' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentSimpleValue_Result'>Light_GetGroupCurrentSimpleValue_Result</a></code>
            </td>
        </tr></table>

### GetGroupInfo {#fuchsia.hardware.light/Light.GetGroupInfo}

<p>Returns group info for the light group.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupInfo_Result'>Light_GetGroupInfo_Result</a></code>
            </td>
        </tr></table>

### GetInfo {#fuchsia.hardware.light/Light.GetInfo}

<p>Returns info for the single light.
index: Index of the light defined by board. Must be less than value returned by GetNumLights.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_GetInfo_Result'>Light_GetInfo_Result</a></code>
            </td>
        </tr></table>

### GetNumLightGroups {#fuchsia.hardware.light/Light.GetNumLightGroups}

<p>Returns the total number of light groups (does not count single lights).
The light groups are addressed using &quot;group_id&quot; parameter in the calls below.</p>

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

### GetNumLights {#fuchsia.hardware.light/Light.GetNumLights}

<p>Returns the total number of physical lights.
This will typically be 1 for a simple LED light, but may be greater than one for an array of
lights or a more complicated lighting device.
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

### SetBrightnessValue {#fuchsia.hardware.light/Light.SetBrightnessValue}

<p>Sets the current brightness value (0.0 - 1.0), where 0.0 is minimum brightness and 1.0 is
maximum.
If the capability 'BRIGHTNESS' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
                <code>float64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetBrightnessValue_Result'>Light_SetBrightnessValue_Result</a></code>
            </td>
        </tr></table>

### SetBrightnessValue2 {#fuchsia.hardware.light/Light.SetBrightnessValue2}

<p>Redundant to SetBrightnessValue for transition.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetBrightnessValue2_Result'>Light_SetBrightnessValue2_Result</a></code>
            </td>
        </tr></table>

### SetGroupBrightnessValue {#fuchsia.hardware.light/Light.SetGroupBrightnessValue}

<p>Sets the current brightness values (0.0 - 1.0) for the light group through the values array,
where 0.0 is minimum brightness and 1.0 is maximum.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'BRIGHTNESS' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
                <code>vector&lt;float64&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupBrightnessValue_Result'>Light_SetGroupBrightnessValue_Result</a></code>
            </td>
        </tr></table>

### SetGroupBrightnessValue2 {#fuchsia.hardware.light/Light.SetGroupBrightnessValue2}

<p>Redundant to GetGroupCurrentBrightnessValue for transition.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupBrightnessValue2_Result'>Light_SetGroupBrightnessValue2_Result</a></code>
            </td>
        </tr></table>

### SetGroupRgbValue {#fuchsia.hardware.light/Light.SetGroupRgbValue}

<p>Sets the current RGB value for the light group.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'RGB' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupRgbValue_Result'>Light_SetGroupRgbValue_Result</a></code>
            </td>
        </tr></table>

### SetGroupSimpleValue {#fuchsia.hardware.light/Light.SetGroupSimpleValue}

<p>Sets the current values through the values array. Value should be set to 'TRUE' to turn on
the light. Value should be set to 'FALSE' to turn off the light.
If group_id is invalid, INVALID_INDEX will be returned.
If the capability 'SIMPLE' is not supported by this group, returns NOT_SUPPORTED.
Use GetGroupInfo to check if group supports this operation.
group_id: a number between 0 inclusive and the count received from GetNumLightGroups.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupSimpleValue_Result'>Light_SetGroupSimpleValue_Result</a></code>
            </td>
        </tr></table>

### SetRgbValue {#fuchsia.hardware.light/Light.SetRgbValue}

<p>Sets the current RGB value.
If the capability 'RGB' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetRgbValue_Result'>Light_SetRgbValue_Result</a></code>
            </td>
        </tr></table>

### SetSimpleValue {#fuchsia.hardware.light/Light.SetSimpleValue}

<p>Sets the current value. Value should be set to 'TRUE' to turn on the light. Value should be
set to 'FALSE' to turn off the light.
If the capability 'SIMPLE' is not supported by this light, returns NOT_SUPPORTED.
Use GetInfo to check if light supports this operation.
index: a number between 0 inclusive and the count received from GetNumLights.</p>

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
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetSimpleValue_Result'>Light_SetSimpleValue_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### GroupInfo {#GroupInfo}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GroupInfo.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GroupInfo.count">
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GroupInfo.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Info {#Info}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Info.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetCurrentBrightnessValue2_Response {#Light_GetCurrentBrightnessValue2_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetCurrentBrightnessValue2_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetCurrentBrightnessValue_Response {#Light_GetCurrentBrightnessValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetCurrentBrightnessValue_Response.value">
            <td><code>value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetCurrentRgbValue_Response {#Light_GetCurrentRgbValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#99)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetCurrentRgbValue_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Rgb'>Rgb</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetCurrentSimpleValue_Response {#Light_GetCurrentSimpleValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#64)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetCurrentSimpleValue_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetGroupCurrentBrightnessValue2_Response {#Light_GetGroupCurrentBrightnessValue2_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#137)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetGroupCurrentBrightnessValue2_Response.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetGroupCurrentBrightnessValue_Response {#Light_GetGroupCurrentBrightnessValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#133)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetGroupCurrentBrightnessValue_Response.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;float64&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetGroupCurrentRgbValue_Response {#Light_GetGroupCurrentRgbValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#156)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetGroupCurrentRgbValue_Response.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rgb'>Rgb</a>&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetGroupCurrentSimpleValue_Response {#Light_GetGroupCurrentSimpleValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetGroupCurrentSimpleValue_Response.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;bool&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetGroupInfo_Response {#Light_GetGroupInfo_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetGroupInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#GroupInfo'>GroupInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_GetInfo_Response {#Light_GetInfo_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Light_GetInfo_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_SetBrightnessValue2_Response {#Light_SetBrightnessValue2_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#93)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetBrightnessValue_Response {#Light_SetBrightnessValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetGroupBrightnessValue2_Response {#Light_SetGroupBrightnessValue2_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#149)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetGroupBrightnessValue_Response {#Light_SetGroupBrightnessValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetGroupRgbValue_Response {#Light_SetGroupRgbValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#163)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetGroupSimpleValue_Response {#Light_SetGroupSimpleValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetRgbValue_Response {#Light_SetRgbValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Light_SetSimpleValue_Response {#Light_SetSimpleValue_Response}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Rgb {#Rgb}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rgb.red">
            <td><code>red</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Rgb.green">
            <td><code>green</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Rgb.blue">
            <td><code>blue</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Capability {#Capability}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Capability.BRIGHTNESS">
            <td><code>BRIGHTNESS</code></td>
            <td><code>1</code></td>
            <td><p>This capability indicates that the light supports setting brightness to a uint8_t value.
If this capability is not supported, the light only supports off and on state.</p>
</td>
        </tr><tr id="Capability.RGB">
            <td><code>RGB</code></td>
            <td><code>2</code></td>
            <td><p>This capability indicates that the light supports setting an RGB value.</p>
</td>
        </tr><tr id="Capability.SIMPLE">
            <td><code>SIMPLE</code></td>
            <td><code>3</code></td>
            <td><p>No capabilities</p>
</td>
        </tr></table>

### LightError {#LightError}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#36)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LightError.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="LightError.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="LightError.INVALID_INDEX">
            <td><code>INVALID_INDEX</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="LightError.FAILED">
            <td><code>FAILED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Light_GetCurrentBrightnessValue2_Result {#Light_GetCurrentBrightnessValue2_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#82)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetCurrentBrightnessValue2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentBrightnessValue2_Response'>Light_GetCurrentBrightnessValue2_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetCurrentBrightnessValue2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetCurrentBrightnessValue_Result {#Light_GetCurrentBrightnessValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#78)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetCurrentBrightnessValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentBrightnessValue_Response'>Light_GetCurrentBrightnessValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetCurrentBrightnessValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetCurrentRgbValue_Result {#Light_GetCurrentRgbValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#99)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetCurrentRgbValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentRgbValue_Response'>Light_GetCurrentRgbValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetCurrentRgbValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetCurrentSimpleValue_Result {#Light_GetCurrentSimpleValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#64)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetCurrentSimpleValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetCurrentSimpleValue_Response'>Light_GetCurrentSimpleValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetCurrentSimpleValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetGroupCurrentBrightnessValue2_Result {#Light_GetGroupCurrentBrightnessValue2_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#137)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetGroupCurrentBrightnessValue2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentBrightnessValue2_Response'>Light_GetGroupCurrentBrightnessValue2_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetGroupCurrentBrightnessValue2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetGroupCurrentBrightnessValue_Result {#Light_GetGroupCurrentBrightnessValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#133)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetGroupCurrentBrightnessValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentBrightnessValue_Response'>Light_GetGroupCurrentBrightnessValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetGroupCurrentBrightnessValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetGroupCurrentRgbValue_Result {#Light_GetGroupCurrentRgbValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#156)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetGroupCurrentRgbValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentRgbValue_Response'>Light_GetGroupCurrentRgbValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetGroupCurrentRgbValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetGroupCurrentSimpleValue_Result {#Light_GetGroupCurrentSimpleValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#117)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetGroupCurrentSimpleValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupCurrentSimpleValue_Response'>Light_GetGroupCurrentSimpleValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetGroupCurrentSimpleValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetGroupInfo_Result {#Light_GetGroupInfo_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#109)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetGroupInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetGroupInfo_Response'>Light_GetGroupInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetGroupInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_GetInfo_Result {#Light_GetInfo_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#57)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_GetInfo_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_GetInfo_Response'>Light_GetInfo_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_GetInfo_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetBrightnessValue2_Result {#Light_SetBrightnessValue2_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#93)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetBrightnessValue2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetBrightnessValue2_Response'>Light_SetBrightnessValue2_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetBrightnessValue2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetBrightnessValue_Result {#Light_SetBrightnessValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#89)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetBrightnessValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetBrightnessValue_Response'>Light_SetBrightnessValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetBrightnessValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetGroupBrightnessValue2_Result {#Light_SetGroupBrightnessValue2_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#149)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetGroupBrightnessValue2_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupBrightnessValue2_Response'>Light_SetGroupBrightnessValue2_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetGroupBrightnessValue2_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetGroupBrightnessValue_Result {#Light_SetGroupBrightnessValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#145)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetGroupBrightnessValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupBrightnessValue_Response'>Light_SetGroupBrightnessValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetGroupBrightnessValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetGroupRgbValue_Result {#Light_SetGroupRgbValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#163)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetGroupRgbValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupRgbValue_Response'>Light_SetGroupRgbValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetGroupRgbValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetGroupSimpleValue_Result {#Light_SetGroupSimpleValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#125)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetGroupSimpleValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetGroupSimpleValue_Response'>Light_SetGroupSimpleValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetGroupSimpleValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetRgbValue_Result {#Light_SetRgbValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#105)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetRgbValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetRgbValue_Response'>Light_SetRgbValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetRgbValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### Light_SetSimpleValue_Result {#Light_SetSimpleValue_Result}
*Defined in [fuchsia.hardware.light/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#71)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Light_SetSimpleValue_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetSimpleValue_Response'>Light_SetSimpleValue_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Light_SetSimpleValue_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LIGHT_NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.light/light.fidl#7">LIGHT_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



