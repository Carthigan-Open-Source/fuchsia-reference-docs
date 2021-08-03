<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.input.keymap

<p>This library contains the APIs used to manage and distribute user's
preferences related to keymap choice.</p>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.input.keymap/keymap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.keymap/keymap.fidl;l=23)*

<p>Mutator interface to the keymap configuration.</p>


### SetLayout {#Configuration.SetLayout}

<p>Set a keymap by ID.
If a keymap has never been set before, &quot;US_QWERTY&quot; is the assumed default.</p>


#### Request {#Configuration.SetLayout_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keymap</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response {#Configuration.SetLayout_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### Id [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Id}
Type: <code>uint32</code>

*Defined in [fuchsia.input.keymap/keymap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.keymap/keymap.fidl;l=11)*

<p>Keymaps that should always be present and selectable.  The fallback keymaps
may be useful on their own but are mainly here to ensure that at least some
keymap is present if no other custom keymaps have been defined or in use.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Id.US_QWERTY">
            <td><code>US_QWERTY</code></td>
            <td><code>0</code></td>
            <td><p>The US_QWERTY keymap.  This is also the default if no settings are
ever applied.</p>

</td>
        </tr><tr id="Id.FR_AZERTY">
            <td><code>FR_AZERTY</code></td>
            <td><code>1</code></td>
            <td><p>The FR AZERTY keymap.</p>

</td>
        </tr><tr id="Id.US_DVORAK">
            <td><code>US_DVORAK</code></td>
            <td><code>2</code></td>
            <td><p>The US Dvorak keymap.</p>

</td>
        </tr></table>











