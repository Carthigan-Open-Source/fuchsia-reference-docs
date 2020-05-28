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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#28)*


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

### Connect {#Connect}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Selector'>Selector</a></code>
            </td>
        </tr><tr>
            <td><code>service_chan</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Connect_Result'>RemoteControl_Connect_Result</a></code>
            </td>
        </tr></table>

### Select {#Select}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Selector'>Selector</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Select_Result'>RemoteControl_Select_Result</a></code>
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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RemoteControl_IdentifyHost_Response {#RemoteControl_IdentifyHost_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#44)*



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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RemoteControl_Connect_Response {#RemoteControl_Connect_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RemoteControl_Select_Response {#RemoteControl_Select_Response}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>matches</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceMatch'>ServiceMatch</a>&gt;[250]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ServiceMatch {#ServiceMatch}
*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>moniker</code></td>
            <td>
                <code>vector&lt;string&gt;[25]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>subdir</code></td>
            <td>
                <code>string[10]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>service</code></td>
            <td>
                <code>string[150]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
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

*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#18)*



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

### ConnectError {#ConnectError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#13)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NO_MATCHING_SERVICES</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>MULTIPLE_MATCHING_SERVICES</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>SERVICE_DISCOVERY_FAILED</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>SERVICE_CONNECT_FAILED</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### SelectError {#SelectError}
Type: <code>uint32</code>

*Defined in [fuchsia.developer.remotecontrol/service-discovery.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#24)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>SERVICE_DISCOVERY_FAILED</code></td>
            <td><code>1</code></td>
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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#42)*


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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#44)*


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
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#56)*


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

### RemoteControl_Connect_Result {#RemoteControl_Connect_Result}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#61)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Connect_Response'>RemoteControl_Connect_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectError'>ConnectError</a></code>
            </td>
            <td></td>
        </tr></table>

### RemoteControl_Select_Result {#RemoteControl_Select_Result}
*Defined in [fuchsia.developer.remotecontrol/remote-control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#65)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RemoteControl_Select_Response'>RemoteControl_Select_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SelectError'>SelectError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_URL_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#15">MAX_URL_LENGTH</a></td>
            <td>
                    <code>2083</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_MATCHES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/remote-control.fidl#16">MAX_NUM_MATCHES</a></td>
            <td>
                    <code>250</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COMPONENT_SUBDIR_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#9">MAX_COMPONENT_SUBDIR_LEN</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SERVICE_NAME_LEN">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#10">MAX_SERVICE_NAME_LEN</a></td>
            <td>
                    <code>150</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAX_MONIKER_SEGMENT_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.developer.remotecontrol/service-discovery.fidl#11">MAX_MONIKER_SEGMENT_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    
</table>



