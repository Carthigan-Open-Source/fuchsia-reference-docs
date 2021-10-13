<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.input.keymap

<p>This library contains the APIs used to manage and distribute user's
preferences related to keymap choice.</p>
<p>This library is an experimental companion to <code>fuchsia.input.keymap</code>.</p>


## **PROTOCOLS**

## Configuration {#Configuration}
*Defined in [fuchsia.input.keymap/keymap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.keymap/keymap.fidl;l=15)*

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
                <code><a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#KeymapId'>KeymapId</a></code>
            </td>
        </tr></table>


#### Response {#Configuration.SetLayout_Response}
&lt;EMPTY&gt;



## **STRUCTS**













