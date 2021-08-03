<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.buttons



## **PROTOCOLS**

## Buttons {#Buttons}
*Defined in [fuchsia.buttons/buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/buttons.fidl;l=23)*

<p>Protocol for other devices to get the state of buttons and register for
notifications of state change.</p>


### GetState {#Buttons.GetState}

<p>Gets the state of the button requested.
<code>type</code> : Button type.
@Returns: <code>pressed</code> : True if button is pressed.</p>


#### Request {#Buttons.GetState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ButtonType'>ButtonType</a></code>
            </td>
        </tr></table>


#### Response {#Buttons.GetState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### OnNotify {#Buttons.OnNotify}

<p>Notify event. Called when state of previously registered button changes.
<code>type</code> : Button type.
<code>pressed</code> : True if button is pressed.</p>




#### Response {#Buttons.OnNotify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ButtonType'>ButtonType</a></code>
            </td>
        </tr><tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### RegisterNotify {#Buttons.RegisterNotify}

<p>Registers to receive notifications of a state change for some buttons.
<code>types</code> : Bitmask which indicates the interested buttons. 0 means not
interested, 1 means interested. Bit position corresponds to
ButtonType, e.g. (1 &lt;&lt; VOLUME_UP) means notify only when
the state of the VOLUME_UP button changes. Types not listed
in subsequent calls are removed.
@Returns: <code>status</code> : ZX_OK if succeeds.</p>


#### Request {#Buttons.RegisterNotify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>types</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Buttons.RegisterNotify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Buttons_RegisterNotify_Result'>Buttons_RegisterNotify_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Buttons_RegisterNotify_Response  {#Buttons_RegisterNotify_Response data-text="Buttons_RegisterNotify_Response"}
*Defined in [fuchsia.buttons/buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/buttons.fidl;l=42)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ButtonType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ButtonType}
Type: <code>uint8</code>

*Defined in [fuchsia.buttons/buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/buttons.fidl;l=8)*

<p>ButtonType should the same as BUTTONS_ID_... in metadata/buttons.h</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ButtonType.VOLUME_UP">
            <td><code>VOLUME_UP</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.VOLUME_DOWN">
            <td><code>VOLUME_DOWN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.RESET">
            <td><code>RESET</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.MUTE">
            <td><code>MUTE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.PLAY_PAUSE">
            <td><code>PLAY_PAUSE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.KEY_A">
            <td><code>KEY_A</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.KEY_M">
            <td><code>KEY_M</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.CAM_MUTE">
            <td><code>CAM_MUTE</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ButtonType.MAX">
            <td><code>MAX</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Buttons_RegisterNotify_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Buttons_RegisterNotify_Result data-text="Buttons_RegisterNotify_Result"}
*Defined in [fuchsia.buttons/buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/buttons.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Buttons_RegisterNotify_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Buttons_RegisterNotify_Response'>Buttons_RegisterNotify_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Buttons_RegisterNotify_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







