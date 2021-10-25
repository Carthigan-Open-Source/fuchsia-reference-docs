<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.filter



## **PROTOCOLS**

## Filter {#Filter}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=13)*

<p>A protocol for filtering TCP/IP traffic and Network Address Translation.</p>


### DisableInterface {#Filter.DisableInterface}

<p>Disable the filter on a specific interface.</p>
<p>The filter is disabled by default. If the filter is already disabled,
no error is returned.</p>
<ul>
<li>request <code>id</code> The id of the network interface.</li>
</ul>
<ul>
<li>error Reports <code>NOT_FOUND</code> if <code>id</code> is not a valid interface.</li>
</ul>


#### Request {#Filter.DisableInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Filter.DisableInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_DisableInterface_Result'>Filter_DisableInterface_Result</a></code>
            </td>
        </tr></table>

### EnableInterface {#Filter.EnableInterface}

<p>Enable the filter on a specific interface.</p>
<p>The filter is disabled by default. If the filter is already enabled,
no error is returned.</p>
<ul>
<li>request <code>id</code> The id of the network interface.</li>
</ul>
<ul>
<li>error Reports <code>NOT_FOUND</code> if <code>id</code> is not a valid interface.</li>
</ul>


#### Request {#Filter.EnableInterface_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr></table>


#### Response {#Filter.EnableInterface_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_EnableInterface_Result'>Filter_EnableInterface_Result</a></code>
            </td>
        </tr></table>

### GetNatRules {#Filter.GetNatRules}

<p>GetNatRules gets the current NAT rules.</p>
<ul>
<li>response <code>rules</code> The current NAT rules.</li>
<li>response <code>generation</code> The generation number associated with the current
NAT rules.</li>
</ul>


#### Request {#Filter.GetNatRules_Request}
&lt;EMPTY&gt;


#### Response {#Filter.GetNatRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_GetNatRules_Result'>Filter_GetNatRules_Result</a></code>
            </td>
        </tr></table>

### GetRdrRules {#Filter.GetRdrRules}

<p>GetRdrRules gets the current RDR rules.</p>
<ul>
<li>response <code>rules</code> The current RDR rules.</li>
<li>response <code>generation</code> The generation number associated with the current
RDR rules.</li>
</ul>


#### Request {#Filter.GetRdrRules_Request}
&lt;EMPTY&gt;


#### Response {#Filter.GetRdrRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRdrRules_Result'>Filter_GetRdrRules_Result</a></code>
            </td>
        </tr></table>

### GetRules {#Filter.GetRules}

<p>GetRules gets the current rules. They do not include NAT or RDR rules.
(use GetNatRules or GetRdrRules instead).</p>
<ul>
<li>response <code>rules</code> The current filter rules.</li>
<li>response <code>generation</code> The generation number associated with the current
rules.</li>
</ul>


#### Request {#Filter.GetRules_Request}
&lt;EMPTY&gt;


#### Response {#Filter.GetRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRules_Result'>Filter_GetRules_Result</a></code>
            </td>
        </tr></table>

### UpdateNatRules {#Filter.UpdateNatRules}

<p>UpdateNatRules updates the current NAT rules.</p>
<p>UpdateNatRules takes a generation number that is previously returned from
GetRules. The generation number has to be up-to-date, i.e. it has to
match with the one associated with the current NAT rules. The service will
assign a new generation number to the new NAT rules.</p>
<ul>
<li>request <code>rules</code> The new NAT rules to install.</li>
<li>request <code>generation</code> The generation number previously returned from
GetNATRules.</li>
</ul>
<ul>
<li>error Reports <code>NOT_SUPPORTED</code> if the operation is not supported.</li>
</ul>


#### Request {#Filter.UpdateNatRules_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Nat'>Nat</a>&gt;[128]</code>
            </td>
        </tr><tr>
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Filter.UpdateNatRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateNatRules_Result'>Filter_UpdateNatRules_Result</a></code>
            </td>
        </tr></table>

### UpdateRdrRules {#Filter.UpdateRdrRules}

<p>UpdateRdrRules updates the previous RDR rules with new rules.</p>
<p>UpdateRdrRules takes a generation number that is previously returned from
GetRules. The generation number has to be up-to-date, i.e. it has to
match with the one associated with the current RDR rules. The service will
assign a new generation number to the new RDR rules.</p>
<ul>
<li>request <code>rules</code> The new RDR rules to install.</li>
<li>request <code>generation</code> The generation number previously returned from
GetRDRRules.</li>
</ul>
<ul>
<li>error Reports <code>NOT_SUPPORTED</code> if the operation is not supported.</li>
</ul>


#### Request {#Filter.UpdateRdrRules_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rdr'>Rdr</a>&gt;[128]</code>
            </td>
        </tr><tr>
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Filter.UpdateRdrRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRdrRules_Result'>Filter_UpdateRdrRules_Result</a></code>
            </td>
        </tr></table>

