[TOC]

# fuchsia.wlan.device.service


## **PROTOCOLS**

## DeviceMonitor {#DeviceMonitor}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=116)*


### ClearCountry {#fuchsia.wlan.device.service/DeviceMonitor.ClearCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ClearCountryRequest'>ClearCountryRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### CreateIface {#fuchsia.wlan.device.service/DeviceMonitor.CreateIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceRequest'>CreateIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceResponse'>CreateIfaceResponse</a>?</code>
            </td>
        </tr></table>

### DestroyIface {#fuchsia.wlan.device.service/DeviceMonitor.DestroyIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceRequest'>DestroyIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetCountry {#fuchsia.wlan.device.service/DeviceMonitor.GetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetCountry_Result'>DeviceMonitor_GetCountry_Result</a></code>
            </td>
        </tr></table>

### GetDevPath {#fuchsia.wlan.device.service/DeviceMonitor.GetDevPath}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev_path</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### GetSupportedMacRoles {#fuchsia.wlan.device.service/DeviceMonitor.GetSupportedMacRoles}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>supported_mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a>&gt;[8]?</code>
            </td>
        </tr></table>

### ListPhys {#fuchsia.wlan.device.service/DeviceMonitor.ListPhys}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_list</code></td>
            <td>
                <code>vector&lt;uint16&gt;</code>
            </td>
        </tr></table>

### SetCountry {#fuchsia.wlan.device.service/DeviceMonitor.SetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetCountryRequest'>SetCountryRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### WatchDevices {#fuchsia.wlan.device.service/DeviceMonitor.WatchDevices}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceWatcher'>DeviceWatcher</a>&gt;</code>
            </td>
        </tr></table>



## DeviceService {#DeviceService}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=88)*


### ClearCountry {#fuchsia.wlan.device.service/DeviceService.ClearCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ClearCountryRequest'>ClearCountryRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### CreateIface {#fuchsia.wlan.device.service/DeviceService.CreateIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceRequest'>CreateIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceResponse'>CreateIfaceResponse</a>?</code>
            </td>
        </tr></table>

### DestroyIface {#fuchsia.wlan.device.service/DeviceService.DestroyIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceRequest'>DestroyIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetApSme {#fuchsia.wlan.device.service/DeviceService.GetApSme}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>sme</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.wlan.sme/'>fuchsia.wlan.sme</a>/<a class='link' href='../fuchsia.wlan.sme/#ApSme'>ApSme</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetClientSme {#fuchsia.wlan.device.service/DeviceService.GetClientSme}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>sme</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.wlan.sme/'>fuchsia.wlan.sme</a>/<a class='link' href='../fuchsia.wlan.sme/#ClientSme'>ClientSme</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetCountry {#fuchsia.wlan.device.service/DeviceService.GetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceService_GetCountry_Result'>DeviceService_GetCountry_Result</a></code>
            </td>
        </tr></table>

### GetIfaceStats {#fuchsia.wlan.device.service/DeviceService.GetIfaceStats}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.stats/'>fuchsia.wlan.stats</a>/<a class='link' href='../fuchsia.wlan.stats/#IfaceStats'>IfaceStats</a>?</code>
            </td>
        </tr></table>

### GetMeshSme {#fuchsia.wlan.device.service/DeviceService.GetMeshSme}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>sme</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.wlan.sme/'>fuchsia.wlan.sme</a>/<a class='link' href='../fuchsia.wlan.sme/#MeshSme'>MeshSme</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetMinstrelList {#fuchsia.wlan.device.service/DeviceService.GetMinstrelList}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>peers</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peers'>Peers</a></code>
            </td>
        </tr></table>

### GetMinstrelStats {#fuchsia.wlan.device.service/DeviceService.GetMinstrelStats}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>peer_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>peer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.minstrel/'>fuchsia.wlan.minstrel</a>/<a class='link' href='../fuchsia.wlan.minstrel/#Peer'>Peer</a>?</code>
            </td>
        </tr></table>

### ListIfaces {#fuchsia.wlan.device.service/DeviceService.ListIfaces}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#ListIfacesResponse'>ListIfacesResponse</a></code>
            </td>
        </tr></table>

### ListPhys {#fuchsia.wlan.device.service/DeviceService.ListPhys}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#ListPhysResponse'>ListPhysResponse</a></code>
            </td>
        </tr></table>

