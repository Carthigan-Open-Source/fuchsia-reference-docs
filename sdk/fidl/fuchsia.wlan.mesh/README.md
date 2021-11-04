<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.mesh





## **STRUCTS**

### MeshPath  {#MeshPath data-text="MeshPath"}
*Defined in [fuchsia.wlan.mesh/wlan_mesh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mesh/wlan_mesh.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPath.dest_address">
            <td><code>dest_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPath.next_hop">
            <td><code>next_hop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MeshPath.metric">
            <td><code>metric</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MeshPathTable  {#MeshPathTable data-text="MeshPathTable"}
*Defined in [fuchsia.wlan.mesh/wlan_mesh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.mesh/wlan_mesh.fidl;l=16)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MeshPathTable.paths">
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MeshPath'>MeshPath</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













