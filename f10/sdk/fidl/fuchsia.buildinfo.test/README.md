<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.buildinfo.test

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## BuildInfoTestController {#BuildInfoTestController}
*Defined in [fuchsia.buildinfo.test/buildinfotest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buildinfo.test/buildinfotest.fidl;l=13)*
<p>Returns fake build information about a Fuchsia system. Used for testing.
SetBuildInfo() must be called first, else GetBuildInfo() will return
an empty table.</p>


### SetBuildInfo {#BuildInfoTestController.SetBuildInfo}




#### Request {#BuildInfoTestController.SetBuildInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>build_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.buildinfo/'>fuchsia.buildinfo</a>/<a class='link' href='../fuchsia.buildinfo/#BuildInfo'>BuildInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#BuildInfoTestController.SetBuildInfo_Response}

&lt;EMPTY&gt;







