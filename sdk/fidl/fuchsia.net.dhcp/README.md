<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.dhcp



## **PROTOCOLS**

## Client {#Client}
*Defined in [fuchsia.net.dhcp/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/client.fidl;l=12)*

<p>Client provides control operations on a DHCP client.</p>
<p>The server end of the protocol is closed when the underlying object ceases
to exist.</p>


### Start {#Client.Start}

<p>Start runs the DHCP client represented by this protocol.</p>
<h1>Errors</h1>
<p>Start returns no other errors currently, but callers should check the error
value in case new errors are returned in the future.</p>


#### Request {#Client.Start_Request}
&lt;EMPTY&gt;


#### Response {#Client.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Client_Start_Result'>Client_Start_Result</a></code>
            </td>
        </tr></table>

### Stop {#Client.Stop}

<p>Stops the DHCP client (if it is running).</p>
<h1>Errors</h1>
<p>Stop returns no other errors currently, but callers should check the error
value in case new errors are returned in the future.</p>


#### Request {#Client.Stop_Request}
&lt;EMPTY&gt;


#### Response {#Client.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Client_Stop_Result'>Client_Stop_Result</a></code>
            </td>
        </tr></table>

## Server {#Server}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=102)*

<p>Provides methods for DHCP Server configuration.</p>


### ClearLeases {#Server.ClearLeases}

<p>Clears all leases maintained by the Server. On success, ClearLeases will
take effect immediately. Server administrators should take care when
calling this method as the DHCP protocol does not provide a mechanism by
which a Server can notify a client that its lease has been cleared.</p>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.ClearLeases_Request}
&lt;EMPTY&gt;


#### Response {#Server.ClearLeases_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_ClearLeases_Result'>Server_ClearLeases_Result</a></code>
            </td>
        </tr></table>

### GetOption {#Server.GetOption}

<p>Returns the requested Option if it is supported.</p>
<ul>
<li>request <code>code</code> the code of an Option whose value has been requested.</li>
</ul>
<ul>
<li>response <code>value</code> the value of the requested Option.</li>
</ul>
<ul>
<li>error a zx.status indicating why the value could not be retrieved.</li>
</ul>


#### Request {#Server.GetOption_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='#OptionCode'>OptionCode</a></code>
            </td>
        </tr></table>


#### Response {#Server.GetOption_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_GetOption_Result'>Server_GetOption_Result</a></code>
            </td>
        </tr></table>

### GetParameter {#Server.GetParameter}

<p>Returns the requested Parameter if it is supported.</p>
<ul>
<li>request <code>name</code> the name of a Parameter whose value has been requested.</li>
</ul>
<ul>
<li>response <code>value</code> the value of the requested Parameter.</li>
</ul>
<ul>
<li>error a zx.status indicating why the value could not be retrieved.</li>
</ul>


#### Request {#Server.GetParameter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#ParameterName'>ParameterName</a></code>
            </td>
        </tr></table>


#### Response {#Server.GetParameter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_GetParameter_Result'>Server_GetParameter_Result</a></code>
            </td>
        </tr></table>

### IsServing {#Server.IsServing}

<p>Returns whether or not the server is serving DHCP leases.</p>


#### Request {#Server.IsServing_Request}
&lt;EMPTY&gt;


#### Response {#Server.IsServing_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ListOptions {#Server.ListOptions}

<p>Lists all DHCP options for which the Server has a value. Any option
which does not have a value will be omitted from the returned list.
ListOptions provides administrators a means to print a server's
configuration as opposed to querying the value of a single Option.</p>
<ul>
<li>response <code>options</code> a vector containing all of the options for which
the Server has a value. Bounded to 256 as options are identified by a 1
octet code and 256 is the maximum number of such codes.</li>
</ul>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.ListOptions_Request}
&lt;EMPTY&gt;


#### Response {#Server.ListOptions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_ListOptions_Result'>Server_ListOptions_Result</a></code>
            </td>
        </tr></table>

### ListParameters {#Server.ListParameters}

<p>Lists all DHCP server parameters. ListParameters provides administrators
a means to print a server's configuration as opposed to querying the
value of a single Parameter.</p>
<ul>
<li>response <code>parameter</code> a vector containing the values of all of the
Server's parameters. Bounded to 256 to provide a generous upper limit
on the number of server parameters while being of the same size as
ListOptions.</li>
</ul>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.ListParameters_Request}
&lt;EMPTY&gt;


#### Response {#Server.ListParameters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_ListParameters_Result'>Server_ListParameters_Result</a></code>
            </td>
        </tr></table>

### ResetOptions {#Server.ResetOptions}

<p>Resets all DHCP options to have no value. On success, ResetOptions will
take effect immediately.</p>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.ResetOptions_Request}
&lt;EMPTY&gt;


#### Response {#Server.ResetOptions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_ResetOptions_Result'>Server_ResetOptions_Result</a></code>
            </td>
        </tr></table>

### ResetParameters {#Server.ResetParameters}

<p>Resets all DHCP server parameters to their default value. On success,
the reset parameter values can be queried immediately with GetParameter
or ListParameters. However, the server must be restarted before all new
parameter values take effect.</p>
<p>Setting parameters is only allowed if the server is stopped.
<code>ZX_ERR_BAD_STATE</code> is returned otherwise.</p>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.ResetParameters_Request}
&lt;EMPTY&gt;


#### Response {#Server.ResetParameters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_ResetParameters_Result'>Server_ResetParameters_Result</a></code>
            </td>
        </tr></table>

### SetOption {#Server.SetOption}

<p>Sets the Option to the argument. On success, a SetOption will take
effect immediately.</p>
<ul>
<li>request <code>value</code> an Option whose value will be set to the value of this
argument.</li>
</ul>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.SetOption_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Option'>Option</a></code>
            </td>
        </tr></table>


