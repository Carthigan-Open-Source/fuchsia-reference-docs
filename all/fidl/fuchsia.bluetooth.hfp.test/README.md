[TOC]

# fuchsia.bluetooth.hfp.test


## **PROTOCOLS**

## HfpTest {#HfpTest}
*Defined in [fuchsia.bluetooth.hfp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp.test/test.fidl;l=17)*

<p>Provides additional methods not in <code>Hfp</code> that are strictly for testing.</p>

### BatteryIndicator {#HfpTest.BatteryIndicator}

<p>Set the value of the AG battery indicator.</p>
<p><code>level</code> must be within the range 0-5 inclusive. Values outside of this
range cause the channel to close.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>



### SetConnectionBehavior {#HfpTest.SetConnectionBehavior}

<p>Configure the connection behavior when the component discovers new peers.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>behavior</code></td>
            <td>
                <code><a class='link' href='#ConnectionBehavior'>ConnectionBehavior</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### ConnectionBehavior {#ConnectionBehavior}


*Defined in [fuchsia.bluetooth.hfp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.hfp.test/test.fidl;l=9)*

<p>Configure behavior for connections to remote peers.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ConnectionBehavior.autoconnect">
            <td>1</td>
            <td><code>autoconnect</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true, HFP will immediately conenct to peers when they are
discovered. Defaults to true if missing.</p>
</td>
        </tr></table>









