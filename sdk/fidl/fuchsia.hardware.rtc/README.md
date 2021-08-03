<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.rtc



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=19)*



### Get {#Device.Get}

<p>Get the current RTC time</p>


#### Request {#Device.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rtc</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>

### Set {#Device.Set}

<p>Set the RTC time</p>


#### Request {#Device.Set_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rtc</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>


#### Response {#Device.Set_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Time  {#Time data-text="Time"}
*Defined in [fuchsia.hardware.rtc/rtc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.rtc/rtc.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Time.seconds">
            <td><code>seconds</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Time.minutes">
            <td><code>minutes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Time.hours">
            <td><code>hours</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Time.day">
            <td><code>day</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Time.month">
            <td><code>month</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Time.year">
            <td><code>year</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