#### Response {#Server.SetOption_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_SetOption_Result'>Server_SetOption_Result</a></code>
            </td>
        </tr></table>

### SetParameter {#Server.SetParameter}

<p>Sets the Parameter to the argument. On success, the new parameter value
can be queried by GetParameter or ListParameter immediately. However,
the server may require a restart in order for the new Parameter value to
take effect.</p>
<p>Setting parameters is only allowed if the server is stopped.
<code>ZX_ERR_BAD_STATE</code> is returned otherwise.</p>
<ul>
<li>request <code>value</code> a Parameter whose value will be set to the value of
this argument.</li>
</ul>
<ul>
<li>error a zx.status indicating the cause of failure.</li>
</ul>


#### Request {#Server.SetParameter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Parameter'>Parameter</a></code>
            </td>
        </tr></table>


#### Response {#Server.SetParameter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_SetParameter_Result'>Server_SetParameter_Result</a></code>
            </td>
        </tr></table>

### StartServing {#Server.StartServing}

<p>Starts serving DHCP leases.</p>
<p>Starts the DHCP server with the current set of parameters.</p>
<p>On error the server remains in the stopped state. If the server is
already serving, <code>StartServing</code> is a no-op.</p>
<p>*error a zx.status indicating why the server could not be started.</p>


#### Request {#Server.StartServing_Request}
&lt;EMPTY&gt;


#### Response {#Server.StartServing_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Server_StartServing_Result'>Server_StartServing_Result</a></code>
            </td>
        </tr></table>

### StopServing {#Server.StopServing}

<p>Stops serving DHCP leases.</p>
<p>Stopping causes all the listening ports to be closed.</p>
<p>Configuring parameters on the DHCP server is only allowed when the
server is stopped.</p>
<p>If the server is not currently serving, <code>StopServing</code> is a no-op.</p>


#### Request {#Server.StopServing_Request}
&lt;EMPTY&gt;


#### Response {#Server.StopServing_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### Client_Start_Response  {#Client_Start_Response data-text="Client_Start_Response"}
*Defined in [fuchsia.net.dhcp/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/client.fidl;l=19)*




&lt;EMPTY&gt;

### Client_Stop_Response  {#Client_Stop_Response data-text="Client_Stop_Response"}
*Defined in [fuchsia.net.dhcp/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/client.fidl;l=27)*




&lt;EMPTY&gt;

### Server_ClearLeases_Response  {#Server_ClearLeases_Response data-text="Server_ClearLeases_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=224)*




&lt;EMPTY&gt;

### Server_GetOption_Response  {#Server_GetOption_Response data-text="Server_GetOption_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=135)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Server_GetOption_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Option'>Option</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Server_GetParameter_Response  {#Server_GetParameter_Response data-text="Server_GetParameter_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=146)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Server_GetParameter_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Parameter'>Parameter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Server_ListOptions_Response  {#Server_ListOptions_Response data-text="Server_ListOptions_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=184)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Server_ListOptions_Response.options">
            <td><code>options</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Option'>Option</a>&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Server_ListParameters_Response  {#Server_ListParameters_Response data-text="Server_ListParameters_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=197)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Server_ListParameters_Response.parameters">
            <td><code>parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Parameter'>Parameter</a>&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Server_ResetOptions_Response  {#Server_ResetOptions_Response data-text="Server_ResetOptions_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=205)*




&lt;EMPTY&gt;

### Server_ResetParameters_Response  {#Server_ResetParameters_Response data-text="Server_ResetParameters_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=216)*




&lt;EMPTY&gt;

### Server_SetOption_Response  {#Server_SetOption_Response data-text="Server_SetOption_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=158)*




&lt;EMPTY&gt;

### Server_SetParameter_Response  {#Server_SetParameter_Response data-text="Server_SetParameter_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=173)*




&lt;EMPTY&gt;

### Server_StartServing_Response  {#Server_StartServing_Response data-text="Server_StartServing_Response"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=111)*




&lt;EMPTY&gt;



## **ENUMS**

### MessageType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MessageType}
Type: <code>uint8</code>

*Defined in [fuchsia.net.dhcp/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=57)*

<p>The type of DHCP message. The DHCP protocol requires that all messages identify
their type by including the MessageType option. These values are specified
in https://tools.ietf.org/html/rfc2132#section-9.6.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MessageType.DHCPDISCOVER">
            <td><code>DHCPDISCOVER</code></td>
            <td><code>1</code></td>
            <td><p>A DHCP Discover message.</p>

</td>
        </tr><tr id="MessageType.DHCPOFFER">
            <td><code>DHCPOFFER</code></td>
            <td><code>2</code></td>
            <td><p>A DHCP Offer message.</p>

</td>
        </tr><tr id="MessageType.DHCPREQUEST">
            <td><code>DHCPREQUEST</code></td>
            <td><code>3</code></td>
            <td><p>A DHCP Request message.</p>

</td>
        </tr><tr id="MessageType.DHCPDECLINE">
            <td><code>DHCPDECLINE</code></td>
            <td><code>4</code></td>
            <td><p>A DHCP Decline message.</p>

</td>
        </tr><tr id="MessageType.DHCPACK">
            <td><code>DHCPACK</code></td>
            <td><code>5</code></td>
            <td><p>A DHCP Ack message.</p>

</td>
        </tr><tr id="MessageType.DHCPNAK">
            <td><code>DHCPNAK</code></td>
            <td><code>6</code></td>
            <td><p>A DHCP Nak message;</p>

</td>
        </tr><tr id="MessageType.DHCPRELEASE">
            <td><code>DHCPRELEASE</code></td>
            <td><code>7</code></td>
            <td><p>A DHCP Release message;</p>

