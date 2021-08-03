<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.telephony.manager



## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.telephony.manager/manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.telephony.manager/manager.fidl;l=10)*

<p>Primary Telephony management interface</p>


### GetRilHandle {#Manager.GetRilHandle}

<p>Get access to a RIL</p>


#### Request {#Manager.GetRilHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ril_iface</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.telephony.ril/'>fuchsia.telephony.ril</a>/<a class='link' href='../fuchsia.telephony.ril/#RadioInterfaceLayer'>RadioInterfaceLayer</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Manager.GetRilHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### IsAvailable {#Manager.IsAvailable}

<p>Returns whether or not a modem is currently available on the system.</p>


#### Request {#Manager.IsAvailable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Manager.IsAvailable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>available</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**













