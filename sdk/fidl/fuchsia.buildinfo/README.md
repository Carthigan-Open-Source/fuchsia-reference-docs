<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.buildinfo



## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.buildinfo/buildinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buildinfo/buildinfo.fidl;l=32)*

<p>Returns build information about a Fuchsia system.</p>


### GetBuildInfo {#Provider.GetBuildInfo}

<p>Returns a table of build information.</p>


#### Request {#Provider.GetBuildInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Provider.GetBuildInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>build_info</code></td>
            <td>
                <code><a class='link' href='#BuildInfo'>BuildInfo</a></code>
            </td>
        </tr></table>

### GetSnapshotInfo {#Provider.GetSnapshotInfo}

<p>Returns a vmo containing the jiri snapshot of the most recent
'jiri update'. Returned as a vmo because snapshots are typically
much longer than the maximum FIDL message size.</p>


#### Request {#Provider.GetSnapshotInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Provider.GetSnapshotInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>snapshot</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**





## **TABLES**

### BuildInfo  {#BuildInfo data-text="BuildInfo"}


*Defined in [fuchsia.buildinfo/buildinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buildinfo/buildinfo.fidl;l=10)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BuildInfo.product_config">
            <td>1</td>
            <td><code>product_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>A description of the product configuration used at build time, determined
by the value passed as PRODUCT in 'fx set'. See 'fx list-products' for a
list of possible values.</p>

</td>
        </tr><tr id="BuildInfo.board_config">
            <td>2</td>
            <td><code>board_config</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>A description of the board configuration used at build time, determined by
the value passed as BOARD in 'fx set'.</p>

</td>
        </tr><tr id="BuildInfo.version">
            <td>3</td>
            <td><code>version</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>A description of the version of the build. Defaults to the same string as
latest_commit_date.</p>

</td>
        </tr><tr id="BuildInfo.latest_commit_date">
            <td>4</td>
            <td><code>latest_commit_date</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>The timestamp of the most recent commit to the integration repository
(specifically, the &quot;CommitDate&quot; field) formatted in strict ISO 8601 format in
the UTC timezone. Example: &quot;2019-03-28T15:42:20+00:00&quot;</p>

</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buildinfo/buildinfo.fidl;l=8">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    
</table>



