[TOC]

# fuchsia.buttons


## **PROTOCOLS**

## Buttons {#Buttons}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#20)*

<p>Protocol for other devices to get the state of buttons and register for
notifications of state change.</p>

### GetState {#GetState}

<p>Gets the state of the button requested.
|type| : Button type.
@Returns: |pressed| : True if button is pressed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ButtonType'>ButtonType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### RegisterNotify {#RegisterNotify}

<p>Registers to receive notifications of a state change for some buttons.
|types| : Bitmask which indicates the interested buttons. 0 means not
interested, 1 means interested. Bit position corresponds to
ButtonType, e.g. (1 &lt;&lt; VOLUME_UP) means notify only when
the state of the VOLUME_UP button changes. Types not listed
in subsequent calls are removed.
@Returns: |status| : ZX_OK if succeeds.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>types</code></td>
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
                <code><a class='link' href='#Buttons_RegisterNotify_Result'>Buttons_RegisterNotify_Result</a></code>
            </td>
        </tr></table>

### OnNotify {#OnNotify}

<p>Notify event. Called when state of previously registered button changes.
|type| : Button type.
|pressed| : True if button is pressed.</p>



#### Response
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



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#24)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ButtonType'>ButtonType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#24)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#33)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>types</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Buttons_RegisterNotify_Response {#Buttons_RegisterNotify_Response}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#33)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#33)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Buttons_RegisterNotify_Result'>Buttons_RegisterNotify_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#38)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ButtonType'>ButtonType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ButtonType {#ButtonType}
Type: <code>uint8</code>

*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#9)*

<p>ButtonType should the same as BUTTONS_ID_... in metadata/buttons.h</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>VOLUME_UP</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>VOLUME_DOWN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>RESET</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>MUTE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>MAX</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Buttons_RegisterNotify_Result {#Buttons_RegisterNotify_Result}
*Defined in [fuchsia.buttons/buttons.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-buttons/buttons.fidl#33)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Buttons_RegisterNotify_Response'>Buttons_RegisterNotify_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>









