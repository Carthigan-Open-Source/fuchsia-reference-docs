[TOC]

# fuchsia.hardware.midi


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=17)*


### GetInfo {#fuchsia.hardware.midi/Device.GetInfo}

<p>Get information about the type of MIDI device</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#Info'>Info</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Info {#Info}
*Defined in [fuchsia.hardware.midi/midi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.midi/midi.fidl;l=9)*

<p>Describes what type of MIDI device an implementation of Device represents</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Info.is_sink">
            <td><code>is_sink</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this device is a MIDI sink</p>
</td>
            <td>No default</td>
        </tr><tr id="Info.is_source">
            <td><code>is_source</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not this device is a MIDI source</p>
</td>
            <td>No default</td>
        </tr>
</table>













