[TOC]

# fuchsia.developer.remotecontrol


## **PROTOCOLS**

## ComponentController {#ComponentController}
*Defined in [fuchsia.developer.remotecontrol/component-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/component-control.fidl#16)*


### OnTerminated {#OnTerminated}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>exit_code</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### Ping {#Ping}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### Kill {#Kill}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ComponentController_Kill_Result'>ComponentController_Kill_Result</a></code>
            </td>
        </tr></table>

## RemoteControl {#RemoteControl}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#26)*


### StartComponent {#StartComponent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_url</code></td>
            <td>
                <code>string[2083]</code>
            </td>
        </tr><tr>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr><tr>
            <td><code>component_stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr><tr>
            <td><code>component_stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ComponentController'>ComponentController</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_StartComponent_Result'>RemoteControl_StartComponent_Result</a></code>
            </td>
        </tr></table>

### IdentifyHost {#IdentifyHost}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Result'>RemoteControl_IdentifyHost_Result</a></code>
            </td>
        </tr></table>

### RebootDevice {#RebootDevice}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reboot_type</code></td>
            <td>
                <code><a class='link' href='#RebootType'>RebootType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### LaunchSuite {#LaunchSuite}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>suite</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.test/'>fuchsia.test</a>/<a class='link' href='../fuchsia.test/#Suite'>Suite</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.test.manager/'>fuchsia.test.manager</a>/<a class='link' href='../fuchsia.test.manager/#SuiteController'>SuiteController</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_LaunchSuite_Result'>RemoteControl_LaunchSuite_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ComponentController_Kill_Response {#ComponentController_Kill_Response}
*Defined in [fuchsia.developer.remotecontrol/component-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/component-control.fidl#26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Ipv4Address {#Ipv4Address}
*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#14)*

<p>Ipv4Address is expressed in network byte order, so the most significant byte
(&quot;127&quot; in the address &quot;127.0.0.1&quot;) will be at index 0.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Ipv6Address {#Ipv6Address}
*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#20)*

<p>Ipv6Address is expressed in network byte order, so the most significant byte
(&quot;ff&quot; in the address &quot;ff02::1&quot;) will be at index 0.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InterfaceAddress {#InterfaceAddress}
*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>ip_address</code></td>
            <td>
                <code><a class='link' href='#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>The IP address of the interface.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>prefix_len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The length of the network portion of the interface IP address.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_StartComponent_Response {#RemoteControl_StartComponent_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RemoteControl_IdentifyHost_Response {#RemoteControl_IdentifyHost_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostResponse'>IdentifyHostResponse</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RemoteControl_LaunchSuite_Response {#RemoteControl_LaunchSuite_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ComponentControlError {#ComponentControlError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/component-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/component-control.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>COMPONENT_CONTROL_FAILURE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>CONTROLLER_SETUP_FAILURE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### IdentifyHostError {#IdentifyHostError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#43)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>LIST_INTERFACES_FAILED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>GET_DEVICE_NAME_FAILED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### RebootType {#RebootType}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#16)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>REBOOT</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>RECOVERY</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>BOOTLOADER</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### IdentifyHostResponse {#IdentifyHostResponse}


*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#38)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>addresses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceAddress'>InterfaceAddress</a>&gt;[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>nodename</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ComponentController_Kill_Result {#ComponentController_Kill_Result}
*Defined in [fuchsia.developer.remotecontrol/component-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/component-control.fidl#26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ComponentController_Kill_Response'>ComponentController_Kill_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ComponentControlError'>ComponentControlError</a></code>
            </td>
            <td></td>
        </tr></table>

### IpAddress {#IpAddress}
*Defined in [fuchsia.developer.remotecontrol/host-identification.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/host-identification.fidl#25)*

<p>Represents an IP address that may be either v4 or v6.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>ipv4</code></td>
            <td>
                <code><a class='link' href='#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>ipv6</code></td>
            <td>
                <code><a class='link' href='#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td></td>
        </tr></table>

### RemoteControl_StartComponent_Result {#RemoteControl_StartComponent_Result}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_StartComponent_Response'>RemoteControl_StartComponent_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ComponentControlError'>ComponentControlError</a></code>
            </td>
            <td></td>
        </tr></table>

### RemoteControl_IdentifyHost_Result {#RemoteControl_IdentifyHost_Result}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_IdentifyHost_Response'>RemoteControl_IdentifyHost_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#IdentifyHostError'>IdentifyHostError</a></code>
            </td>
            <td></td>
        </tr></table>

### RemoteControl_LaunchSuite_Result {#RemoteControl_LaunchSuite_Result}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_LaunchSuite_Response'>RemoteControl_LaunchSuite_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.test.manager/'>fuchsia.test.manager</a>/<a class='link' href='../fuchsia.test.manager/#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_URL_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#14">MAX_URL_LENGTH</a></td>
            <td>
                    <code>2083</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    
</table>