### UpdateRules {#Filter.UpdateRules}

<p>UpdateRules updates the current rules. It does not update NAT or RDR rules
(use UpdateNatRules or UpdateRdrRules instead).</p>
<p>UpdateRules takes a generation number that is previously returned from
GetRules. The generation number has to be up-to-date, i.e. it has to
match with the one associated with the current rules. The service will
assign a new generation number to the new rules.</p>
<ul>
<li>request <code>rules</code> The new filter rules to install.</li>
<li>request <code>generation</code> The generation number previously returned from
GetRules.</li>
</ul>
<ul>
<li>error Reports <code>INTERNAL</code> if the service had an internal error.</li>
<li>error Reports <code>GENERATION_MISMATCH</code> if <code>generation</code> is not the
generation number for the current rules.</li>
<li>error Reports <code>BAD_RULE</code> if <code>rules</code> are not valid.</li>
</ul>


#### Request {#Filter.UpdateRules_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rule'>Rule</a>&gt;[128]</code>
            </td>
        </tr><tr>
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Filter.UpdateRules_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRules_Result'>Filter_UpdateRules_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Filter_DisableInterface_Response  {#Filter_DisableInterface_Response data-text="Filter_DisableInterface_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=36)*




&lt;EMPTY&gt;

### Filter_EnableInterface_Response  {#Filter_EnableInterface_Response data-text="Filter_EnableInterface_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=23)*




&lt;EMPTY&gt;

