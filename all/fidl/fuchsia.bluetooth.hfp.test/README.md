[TOC]

# fuchsia.bluetooth.hfp.test


## **PROTOCOLS**

## HfpTest {#HfpTest}
*Defined in [fuchsia.bluetooth.hfp.test/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.bluetooth.hfp.test/test.fidl;l=9)*

<p>Provides additional methods not in <code>Hfp</code> that are strictly for testing.</p>

### BatteryIndicator {#fuchsia.bluetooth.hfp.test/HfpTest.BatteryIndicator}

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





## **STRUCTS**













