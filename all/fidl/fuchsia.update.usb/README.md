<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.update.usb



## **PROTOCOLS**

## Checker {#Checker}
*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=11)*

<p>The front door of an OTA via USB.</p>


### Check {#Checker.Check}

<p>Triggers a USB OTA.</p>
<ul>
<li>request <code>update_url</code> the unpinned fuchsia-pkg:// URL of the update package to use for
the OTA.</li>
<li>request <code>logs_dir</code> an optional client end of a directory to which the <code>Checker</code> will
write system logs.</li>
<li>request <code>monitor</code> an optional client end on which the <code>Checker</code> will send status events
for this update check. The monitor is only valid for the check started by this request
and will be closed on completion.</li>
</ul>
<ul>
<li>response <code>response</code> - the success state of the <code>Check</code>. If this was returned either the
system was successfully updated, or the update package indicated by <code>update_url</code> was not
newer than the system version, and no update was necessary.</li>
<li>error - a <code>CheckError</code> value, indicating that the <code>Check</code> failed and did not complete a
system update.</li>
</ul>


#### Request {#Checker.Check_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>update_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.pkg/'>fuchsia.pkg</a>/<a class='link' href='../fuchsia.pkg/#PackageUrl'>PackageUrl</a></code>
            </td>
        </tr><tr>
            <td><code>logs_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr><tr>
            <td><code>monitor</code></td>
            <td>
                <code><a class='link' href='#Monitor'>Monitor</a>?</code>
            </td>
        </tr></table>


#### Response {#Checker.Check_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Checker_Check_Result'>Checker_Check_Result</a></code>
            </td>
        </tr></table>

## Monitor {#Monitor}
*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=47)*

<p>Monitors a single update check.</p>


### OnUpdateStarted {#Monitor.OnUpdateStarted}

<p>Called if and when <code>Checker.Check</code> triggers a system update.</p>
<p>Never called if no update is needed.</p>


#### Request {#Monitor.OnUpdateStarted_Request}
&lt;EMPTY&gt;





## **STRUCTS**

### Checker_Check_Response  {#Checker_Check_Response data-text="Checker_Check_Response"}
*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=31)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Checker_Check_Response.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CheckSuccess'>CheckSuccess</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CheckError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CheckError}
Type: <code>uint32</code>

*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=55)*

<p>Error type for <a class='link' href='../fuchsia.update.usb/'>fuchsia.update.usb</a>/<a class='link' href='../fuchsia.update.usb/#Checker.Check'>Checker.Check</a></p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CheckError.INVALID_UPDATE_URL">
            <td><code>INVALID_UPDATE_URL</code></td>
            <td><code>1</code></td>
            <td><p>The <code>update_url</code> parameter was an invalid fuchsia-pkg:// url.</p>

</td>
        </tr><tr id="CheckError.UPDATE_FAILED">
            <td><code>UPDATE_FAILED</code></td>
            <td><code>2</code></td>
            <td><p>A system update was attempted, but the update failed.</p>

</td>
        </tr></table>

### CheckSuccess [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CheckSuccess}
Type: <code>uint32</code>

*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=37)*

<p>Success type for <a class='link' href='../fuchsia.update.usb/'>fuchsia.update.usb</a>/<a class='link' href='../fuchsia.update.usb/#Checker.Check'>Checker.Check</a></p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CheckSuccess.UPDATE_PERFORMED">
            <td><code>UPDATE_PERFORMED</code></td>
            <td><code>0</code></td>
            <td><p>An update was installed successfully, and the device should be rebooted
now to switch to the updated system.</p>

</td>
        </tr><tr id="CheckSuccess.UPDATE_NOT_NEEDED">
            <td><code>UPDATE_NOT_NEEDED</code></td>
            <td><code>1</code></td>
            <td><p>The update package's version was equal to or older than the currently
installed system version, so no update needs to be installed.</p>

</td>
        </tr></table>





## **UNIONS**

### Checker_Check_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Checker_Check_Result data-text="Checker_Check_Result"}
*Defined in [fuchsia.update.usb/usb.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.update.usb/usb.fidl;l=31)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Checker_Check_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Checker_Check_Response'>Checker_Check_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Checker_Check_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CheckError'>CheckError</a></code>
            </td>
            <td>
</td>
        </tr></table>