</td>
        </tr><tr id="MessageType.DHCPINFORM">
            <td><code>DHCPINFORM</code></td>
            <td><code>8</code></td>
            <td><p>A DHCP Inform message.</p>

</td>
        </tr></table>

### OptionCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OptionCode}
Type: <code>uint32</code>

*Defined in [fuchsia.net.dhcp/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=339)*

<p>The code of a DHCP option to be retrieved by Server.GetOption(). The code
values are from https://tools.ietf.org/html/rfc2132 and the enum variants
have been listed in the order they are presented in the RFC.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OptionCode.SUBNET_MASK">
            <td><code>SUBNET_MASK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TIME_OFFSET">
            <td><code>TIME_OFFSET</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ROUTER">
            <td><code>ROUTER</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TIME_SERVER">
            <td><code>TIME_SERVER</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NAME_SERVER">
            <td><code>NAME_SERVER</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DOMAIN_NAME_SERVER">
            <td><code>DOMAIN_NAME_SERVER</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.LOG_SERVER">
            <td><code>LOG_SERVER</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.COOKIE_SERVER">
            <td><code>COOKIE_SERVER</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.LPR_SERVER">
            <td><code>LPR_SERVER</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.IMPRESS_SERVER">
            <td><code>IMPRESS_SERVER</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.RESOURCE_LOCATION_SERVER">
            <td><code>RESOURCE_LOCATION_SERVER</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.HOST_NAME">
            <td><code>HOST_NAME</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.BOOT_FILE_SIZE">
            <td><code>BOOT_FILE_SIZE</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.MERIT_DUMP_FILE">
            <td><code>MERIT_DUMP_FILE</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DOMAIN_NAME">
            <td><code>DOMAIN_NAME</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.SWAP_SERVER">
            <td><code>SWAP_SERVER</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ROOT_PATH">
            <td><code>ROOT_PATH</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.EXTENSIONS_PATH">
            <td><code>EXTENSIONS_PATH</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.IP_FORWARDING">
            <td><code>IP_FORWARDING</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NON_LOCAL_SOURCE_ROUTING">
            <td><code>NON_LOCAL_SOURCE_ROUTING</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.POLICY_FILTER">
            <td><code>POLICY_FILTER</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.MAX_DATAGRAM_REASSEMBLY_SIZE">
            <td><code>MAX_DATAGRAM_REASSEMBLY_SIZE</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DEFAULT_IP_TTL">
            <td><code>DEFAULT_IP_TTL</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.PATH_MTU_AGING_TIMEOUT">
            <td><code>PATH_MTU_AGING_TIMEOUT</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.PATH_MTU_PLATEAU_TABLE">
            <td><code>PATH_MTU_PLATEAU_TABLE</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.INTERFACE_MTU">
            <td><code>INTERFACE_MTU</code></td>
            <td><code>26</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ALL_SUBNETS_LOCAL">
            <td><code>ALL_SUBNETS_LOCAL</code></td>
            <td><code>27</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.BROADCAST_ADDRESS">
            <td><code>BROADCAST_ADDRESS</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.PERFORM_MASK_DISCOVERY">
            <td><code>PERFORM_MASK_DISCOVERY</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.MASK_SUPPLIER">
            <td><code>MASK_SUPPLIER</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.PERFORM_ROUTER_DISCOVERY">
            <td><code>PERFORM_ROUTER_DISCOVERY</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ROUTER_SOLICITATION_ADDRESS">
            <td><code>ROUTER_SOLICITATION_ADDRESS</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.STATIC_ROUTE">
            <td><code>STATIC_ROUTE</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TRAILER_ENCAPSULATION">
            <td><code>TRAILER_ENCAPSULATION</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ARP_CACHE_TIMEOUT">
            <td><code>ARP_CACHE_TIMEOUT</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.ETHERNET_ENCAPSULATION">
            <td><code>ETHERNET_ENCAPSULATION</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TCP_DEFAULT_TTL">
            <td><code>TCP_DEFAULT_TTL</code></td>
            <td><code>37</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TCP_KEEPALIVE_INTERVAL">
            <td><code>TCP_KEEPALIVE_INTERVAL</code></td>
            <td><code>38</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TCP_KEEPALIVE_GARBAGE">
            <td><code>TCP_KEEPALIVE_GARBAGE</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETWORK_INFORMATION_SERVICE_DOMAIN">
            <td><code>NETWORK_INFORMATION_SERVICE_DOMAIN</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETWORK_INFORMATION_SERVERS">
            <td><code>NETWORK_INFORMATION_SERVERS</code></td>
            <td><code>41</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETWORK_TIME_PROTOCOL_SERVERS">
            <td><code>NETWORK_TIME_PROTOCOL_SERVERS</code></td>
            <td><code>42</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.VENDOR_SPECIFIC_INFORMATION">
            <td><code>VENDOR_SPECIFIC_INFORMATION</code></td>
            <td><code>43</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETBIOS_OVER_TCPIP_NAME_SERVER">
            <td><code>NETBIOS_OVER_TCPIP_NAME_SERVER</code></td>
            <td><code>44</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETBIOS_OVER_TCPIP_DATAGRAM_DISTRIBUTION_SERVER">
            <td><code>NETBIOS_OVER_TCPIP_DATAGRAM_DISTRIBUTION_SERVER</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETBIOS_OVER_TCPIP_NODE_TYPE">
            <td><code>NETBIOS_OVER_TCPIP_NODE_TYPE</code></td>
            <td><code>46</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETBIOS_OVER_TCPIP_SCOPE">
            <td><code>NETBIOS_OVER_TCPIP_SCOPE</code></td>
            <td><code>47</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.X_WINDOW_SYSTEM_FONT_SERVER">
            <td><code>X_WINDOW_SYSTEM_FONT_SERVER</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.X_WINDOW_SYSTEM_DISPLAY_MANAGER">
            <td><code>X_WINDOW_SYSTEM_DISPLAY_MANAGER</code></td>
            <td><code>49</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETWORK_INFORMATION_SERVICE_PLUS_DOMAIN">
            <td><code>NETWORK_INFORMATION_SERVICE_PLUS_DOMAIN</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NETWORK_INFORMATION_SERVICE_PLUS_SERVERS">
            <td><code>NETWORK_INFORMATION_SERVICE_PLUS_SERVERS</code></td>
            <td><code>65</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.MOBILE_IP_HOME_AGENT">
            <td><code>MOBILE_IP_HOME_AGENT</code></td>
            <td><code>68</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.SMTP_SERVER">
            <td><code>SMTP_SERVER</code></td>
            <td><code>69</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.POP3_SERVER">
            <td><code>POP3_SERVER</code></td>
            <td><code>70</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.NNTP_SERVER">
            <td><code>NNTP_SERVER</code></td>
            <td><code>71</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DEFAULT_WWW_SERVER">
            <td><code>DEFAULT_WWW_SERVER</code></td>
            <td><code>72</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DEFAULT_FINGER_SERVER">
            <td><code>DEFAULT_FINGER_SERVER</code></td>
            <td><code>73</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.DEFAULT_IRC_SERVER">
            <td><code>DEFAULT_IRC_SERVER</code></td>
            <td><code>74</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.STREETTALK_SERVER">
            <td><code>STREETTALK_SERVER</code></td>
            <td><code>75</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.STREETTALK_DIRECTORY_ASSISTANCE_SERVER">
            <td><code>STREETTALK_DIRECTORY_ASSISTANCE_SERVER</code></td>
            <td><code>76</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.OPTION_OVERLOAD">
            <td><code>OPTION_OVERLOAD</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.TFTP_SERVER_NAME">
            <td><code>TFTP_SERVER_NAME</code></td>
            <td><code>66</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.BOOTFILE_NAME">
            <td><code>BOOTFILE_NAME</code></td>
            <td><code>67</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.MAX_DHCP_MESSAGE_SIZE">
            <td><code>MAX_DHCP_MESSAGE_SIZE</code></td>
            <td><code>57</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.RENEWAL_TIME_VALUE">
            <td><code>RENEWAL_TIME_VALUE</code></td>
            <td><code>58</code></td>
            <td>
