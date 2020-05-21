[TOC]

# fuchsia.factory.wlan


## **PROTOCOLS**

## Iovar {#Iovar}
*Defined in [fuchsia.factory.wlan/iovar.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#14)*

<p>Allows the factory testing tool to communicate to the firmware via the driver using
a pre-formatted command buffer to observe and/or control the WLAN hardware's behavior.</p>

### Get {#Get}

<ul>
<li>request <code>iface_idx</code> interface index in the firmware</li>
<li>request <code>cmd</code> pre-defined command index specified by the manufacturer</li>
<li>request <code>request</code> additional data associated with the command</li>
</ul>
<ul>
<li>response <code>result</code> pre-formatted response data retrieved from firmware</li>
</ul>
<ul>
<li>error a status code indicating why the request could not be completed.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_idx</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>cmd</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Iovar_Get_Result'>Iovar_Get_Result</a></code>
            </td>
        </tr></table>

### Set {#Set}

<ul>
<li>request <code>iface_idx</code> interface index in the firmware</li>
<li>request <code>cmd</code> pre-defined command index specified by the manufacturer</li>
<li>request <code>request</code> additional data associated with the command</li>
</ul>
<ul>
<li>error a status code indicating why the request could not be completed.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iface_idx</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>cmd</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Iovar_Set_Result'>Iovar_Set_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Iovar_Get_Response {#Iovar_Get_Response}
*Defined in [fuchsia.factory.wlan/iovar.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code>vector&lt;uint8&gt;[4096]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Iovar_Set_Response {#Iovar_Set_Response}
*Defined in [fuchsia.factory.wlan/iovar.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Iovar_Get_Result {#Iovar_Get_Result}
*Defined in [fuchsia.factory.wlan/iovar.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#21)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Iovar_Get_Response'>Iovar_Get_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Iovar_Set_Result {#Iovar_Set_Result}
*Defined in [fuchsia.factory.wlan/iovar.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#27)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Iovar_Set_Response'>Iovar_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_REQUEST_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#9">MAX_REQUEST_SIZE</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_RESULT_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.factory.wlan/iovar.fidl#10">MAX_RESULT_SIZE</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    
</table>