### QueryIface {#fuchsia.wlan.device.service/DeviceService.QueryIface}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#QueryIfaceResponse'>QueryIfaceResponse</a>?</code>
            </td>
        </tr></table>

### QueryPhy {#fuchsia.wlan.device.service/DeviceService.QueryPhy}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#QueryPhyRequest'>QueryPhyRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#QueryPhyResponse'>QueryPhyResponse</a>?</code>
            </td>
        </tr></table>

### SetCountry {#fuchsia.wlan.device.service/DeviceService.SetCountry}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetCountryRequest'>SetCountryRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### WatchDevices {#fuchsia.wlan.device.service/DeviceService.WatchDevices}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceWatcher'>DeviceWatcher</a>&gt;</code>
            </td>
        </tr></table>



## DeviceWatcher {#DeviceWatcher}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=80)*


### OnIfaceAdded {#fuchsia.wlan.device.service/DeviceWatcher.OnIfaceAdded}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnIfaceRemoved {#fuchsia.wlan.device.service/DeviceWatcher.OnIfaceRemoved}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnPhyAdded {#fuchsia.wlan.device.service/DeviceWatcher.OnPhyAdded}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnPhyRemoved {#fuchsia.wlan.device.service/DeviceWatcher.OnPhyRemoved}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



## **STRUCTS**

### ClearCountryRequest {#ClearCountryRequest}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=76)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ClearCountryRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceRequest {#CreateIfaceRequest}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=53)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[6]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceResponse {#CreateIfaceResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceResponse.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceRequest {#DestroyIfaceRequest}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceRequest.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceMonitor_GetCountry_Response {#DeviceMonitor_GetCountry_Response}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=123)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceMonitor_GetCountry_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#GetCountryResponse'>GetCountryResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DeviceService_GetCountry_Response {#DeviceService_GetCountry_Response}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=110)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceService_GetCountry_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#GetCountryResponse'>GetCountryResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GetCountryResponse {#GetCountryResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=67)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GetCountryResponse.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### IfaceListItem {#IfaceListItem}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IfaceListItem.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ListIfacesResponse {#ListIfacesResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListIfacesResponse.ifaces">
            <td><code>ifaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IfaceListItem'>IfaceListItem</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ListPhysResponse {#ListPhysResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListPhysResponse.phys">
            <td><code>phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PhyListItem'>PhyListItem</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PhyListItem {#PhyListItem}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PhyListItem.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PhyListItem.path">
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QueryIfaceResponse {#QueryIfaceResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryIfaceResponse.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a></code>
            </td>
            <td><p>The role the iface is currently operating in, e.g., client role.</p>
</td>
            <td>No default</td>
        </tr><tr id="QueryIfaceResponse.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The iface's global ID.</p>
</td>
            <td>No default</td>
        </tr><tr id="QueryIfaceResponse.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Iface's PHY ID.</p>
</td>
            <td>No default</td>
        </tr><tr id="QueryIfaceResponse.phy_assigned_id">
            <td><code>phy_assigned_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Local ID assigned by this iface's PHY.</p>
</td>
            <td>No default</td>
        </tr><tr id="QueryIfaceResponse.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code>uint8[6]</code>
            </td>
            <td><p>The iface's MAC.</p>
</td>
            <td>No default</td>
        </tr><tr id="QueryIfaceResponse.driver_features">
            <td><code>driver_features</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#DriverFeature'>DriverFeature</a>&gt;[32]</code>
            </td>
            <td><p>The driver features supported on this iface.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### QueryPhyRequest {#QueryPhyRequest}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryPhyRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### QueryPhyResponse {#QueryPhyResponse}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryPhyResponse.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#PhyInfo'>PhyInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SetCountryRequest {#SetCountryRequest}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=71)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetCountryRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SetCountryRequest.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### DeviceMonitor_GetCountry_Result {#DeviceMonitor_GetCountry_Result}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=123)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceMonitor_GetCountry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetCountry_Response'>DeviceMonitor_GetCountry_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceMonitor_GetCountry_Result.err">
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>

### DeviceService_GetCountry_Result {#DeviceService_GetCountry_Result}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=110)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DeviceService_GetCountry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceService_GetCountry_Response'>DeviceService_GetCountry_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DeviceService_GetCountry_Result.err">
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr></table>