</td>
        </tr><tr id="OptionCode.REBINDING_TIME_VALUE">
            <td><code>REBINDING_TIME_VALUE</code></td>
            <td><code>59</code></td>
            <td>
</td>
        </tr></table>

### OptionOverloadValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OptionOverloadValue}
Type: <code>uint8</code>

*Defined in [fuchsia.net.dhcp/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=32)*

<p>A indication of which DHCP message field should be used to store additional options.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OptionOverloadValue.FILE">
            <td><code>FILE</code></td>
            <td><code>1</code></td>
            <td><p>The file DHCP field.</p>

</td>
        </tr><tr id="OptionOverloadValue.SNAME">
            <td><code>SNAME</code></td>
            <td><code>2</code></td>
            <td><p>The sname DHCP field.</p>

</td>
        </tr><tr id="OptionOverloadValue.BOTH">
            <td><code>BOTH</code></td>
            <td><code>3</code></td>
            <td><p>Both file and sname DHCP fields.</p>

</td>
        </tr></table>

### ParameterName [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ParameterName}
Type: <code>uint32</code>

*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=90)*

<p>The name of the Parameter to be retrieved by Server.GetParameter().</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ParameterName.IP_ADDRS">
            <td><code>IP_ADDRS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.ADDRESS_POOL">
            <td><code>ADDRESS_POOL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.LEASE_LENGTH">
            <td><code>LEASE_LENGTH</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.PERMITTED_MACS">
            <td><code>PERMITTED_MACS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.STATICALLY_ASSIGNED_ADDRS">
            <td><code>STATICALLY_ASSIGNED_ADDRS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.ARP_PROBE">
            <td><code>ARP_PROBE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ParameterName.BOUND_DEVICE_NAMES">
            <td><code>BOUND_DEVICE_NAMES</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### AddressPool  {#AddressPool data-text="AddressPool"}


*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=35)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AddressPool.prefix_length">
            <td>1</td>
            <td><code>prefix_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The prefix length (in bits) of the address pool's subnet mask.</p>

</td>
        </tr><tr id="AddressPool.range_start">
            <td>2</td>
            <td><code>range_start</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The starting address, inclusive, of the range of addresses which the
DHCP server will lease to clients.</p>

</td>
        </tr><tr id="AddressPool.range_stop">
            <td>3</td>
            <td><code>range_stop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The ending address, inclusive, of the range of addresses which the
server will lease to clients.</p>

</td>
        </tr></table>

### LeaseLength  {#LeaseLength data-text="LeaseLength"}


*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=46)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="LeaseLength.default">
            <td>1</td>
            <td><code>default</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The default lease length to be issued to clients. This field must
have a value.</p>

</td>
        </tr><tr id="LeaseLength.max">
            <td>2</td>
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The maximum lease length value which the server will issue to
clients who have requested a specific lease length. If omitted, the
max lease length is equivalent to the default lease length.</p>

</td>
        </tr></table>

### StaticAssignment  {#StaticAssignment data-text="StaticAssignment"}


*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=67)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StaticAssignment.host">
            <td>1</td>
            <td><code>host</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>The MAC address of the host or device which will have the static IP
address assignment.</p>

</td>
        </tr><tr id="StaticAssignment.assigned_addr">
            <td>2</td>
            <td><code>assigned_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The IP address which the host or device will always be assigned the
server.</p>

