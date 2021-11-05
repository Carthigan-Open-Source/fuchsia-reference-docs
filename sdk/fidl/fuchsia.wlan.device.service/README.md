<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.device.service



## **PROTOCOLS**

## DeviceMonitor {#DeviceMonitor}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=176)*



### ClearCountry {#DeviceMonitor.ClearCountry}



#### Request {#DeviceMonitor.ClearCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#ClearCountryRequest'>ClearCountryRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.ClearCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### CreateIface {#DeviceMonitor.CreateIface}



#### Request {#DeviceMonitor.CreateIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#CreateIfaceRequest'>CreateIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.CreateIface_Response}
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

### DestroyIface {#DeviceMonitor.DestroyIface}



#### Request {#DeviceMonitor.DestroyIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#DestroyIfaceRequest'>DestroyIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.DestroyIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetCountry {#DeviceMonitor.GetCountry}



#### Request {#DeviceMonitor.GetCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.GetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetCountry_Result'>DeviceMonitor_GetCountry_Result</a></code>
            </td>
        </tr></table>

### GetDevPath {#DeviceMonitor.GetDevPath}



#### Request {#DeviceMonitor.GetDevPath_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.GetDevPath_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dev_path</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### GetPsMode {#DeviceMonitor.GetPsMode}



#### Request {#DeviceMonitor.GetPsMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.GetPsMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetPsMode_Result'>DeviceMonitor_GetPsMode_Result</a></code>
            </td>
        </tr></table>

### GetSupportedMacRoles {#DeviceMonitor.GetSupportedMacRoles}



#### Request {#DeviceMonitor.GetSupportedMacRoles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.GetSupportedMacRoles_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>supported_mac_roles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a>&gt;[8]?</code>
            </td>
        </tr></table>

### ListPhys {#DeviceMonitor.ListPhys}



#### Request {#DeviceMonitor.ListPhys_Request}
&lt;EMPTY&gt;


#### Response {#DeviceMonitor.ListPhys_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_list</code></td>
            <td>
                <code>vector&lt;uint16&gt;</code>
            </td>
        </tr></table>

### SetCountry {#DeviceMonitor.SetCountry}



#### Request {#DeviceMonitor.SetCountry_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetCountryRequest'>SetCountryRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.SetCountry_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### SetPsMode {#DeviceMonitor.SetPsMode}



#### Request {#DeviceMonitor.SetPsMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#SetPsModeRequest'>SetPsModeRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceMonitor.SetPsMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### WatchDevices {#DeviceMonitor.WatchDevices}



#### Request {#DeviceMonitor.WatchDevices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#DeviceWatcher'>DeviceWatcher</a>&gt;</code>
            </td>
        </tr></table>



## DeviceService {#DeviceService}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=119)*



### AddIface {#DeviceService.AddIface}



#### Request {#DeviceService.AddIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#AddIfaceRequest'>AddIfaceRequest</a></code>
            </td>
        </tr></table>


#### Response {#DeviceService.AddIface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>iface_id</code></td>
            <td>
                <code><a class='link' href='#AddIfaceResponse'>AddIfaceResponse</a>?</code>
            </td>
        </tr></table>

### GetApSme {#DeviceService.GetApSme}



#### Request {#DeviceService.GetApSme_Request}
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


#### Response {#DeviceService.GetApSme_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetClientSme {#DeviceService.GetClientSme}



#### Request {#DeviceService.GetClientSme_Request}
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


#### Response {#DeviceService.GetClientSme_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetIfaceStats {#DeviceService.GetIfaceStats}



#### Request {#DeviceService.GetIfaceStats_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceService.GetIfaceStats_Response}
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

### GetMeshSme {#DeviceService.GetMeshSme}



#### Request {#DeviceService.GetMeshSme_Request}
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


#### Response {#DeviceService.GetMeshSme_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### GetMinstrelList {#DeviceService.GetMinstrelList}



#### Request {#DeviceService.GetMinstrelList_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceService.GetMinstrelList_Response}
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

### GetMinstrelStats {#DeviceService.GetMinstrelStats}



#### Request {#DeviceService.GetMinstrelStats_Request}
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
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
        </tr></table>


#### Response {#DeviceService.GetMinstrelStats_Response}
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

### ListIfaces {#DeviceService.ListIfaces}



#### Request {#DeviceService.ListIfaces_Request}
&lt;EMPTY&gt;


#### Response {#DeviceService.ListIfaces_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#ListIfacesResponse'>ListIfacesResponse</a></code>
            </td>
        </tr></table>

### QueryIface {#DeviceService.QueryIface}



#### Request {#DeviceService.QueryIface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#DeviceService.QueryIface_Response}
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

## DeviceWatcher {#DeviceWatcher}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=103)*



### OnIfaceAdded {#DeviceWatcher.OnIfaceAdded}





#### Response {#DeviceWatcher.OnIfaceAdded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnIfaceRemoved {#DeviceWatcher.OnIfaceRemoved}





#### Response {#DeviceWatcher.OnIfaceRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnPhyAdded {#DeviceWatcher.OnPhyAdded}





