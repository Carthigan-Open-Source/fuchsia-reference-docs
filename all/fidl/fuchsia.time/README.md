<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.time



## **PROTOCOLS**

## Maintenance {#Maintenance}
*Defined in [fuchsia.time/maintenance.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time/maintenance.fidl;l=14)*

<p>Provides access to a UTC clock for the purposes of
keeping it up-to-date with external time sources.</p>
<p>The client does not own the UTC clock, but is given
a lease in order to keep the time synchronized.</p>


### GetWritableUtcClock {#Maintenance.GetWritableUtcClock}

<p>Retrieve a UTC clock handle with write rights.</p>


#### Request {#Maintenance.GetWritableUtcClock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Maintenance.GetWritableUtcClock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>utc_clock</code></td>
            <td>
                <code>handle&lt;clock&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













