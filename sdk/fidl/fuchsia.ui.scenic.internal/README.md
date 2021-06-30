[TOC]

# fuchsia.ui.scenic.internal


## **PROTOCOLS**

## Snapshot {#Snapshot}
*Defined in [fuchsia.ui.scenic.internal/snapshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.scenic.internal/snapshot.fidl;l=21)*

<p>Defines an internal interface to take snapshots of the entire scene graph. This
is only to be used by trusted clients.</p>

### TakeSnapshot {#Snapshot.TakeSnapshot}

<p>Takes a snapshot of the entire scene-graph, starting with the first
compositor found. A separate buffer is returned for each compositor,
with an empty array being returned if no compositors were found at all.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>snapshots</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnapshotResult'>SnapshotResult</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### SnapshotResult {#SnapshotResult}
*Defined in [fuchsia.ui.scenic.internal/snapshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.scenic.internal/snapshot.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SnapshotResult.success">
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SnapshotResult.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