### Filter_GetNatRules_Response  {#Filter_GetNatRules_Response data-text="Filter_GetNatRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=82)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Filter_GetNatRules_Response.rules">
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Nat'>Nat</a>&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Filter_GetNatRules_Response.generation">
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Filter_GetRdrRules_Response  {#Filter_GetRdrRules_Response data-text="Filter_GetRdrRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=113)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Filter_GetRdrRules_Response.rules">
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rdr'>Rdr</a>&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Filter_GetRdrRules_Response.generation">
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Filter_GetRules_Response  {#Filter_GetRules_Response data-text="Filter_GetRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=46)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Filter_GetRules_Response.rules">
            <td><code>rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rule'>Rule</a>&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Filter_GetRules_Response.generation">
            <td><code>generation</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Filter_UpdateNatRules_Response  {#Filter_UpdateNatRules_Response data-text="Filter_UpdateNatRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=103)*




&lt;EMPTY&gt;

### Filter_UpdateRdrRules_Response  {#Filter_UpdateRdrRules_Response data-text="Filter_UpdateRdrRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=134)*




&lt;EMPTY&gt;

### Filter_UpdateRules_Response  {#Filter_UpdateRules_Response data-text="Filter_UpdateRules_Response"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=71)*




&lt;EMPTY&gt;

### Nat  {#Nat data-text="Nat"}
*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=54)*

<p>NAT is a special rule for Network Address Translation, which rewrites
the address of an outgoing packet.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Nat.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#SocketProtocol'>SocketProtocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Nat.src_subnet">
            <td><code>src_subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Nat.new_src_addr">
            <td><code>new_src_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Nat.nic">
            <td><code>nic</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PortRange  {#PortRange data-text="PortRange"}
*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=29)*

<p>PortRange specifies an inclusive range of port numbers.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PortRange.start">
            <td><code>start</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PortRange.end">
            <td><code>end</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Rdr  {#Rdr data-text="Rdr"}
*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=63)*

<p>RDR is a special rule for Redirector, which forwards an incoming packet
to a machine inside the firewall.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rdr.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#SocketProtocol'>SocketProtocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rdr.dst_addr">
            <td><code>dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rdr.dst_port_range">
            <td><code>dst_port_range</code></td>
            <td>
                <code><a class='link' href='#PortRange'>PortRange</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rdr.new_dst_addr">
            <td><code>new_dst_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rdr.new_dst_port_range">
            <td><code>new_dst_port_range</code></td>
            <td>
                <code><a class='link' href='#PortRange'>PortRange</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rdr.nic">
            <td><code>nic</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Rule  {#Rule data-text="Rule"}
*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=35)*

<p>Rule describes the conditions and the action of a rule.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rule.action">
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.direction">
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#Direction'>Direction</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.proto">
            <td><code>proto</code></td>
            <td>
                <code><a class='link' href='#SocketProtocol'>SocketProtocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.src_subnet">
            <td><code>src_subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.src_subnet_invert_match">
            <td><code>src_subnet_invert_match</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, matches any address that is NOT contained in the subnet.</p>

</td>
            <td>No default</td>
        </tr><tr id="Rule.src_port_range">
            <td><code>src_port_range</code></td>
            <td>
                <code><a class='link' href='#PortRange'>PortRange</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.dst_subnet">
            <td><code>dst_subnet</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Subnet'>Subnet</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.dst_subnet_invert_match">
            <td><code>dst_subnet_invert_match</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, matches any address that is NOT contained in the subnet.</p>

</td>
            <td>No default</td>
        </tr><tr id="Rule.dst_port_range">
            <td><code>dst_port_range</code></td>
            <td>
                <code><a class='link' href='#PortRange'>PortRange</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.nic">
            <td><code>nic</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.log">
            <td><code>log</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rule.keep_state">
            <td><code>keep_state</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Action [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Action}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Action.PASS">
            <td><code>PASS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Action.DROP">
            <td><code>DROP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Action.DROP_RESET">
            <td><code>DROP_RESET</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### Direction [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Direction}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=9)*

<p>Direction is which way (Incoming or Outgoing) a packet is moving in the stack.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Direction.INCOMING">
            <td><code>INCOMING</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Direction.OUTGOING">
            <td><code>OUTGOING</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Filter_DisableInterface_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_DisableInterface_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_DisableInterface_Error.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Filter_EnableInterface_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_EnableInterface_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_EnableInterface_Error.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Filter_GetNatRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_GetNatRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_GetNatRules_Error.RESERVED">
            <td><code>RESERVED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr></table>

### Filter_GetRdrRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_GetRdrRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=116)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_GetRdrRules_Error.RESERVED">
            <td><code>RESERVED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr></table>

### Filter_GetRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_GetRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=49)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_GetRules_Error.RESERVED">
            <td><code>RESERVED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr></table>

### Filter_UpdateNatRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_UpdateNatRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=103)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_UpdateNatRules_Error.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Filter_UpdateRdrRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_UpdateRdrRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=134)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_UpdateRdrRules_Error.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Filter_UpdateRules_Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Filter_UpdateRules_Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=71)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Filter_UpdateRules_Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Filter_UpdateRules_Error.GENERATION_MISMATCH">
            <td><code>GENERATION_MISMATCH</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Filter_UpdateRules_Error.BAD_RULE">
            <td><code>BAD_RULE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### SocketProtocol [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SocketProtocol}
Type: <code>uint32</code>

*Defined in [fuchsia.net.filter/ruleset.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/ruleset.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SocketProtocol.ANY">
            <td><code>ANY</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SocketProtocol.ICMP">
            <td><code>ICMP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SocketProtocol.TCP">
            <td><code>TCP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="SocketProtocol.UDP">
            <td><code>UDP</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="SocketProtocol.ICMPV6">
            <td><code>ICMPV6</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Filter_DisableInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_DisableInterface_Result data-text="Filter_DisableInterface_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_DisableInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_DisableInterface_Response'>Filter_DisableInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_DisableInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_DisableInterface_Error'>Filter_DisableInterface_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_EnableInterface_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_EnableInterface_Result data-text="Filter_EnableInterface_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=23)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_EnableInterface_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_EnableInterface_Response'>Filter_EnableInterface_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_EnableInterface_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_EnableInterface_Error'>Filter_EnableInterface_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_GetNatRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_GetNatRules_Result data-text="Filter_GetNatRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=82)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_GetNatRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_GetNatRules_Response'>Filter_GetNatRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_GetNatRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_GetNatRules_Error'>Filter_GetNatRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_GetRdrRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_GetRdrRules_Result data-text="Filter_GetRdrRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=113)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_GetRdrRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRdrRules_Response'>Filter_GetRdrRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_GetRdrRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRdrRules_Error'>Filter_GetRdrRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_GetRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_GetRules_Result data-text="Filter_GetRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=46)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_GetRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRules_Response'>Filter_GetRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_GetRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_GetRules_Error'>Filter_GetRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_UpdateNatRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_UpdateNatRules_Result data-text="Filter_UpdateNatRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=103)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_UpdateNatRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateNatRules_Response'>Filter_UpdateNatRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_UpdateNatRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateNatRules_Error'>Filter_UpdateNatRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_UpdateRdrRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_UpdateRdrRules_Result data-text="Filter_UpdateRdrRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=134)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_UpdateRdrRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRdrRules_Response'>Filter_UpdateRdrRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_UpdateRdrRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRdrRules_Error'>Filter_UpdateRdrRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Filter_UpdateRules_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Filter_UpdateRules_Result data-text="Filter_UpdateRules_Result"}
*Defined in [fuchsia.net.filter/commands.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=71)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Filter_UpdateRules_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRules_Response'>Filter_UpdateRules_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Filter_UpdateRules_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Filter_UpdateRules_Error'>Filter_UpdateRules_Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_RULES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.filter/commands.fidl;l=9">MAX_RULES</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of rules.</p>

</td>
        </tr>
    
</table>