#### Response {#DeviceWatcher.OnPhyAdded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### OnPhyRemoved {#DeviceWatcher.OnPhyRemoved}





#### Response {#DeviceWatcher.OnPhyRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



## **STRUCTS**

### AddIfaceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddIfaceRequest data-text="AddIfaceRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=93)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddIfaceRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddIfaceRequest.assigned_iface_id">
            <td><code>assigned_iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddIfaceRequest.iface">
            <td><code>iface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.mlme/'>fuchsia.wlan.mlme</a>/<a class='link' href='../fuchsia.wlan.mlme/#MLME'>MLME</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AddIfaceResponse  {#AddIfaceResponse data-text="AddIfaceResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=99)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddIfaceResponse.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ClearCountryRequest  {#ClearCountryRequest data-text="ClearCountryRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=77)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ClearCountryRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceRequest  {#CreateIfaceRequest data-text="CreateIfaceRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=54)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.role">
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#MacRole'>MacRole</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateIfaceRequest.sta_addr">
            <td><code>sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateIfaceResponse  {#CreateIfaceResponse data-text="CreateIfaceResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=60)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateIfaceResponse.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DestroyIfaceRequest  {#DestroyIfaceRequest data-text="DestroyIfaceRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=64)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DestroyIfaceRequest.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceMonitor_GetCountry_Response  {#DeviceMonitor_GetCountry_Response data-text="DeviceMonitor_GetCountry_Response"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=196)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceMonitor_GetCountry_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#GetCountryResponse'>GetCountryResponse</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeviceMonitor_GetPsMode_Response  {#DeviceMonitor_GetPsMode_Response data-text="DeviceMonitor_GetPsMode_Response"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=216)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeviceMonitor_GetPsMode_Response.resp">
            <td><code>resp</code></td>
            <td>
                <code><a class='link' href='#GetPsModeResponse'>GetPsModeResponse</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GetCountryResponse  {#GetCountryResponse data-text="GetCountryResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=68)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GetCountryResponse.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### GetPsModeResponse  {#GetPsModeResponse data-text="GetPsModeResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=88)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GetPsModeResponse.ps_mode">
            <td><code>ps_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
            <td><p>Power Save Mode bit mask</p>

</td>
            <td>No default</td>
        </tr>
</table>

### IfaceListItem  {#IfaceListItem data-text="IfaceListItem"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=31)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IfaceListItem.iface_id">
            <td><code>iface_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ListIfacesResponse  {#ListIfacesResponse data-text="ListIfacesResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=50)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListIfacesResponse.ifaces">
            <td><code>ifaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IfaceListItem'>IfaceListItem</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ListPhysResponse  {#ListPhysResponse data-text="ListPhysResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=19)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListPhysResponse.phys">
            <td><code>phys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PhyListItem'>PhyListItem</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PhyListItem  {#PhyListItem data-text="PhyListItem"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=14)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PhyListItem.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PhyListItem.path">
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### QueryIfaceResponse  {#QueryIfaceResponse data-text="QueryIfaceResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=35)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryIfaceResponse.role">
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
        </tr><tr id="QueryIfaceResponse.sta_addr">
            <td><code>sta_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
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

### QueryPhyRequest  {#QueryPhyRequest data-text="QueryPhyRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=23)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryPhyRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### QueryPhyResponse  {#QueryPhyResponse data-text="QueryPhyResponse"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=27)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="QueryPhyResponse.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.device/'>fuchsia.wlan.device</a>/<a class='link' href='../fuchsia.wlan.device/#PhyInfo'>PhyInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetCountryRequest  {#SetCountryRequest data-text="SetCountryRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=72)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetCountryRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetCountryRequest.alpha2">
            <td><code>alpha2</code></td>
            <td>
                <code>uint8[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetPsModeRequest  {#SetPsModeRequest data-text="SetPsModeRequest"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=81)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetPsModeRequest.phy_id">
            <td><code>phy_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Interface's PHY ID</p>

</td>
            <td>No default</td>
        </tr><tr id="SetPsModeRequest.ps_mode">
            <td><code>ps_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.common/'>fuchsia.wlan.common</a>/<a class='link' href='../fuchsia.wlan.common/#PowerSaveType'>PowerSaveType</a></code>
            </td>
            <td><p>Power Save Mode bit mask</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### DeviceMonitor_GetCountry_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceMonitor_GetCountry_Result data-text="DeviceMonitor_GetCountry_Result"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=196)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DeviceMonitor_GetCountry_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetCountry_Response'>DeviceMonitor_GetCountry_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceMonitor_GetCountry_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceMonitor_GetPsMode_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DeviceMonitor_GetPsMode_Result data-text="DeviceMonitor_GetPsMode_Result"}
*Defined in [fuchsia.wlan.device.service/service.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.device.service/service.fidl;l=216)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DeviceMonitor_GetPsMode_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceMonitor_GetPsMode_Response'>DeviceMonitor_GetPsMode_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceMonitor_GetPsMode_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr></table>







