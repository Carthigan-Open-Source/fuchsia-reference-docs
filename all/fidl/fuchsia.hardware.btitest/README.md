[TOC]

# fuchsia.hardware.btitest


## **PROTOCOLS**

## BtiDevice {#BtiDevice}
*Defined in [fuchsia.hardware.btitest/bti.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/bus/drivers/platform/test/bti.test.fidl;l=7)*


### Crash {#fuchsia.hardware.btitest/BtiDevice.Crash}

<p>Crashes driver host.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetKoid {#fuchsia.hardware.btitest/BtiDevice.GetKoid}

<p>Returns koid for BTI retrieved from platform bus.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