</td>
        </tr></table>



## **UNIONS**

### Client_Start_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Client_Start_Result data-text="Client_Start_Result"}
*Defined in [fuchsia.net.dhcp/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/client.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Client_Start_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Client_Start_Response'>Client_Start_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Client_Start_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Client_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Client_Stop_Result data-text="Client_Stop_Result"}
*Defined in [fuchsia.net.dhcp/client.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/client.fidl;l=27)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Client_Stop_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Client_Stop_Response'>Client_Stop_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Client_Stop_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Option [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Option data-text="Option"}
*Defined in [fuchsia.net.dhcp/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=92)*

<p>A generic representation of client configuration parameters and DHCP settings. Options are the
mechanism by which the DHCP protocol communicates configuration parameters from a repository on
a DHCP server to DHCP clients, or by which DHCP clients and servers communicate data relevant to
a DHCP transaction.
All DHCP option values must have a length which can fit within a single byte, i.e. less than 256.
Options for which there is no reasonable administrator-configurable value have been omitted
from this xunion. The omitted options are:</p>
<ul>
<li>Pad - never has a value</li>
<li>End - never has a value</li>
<li>RequestedIpAddress - value always selected by the DHCP client.</li>
<li>DhcpMessageType - value always determined by state of transaction between DHCP client and server.</li>
<li>ServerIdentifier - value always determined by address to which the server is bound.</li>
<li>ParameterRequestList - value always selected by the DHCP client.</li>
<li>Message - value determined in response to runtime error.</li>
<li>VendorClassIdentifer - value always selected by the DHCP client.</li>
<li>ClientIdentifier - value always selected by the DHCP client.</li>
</ul>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Option.subnet_mask">
            <td>1</td>
            <td><code>subnet_mask</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>A 32-bit IPv4 subnet mask.</p>

</td>
        </tr><tr id="Option.time_offset">
            <td>2</td>
            <td><code>time_offset</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The client's offset from UTC in seconds. A positive offset is east of the zero meridian, and
a negative offset is west of the zero meridian.</p>

</td>
        </tr><tr id="Option.router">
            <td>3</td>
            <td><code>router</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of the routers in a client's subnet, listed in order of preference.</p>

</td>
        </tr><tr id="Option.time_server">
            <td>4</td>
            <td><code>time_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of time servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.name_server">
            <td>5</td>
            <td><code>name_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of IEN 116 Name servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.domain_name_server">
            <td>6</td>
            <td><code>domain_name_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Domain Name System servers available to the client, in order of preference;</p>

</td>
        </tr><tr id="Option.log_server">
            <td>7</td>
            <td><code>log_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of MIT-LCS UDP Log servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.cookie_server">
            <td>8</td>
            <td><code>cookie_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of RFC 865 Cookie servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.lpr_server">
            <td>9</td>
            <td><code>lpr_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of RFC 1179 Line Printer servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.impress_server">
            <td>10</td>
            <td><code>impress_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Imagen Impress servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.resource_location_server">
            <td>11</td>
            <td><code>resource_location_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of RFC 887 Resource Location servers available to the client, in order of preference.</p>

</td>
        </tr><tr id="Option.host_name">
            <td>12</td>
            <td><code>host_name</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The host name of the client, which may or may not be qualified with the local domain name.</p>

</td>
        </tr><tr id="Option.boot_file_size">
            <td>13</td>
            <td><code>boot_file_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The size of the client's default boot image in 512-octet blocks.</p>

</td>
        </tr><tr id="Option.merit_dump_file">
            <td>14</td>
            <td><code>merit_dump_file</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The path name to the client's core dump in the event the client crashes.</p>

</td>
        </tr><tr id="Option.domain_name">
            <td>15</td>
            <td><code>domain_name</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The client's domain name for use in resolving hostnames in the DNS.</p>

</td>
        </tr><tr id="Option.swap_server">
            <td>16</td>
            <td><code>swap_server</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The address of the client's swap server.</p>

</td>
        </tr><tr id="Option.root_path">
            <td>17</td>
            <td><code>root_path</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The path name to the client's root disk.</p>

</td>
        </tr><tr id="Option.extensions_path">
            <td>18</td>
            <td><code>extensions_path</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The path name to a TFTP-retrievable file. This file contains data which can be interpreted
as the BOOTP vendor-extension field. Unlike the BOOTP vendor-extension field, this file has
an unconstrained length and any references to Tag 18 are ignored.</p>

</td>
        </tr><tr id="Option.ip_forwarding">
            <td>19</td>
            <td><code>ip_forwarding</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag which will enabled IP layer packet forwarding when true.</p>

</td>
        </tr><tr id="Option.non_local_source_routing">
            <td>20</td>
            <td><code>non_local_source_routing</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag which will enable forwarding of IP packets with non-local source routes.</p>

</td>
        </tr><tr id="Option.policy_filter">
            <td>21</td>
            <td><code>policy_filter</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>Policy filters for non-local source routing.
A list of IP Address and Subnet Mask pairs. If an incoming source-routed packet has a
next-hop that does not match one of these pairs, then the packet will be dropped.</p>

</td>
        </tr><tr id="Option.max_datagram_reassembly_size">
            <td>22</td>
            <td><code>max_datagram_reassembly_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum sized datagram that the client should be able to reassemble, in octets. The
minimum legal value is 576.</p>

</td>
        </tr><tr id="Option.default_ip_ttl">
            <td>23</td>
            <td><code>default_ip_ttl</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The default time-to-live to use on outgoing IP datagrams. The value must be between 1 and
255.</p>

</td>
        </tr><tr id="Option.path_mtu_aging_timeout">
            <td>24</td>
            <td><code>path_mtu_aging_timeout</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The timeout to be used when aging Path MTU values by the mechanism in RFC 1191.</p>

</td>
        </tr><tr id="Option.path_mtu_plateau_table">
            <td>25</td>
            <td><code>path_mtu_plateau_table</code></td>
            <td>
                <code>vector&lt;uint16&gt;[127]</code>
            </td>
            <td><p>Table of MTU sizes for Path MTU Discovery.
A list of MTU sizes, ordered from smallest to largest. The smallest value cannot be smaller
than 68.</p>

</td>
        </tr><tr id="Option.interface_mtu">
            <td>26</td>
            <td><code>interface_mtu</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The MTU for the client's interface. Minimum value of 68.</p>

</td>
        </tr><tr id="Option.all_subnets_local">
            <td>27</td>
            <td><code>all_subnets_local</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag indicating if all subents of the IP network to which the client is connected have the
same MTU.</p>

</td>
        </tr><tr id="Option.broadcast_address">
            <td>28</td>
            <td><code>broadcast_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The broadcast address of the client's subnet. Legal values are defined in RFC 1122.</p>

</td>
        </tr><tr id="Option.perform_mask_discovery">
            <td>29</td>
            <td><code>perform_mask_discovery</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag indicating whether the client should perform subnet mask discovery via ICMP.</p>

</td>
        </tr><tr id="Option.mask_supplier">
            <td>30</td>
            <td><code>mask_supplier</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag indicating whether the client should respond to subnet mask discovery requests via
ICMP.</p>

</td>
        </tr><tr id="Option.perform_router_discovery">
            <td>31</td>
            <td><code>perform_router_discovery</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag indicating whether the client should solicit routers using Router Discovery as
defined in RFC 1256.</p>

</td>
        </tr><tr id="Option.router_solicitation_address">
            <td>32</td>
            <td><code>router_solicitation_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a></code>
            </td>
            <td><p>The address to which the client should transmit Router Solicitation requests.</p>

</td>
        </tr><tr id="Option.static_route">
            <td>33</td>
            <td><code>static_route</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>Static Routes which the host should put in its routing cache.
A list of Destination address/Next-hop address pairs defining static routes for the client's
routing table. The routes should be listed in descending order of priority. It is illegal
to use 0.0.0.0 as the destination in a static route.</p>

</td>
        </tr><tr id="Option.trailer_encapsulation">
            <td>34</td>
            <td><code>trailer_encapsulation</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag specifying whether the client negotiate the use of trailers when using ARP, per RFC
893.</p>

</td>
        </tr><tr id="Option.arp_cache_timeout">
            <td>35</td>
            <td><code>arp_cache_timeout</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The timeout for ARP cache entries.</p>

</td>
        </tr><tr id="Option.ethernet_encapsulation">
            <td>36</td>
            <td><code>ethernet_encapsulation</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag specifying that the client should use Ethernet v2 encapsulation when false, and IEEE
802.3 encapsulation when true.</p>

</td>
        </tr><tr id="Option.tcp_default_ttl">
            <td>37</td>
            <td><code>tcp_default_ttl</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The default time-to-live that the client should use for outgoing TCP segments. The minimum
value is 1.</p>

</td>
        </tr><tr id="Option.tcp_keepalive_interval">
            <td>38</td>
            <td><code>tcp_keepalive_interval</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The interval the client should wait before sending a TCP keepalive message. A
value of 0 indicates that the client should not send keepalive messages unless specifically
requested by an application.</p>

</td>
        </tr><tr id="Option.tcp_keepalive_garbage">
            <td>39</td>
            <td><code>tcp_keepalive_garbage</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>A flag specifying whether the client should send TCP keepalive messages with an octet of
garbage for compatibility with older implementations.</p>

</td>
        </tr><tr id="Option.network_information_service_domain">
            <td>40</td>
            <td><code>network_information_service_domain</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The name of the client's Network Information Service domain.</p>

</td>
        </tr><tr id="Option.network_information_servers">
            <td>41</td>
            <td><code>network_information_servers</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Network Information Service server addresses available to the client, listed in
order of preference.</p>

</td>
        </tr><tr id="Option.network_time_protocol_servers">
            <td>42</td>
            <td><code>network_time_protocol_servers</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Network Time Protocol (NTP) server addresses available to the client, listed in
order of preference.</p>

</td>
        </tr><tr id="Option.vendor_specific_information">
            <td>43</td>
            <td><code>vendor_specific_information</code></td>
            <td>
                <code>vector&lt;uint8&gt;[255]</code>
            </td>
            <td><p>An opaque object of octets for exchanging vendor-specific information.</p>

</td>
        </tr><tr id="Option.netbios_over_tcpip_name_server">
            <td>44</td>
            <td><code>netbios_over_tcpip_name_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of NetBIOS name server addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.netbios_over_tcpip_datagram_distribution_server">
            <td>45</td>
            <td><code>netbios_over_tcpip_datagram_distribution_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of NetBIOS datagram distribution servers available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.netbios_over_tcpip_node_type">
            <td>46</td>
            <td><code>netbios_over_tcpip_node_type</code></td>
            <td>
                <code><a class='link' href='#NodeTypes'>NodeTypes</a></code>
            </td>
            <td><p>The NetBIOS node type which should be used by the client.</p>

</td>
        </tr><tr id="Option.netbios_over_tcpip_scope">
            <td>47</td>
            <td><code>netbios_over_tcpip_scope</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The NetBIOS over TCP/IP scope parameter, as defined in RFC 1001, for the client.</p>

</td>
        </tr><tr id="Option.x_window_system_font_server">
            <td>48</td>
            <td><code>x_window_system_font_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of X Window System Font server addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.x_window_system_display_manager">
            <td>49</td>
            <td><code>x_window_system_display_manager</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of X Window System Display Manager system addresses available to the client, listed
in order of preference.</p>

</td>
        </tr><tr id="Option.network_information_service_plus_domain">
            <td>50</td>
            <td><code>network_information_service_plus_domain</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The name of the client's Network Information System+ domain.</p>

</td>
        </tr><tr id="Option.network_information_service_plus_servers">
            <td>51</td>
            <td><code>network_information_service_plus_servers</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Network Information System+ server addresses available to the client, listed in
order of preference.</p>

</td>
        </tr><tr id="Option.mobile_ip_home_agent">
            <td>52</td>
            <td><code>mobile_ip_home_agent</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of mobile IP home agent addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.smtp_server">
            <td>53</td>
            <td><code>smtp_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Simple Mail Transport Protocol (SMTP) server address available to the client,
listed in order of preference.</p>

</td>
        </tr><tr id="Option.pop3_server">
            <td>54</td>
            <td><code>pop3_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Post Office Protocol (POP3) server addresses available to the client, listed in
order of preference.</p>

</td>
        </tr><tr id="Option.nntp_server">
            <td>55</td>
            <td><code>nntp_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list Network News Transport Protocol (NNTP) server addresses available to the client,
listed in order of preference.</p>

</td>
        </tr><tr id="Option.default_www_server">
            <td>56</td>
            <td><code>default_www_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of default World Wide Web (WWW) server addresses available to the client, listed in
order of preference.</p>

</td>
        </tr><tr id="Option.default_finger_server">
            <td>57</td>
            <td><code>default_finger_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of default Finger server addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.default_irc_server">
            <td>58</td>
            <td><code>default_irc_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of Internet Relay Chat server addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.streettalk_server">
            <td>59</td>
            <td><code>streettalk_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of StreetTalk server addresses available to the client, listed in order of
preference.</p>

</td>
        </tr><tr id="Option.streettalk_directory_assistance_server">
            <td>60</td>
            <td><code>streettalk_directory_assistance_server</code></td>
            <td>
                <code><a class='link' href='#Addresses'>Addresses</a></code>
            </td>
            <td><p>A list of StreetTalk Directory Assistance server addresses available to the client, listed
in order of preference.</p>

</td>
        </tr><tr id="Option.option_overload">
            <td>61</td>
            <td><code>option_overload</code></td>
            <td>
                <code><a class='link' href='#OptionOverloadValue'>OptionOverloadValue</a></code>
            </td>
            <td><p>An option specifying whether the <code>sname</code>, <code>file</code>, or both fields have been overloaded to
carry DHCP options. If this option is present, the client interprets the additional fields
after it concludes interpreting standard option fields.</p>

</td>
        </tr><tr id="Option.tftp_server_name">
            <td>62</td>
            <td><code>tftp_server_name</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The TFTP server name available to the client. This option should be used when the <code>sname</code>
field has been overloaded to carry options.</p>

</td>
        </tr><tr id="Option.bootfile_name">
            <td>63</td>
            <td><code>bootfile_name</code></td>
            <td>
                <code><a class='link' href='#AsciiString'>AsciiString</a></code>
            </td>
            <td><p>The bootfile name for the client. This option should be used when the <code>file</code> field has been
overloaded to carry options.</p>

</td>
        </tr><tr id="Option.max_dhcp_message_size">
            <td>64</td>
            <td><code>max_dhcp_message_size</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>The maximum length in octets of a DHCP message that the participant is willing to accept.
The minimum value is 576.</p>

</td>
        </tr><tr id="Option.renewal_time_value">
            <td>65</td>
            <td><code>renewal_time_value</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The time interval after address assignment at which the client will transition
to the Renewing state.</p>

</td>
        </tr><tr id="Option.rebinding_time_value">
            <td>66</td>
            <td><code>rebinding_time_value</code></td>
            <td>
                <code><a class='link' href='#Duration'>Duration</a></code>
            </td>
            <td><p>The time interval after address assignment at which the client will transition
to the Rebinding state.</p>

</td>
        </tr></table>

### Parameter [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Parameter data-text="Parameter"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=10)*

<p>The configurable server parameters.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Parameter.ip_addrs">
            <td>1</td>
            <td><code>ip_addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv4Address'>Ipv4Address</a>&gt;[256]</code>
            </td>
            <td><p>The IP addresses to which the server is bound. The vector bound has been
arbitrarily selected as a generous upper limit.</p>

</td>
        </tr><tr id="Parameter.address_pool">
            <td>2</td>
            <td><code>address_pool</code></td>
            <td>
                <code><a class='link' href='#AddressPool'>AddressPool</a></code>
            </td>
            <td><p>The pool of addresses managed by a DHCP server and from which leases are
supplied.</p>
<p>The pool is valid iff all of the following are true:</p>
<ol>
<li>All fields are present.</li>
<li>The stop address is larger than the start address.</li>
<li>The prefix length is large enough to fit the full range of
addresses.</li>
</ol>
<p>For example, a pool of 4 addresses with a 24 bit subnet mask could be
specified as:
{
prefix_length: 24,
range_start: 192.168.1.2,
range_stop: 192.168.1.5,
}</p>
<p>Changing the address pool will not cancel existing leases because the
DHCP protocol does not provide a mechanism for doing so. Administrators
should take care when changing the address pool for a server with active
leases.</p>

</td>
        </tr><tr id="Parameter.lease">
            <td>3</td>
            <td><code>lease</code></td>
            <td>
                <code><a class='link' href='#LeaseLength'>LeaseLength</a></code>
            </td>
            <td><p>The duration of leases offered by the server.</p>

</td>
        </tr><tr id="Parameter.permitted_macs">
            <td>4</td>
            <td><code>permitted_macs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a>&gt;[256]</code>
            </td>
            <td><p>The client MAC addresses which the server will issue leases to. By
default, the server will not have a permitted MAC list, in which case it
will attempt to issue a lease to every client which requests one. If
permitted_macs has a non-zero length then the server will only respond
to lease requests from clients with  MAC in the list. The vector bound
has been arbitrarily selected as a generous upper limit.</p>

</td>
        </tr><tr id="Parameter.statically_assigned_addrs">
            <td>5</td>
            <td><code>statically_assigned_addrs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StaticAssignment'>StaticAssignment</a>&gt;[256]</code>
            </td>
            <td><p>Addresses statically assigned to specific hosts or devices. Typically, a
network administrator will statically assign addresses to always-on
network devices which should always have the same IP address, such as
network printers. The vector bound has been arbitrarily selected as a
generous upper limit.</p>

</td>
        </tr><tr id="Parameter.arp_probe">
            <td>6</td>
            <td><code>arp_probe</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Enables server behavior where the server ARPs an IP address prior to
issuing it in a lease. If the server receives a response, the server
will mark the address as in-use and try again with a different address.</p>

</td>
        </tr><tr id="Parameter.bound_device_names">
            <td>7</td>
            <td><code>bound_device_names</code></td>
            <td>
                <code>vector&lt;string&gt;[256]</code>
            </td>
            <td><p>The names of the interface to which the server will listen. If this
vector is empty, the server will listen on all interfaces and will
process incoming DHCP messages regardless of the interface on which they
arrive. If this vector is not empty, then the server will only listen
for incoming DHCP messages on the named interfaces contained by this
vector. The string and vectors bounds have been arbitrarily selected as
generous upper limits.</p>

</td>
        </tr></table>

### Server_ClearLeases_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_ClearLeases_Result data-text="Server_ClearLeases_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=224)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_ClearLeases_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_ClearLeases_Response'>Server_ClearLeases_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_ClearLeases_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_GetOption_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_GetOption_Result data-text="Server_GetOption_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=135)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_GetOption_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_GetOption_Response'>Server_GetOption_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_GetOption_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_GetParameter_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_GetParameter_Result data-text="Server_GetParameter_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=146)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_GetParameter_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_GetParameter_Response'>Server_GetParameter_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_GetParameter_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_ListOptions_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_ListOptions_Result data-text="Server_ListOptions_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=184)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_ListOptions_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_ListOptions_Response'>Server_ListOptions_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_ListOptions_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_ListParameters_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_ListParameters_Result data-text="Server_ListParameters_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=197)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_ListParameters_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_ListParameters_Response'>Server_ListParameters_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_ListParameters_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_ResetOptions_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_ResetOptions_Result data-text="Server_ResetOptions_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=205)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_ResetOptions_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_ResetOptions_Response'>Server_ResetOptions_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_ResetOptions_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_ResetParameters_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_ResetParameters_Result data-text="Server_ResetParameters_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=216)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_ResetParameters_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_ResetParameters_Response'>Server_ResetParameters_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_ResetParameters_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_SetOption_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_SetOption_Result data-text="Server_SetOption_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=158)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_SetOption_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_SetOption_Response'>Server_SetOption_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_SetOption_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_SetParameter_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_SetParameter_Result data-text="Server_SetParameter_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=173)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_SetParameter_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_SetParameter_Response'>Server_SetParameter_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_SetParameter_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Server_StartServing_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Server_StartServing_Result data-text="Server_StartServing_Result"}
*Defined in [fuchsia.net.dhcp/server.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/server.fidl;l=111)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Server_StartServing_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Server_StartServing_Response'>Server_StartServing_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Server_StartServing_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### NodeTypes [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NodeTypes}
Type: <code>uint8</code>

*Defined in [fuchsia.net.dhcp/options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=43)*

<p>A NetBIOS over TCP/IP node type as defined in RFC 1001/1002. This bitflag is for use with the
NetBiosOverTcpipNodeType option.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NodeTypes.B_NODE">
            <td>B_NODE</td>
            <td>1</td>
            <td><p>A B node type.</p>

</td>
        </tr><tr id="NodeTypes.P_NODE">
            <td>P_NODE</td>
            <td>2</td>
            <td><p>A P node type.</p>

</td>
        </tr><tr id="NodeTypes.M_NODE">
            <td>M_NODE</td>
            <td>4</td>
            <td><p>A M node type.</p>

</td>
        </tr><tr id="NodeTypes.H_NODE">
            <td>H_NODE</td>
            <td>8</td>
            <td><p>A H node type.</p>

</td>
        </tr></table>





## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Addresses">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=20">Addresses</a></td>
            <td>
                <code>vector</code>[<code>63</code>]</td>
            <td><p>A DHCP option field of IP addresses.</p>
<p>Per https://tools.ietf.org/html/rfc2132#section-2:</p>
<p>All other options are variable-length with a length octet following the tag octet.</p>
<p>The maximum length is given by 0xFF/sizeof(<a class='link' href='#fuchsia.net.Ipv4Address'>fuchsia.net.Ipv4Address</a>).</p>

</td>
        </tr><tr id="AsciiString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=29">AsciiString</a></td>
            <td>
                <code>string</code>[<code>255</code>]</td>
            <td><p>A DHCP option field of ASCII characters.</p>
<p>Per https://tools.ietf.org/html/rfc2132#section-2:</p>
<p>All other options are variable-length with a length octet following the tag octet.</p>
<p>Valid iff it consists of characters from the ASCII character set.</p>

</td>
        </tr><tr id="Duration">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.dhcp/options.fidl;l=11">Duration</a></td>
            <td>
                <code>uint32</code></td>
            <td><p>A DHCP duration value, in seconds. As specified in
https://tools.ietf.org/html/rfc2131#section-3.3, DHCP duration values are
relative times.</p>

</td>
        </tr></table>

