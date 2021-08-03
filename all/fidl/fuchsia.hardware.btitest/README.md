<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.btitest



## **PROTOCOLS**

## BtiDevice {#BtiDevice}
*Defined in [fuchsia.hardware.btitest/bti.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/bus/drivers/platform/test/bti.test.fidl;l=7)*



### Crash {#BtiDevice.Crash}

<p>Crashes driver host.</p>


#### Request {#BtiDevice.Crash_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetKoid {#BtiDevice.GetKoid}

<p>Returns koid for BTI retrieved from platform bus.</p>


#### Request {#BtiDevice.GetKoid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BtiDevice.GetKoid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













