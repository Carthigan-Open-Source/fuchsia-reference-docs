<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.broker

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## CurrentLevel {#CurrentLevel}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=226)*
<p>CurrentLevel and RequiredLevel must both be used by all managed
Power Elements as part of the power level handshake with Power Broker:</p>
<ul>
<li>The element operator calls RequiredLevel.Watch to receive the next
required level from Power Broker.</li>
<li>The operator makes the changes necessary to transition to the new
required level.</li>
<li>The operator calls CurrentLevel.Update to inform Power Broker
that it has completed the transition to the new level.
Established via Topology.AddElement.</li>
</ul>


### Update {#CurrentLevel.Update}

<p>Sent by the element on initial startup and whenever there is a change
in power level.</p>



#### Request {#CurrentLevel.Update_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>current_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
        </tr>
</table>


#### Response {#CurrentLevel.Update_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CurrentLevel_Update_Result'>CurrentLevel_Update_Result</a></code>
            </td>
        </tr>
</table>

## ElementControl {#ElementControl}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=151)*
<p>Provides element-scoped access to an element previously added via
Topology.AddElement.</p>


### OpenStatusChannel {#ElementControl.OpenStatusChannel}

<p>Register a new Status channel on which Power Broker will send
read-only updates of the element's current power level. This method
is intended to allow element owners to give read-only access to the
element's current power level to clients by opening and transferring
this channel.</p>



#### Request {#ElementControl.OpenStatusChannel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>


### RegisterDependencyToken {#ElementControl.RegisterDependencyToken}

<p>Register a token which will permit the bearer to add either an
assertive or opportunistic dependency upon this element, depending on
the dependency_type specified.</p>



#### Request {#ElementControl.RegisterDependencyToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
        </tr>
</table>


#### Response {#ElementControl.RegisterDependencyToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementControl_RegisterDependencyToken_Result'>ElementControl_RegisterDependencyToken_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterDependencyToken {#ElementControl.UnregisterDependencyToken}

<p>Unregister a token previously registered via RegisterDependencyToken.</p>



#### Request {#ElementControl.UnregisterDependencyToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
            </td>
        </tr>
</table>


#### Response {#ElementControl.UnregisterDependencyToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementControl_UnregisterDependencyToken_Result'>ElementControl_UnregisterDependencyToken_Result</a></code>
            </td>
        </tr>
</table>

## ElementInfoProvider {#ElementInfoProvider}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=359)*
<p>Provides an interface to retrieve information about PowerElements managed by a component.</p>


### GetElementPowerLevelNames {#ElementInfoProvider.GetElementPowerLevelNames}

<p>Returns mappings of PowerLevels to plaintext names for each element managed
by a component. Returns an error if no mappings can be returned.</p>



#### Request {#ElementInfoProvider.GetElementPowerLevelNames_Request}

&lt;EMPTY&gt;


#### Response {#ElementInfoProvider.GetElementPowerLevelNames_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProvider_GetElementPowerLevelNames_Result'>ElementInfoProvider_GetElementPowerLevelNames_Result</a></code>
            </td>
        </tr>
</table>

### GetStatusEndpoints {#ElementInfoProvider.GetStatusEndpoints}

<p>Returns available Status client endpoints and stable identifiers for each
element managed by a component. Returns an error if no endpoints can be
returned (i.e. no elements were able to implement the Status channel).</p>



#### Request {#ElementInfoProvider.GetStatusEndpoints_Request}

&lt;EMPTY&gt;


#### Response {#ElementInfoProvider.GetStatusEndpoints_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProvider_GetStatusEndpoints_Result'>ElementInfoProvider_GetStatusEndpoints_Result</a></code>
            </td>
        </tr>
</table>

## ElementRunner {#ElementRunner}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=181)*
<p>The runner or operator of an element.
This should be implemented by all element owners.
The client end is passed to Power Broker via ElementSchema.element_runner.
Power Broker calls SetLevel initially, and then whenever the required level
of the element changes.</p>


### SetLevel {#ElementRunner.SetLevel}

<p>Sets the level of the power element.</p>
<p>The server blocks while making the level transition. It returns
once the transition to the new required level is complete.
If the element cannot transition to the new required level and
it cannot retry, the channel will be closed.</p>



#### Request {#ElementRunner.SetLevel_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
        </tr>
</table>


#### Response {#ElementRunner.SetLevel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementRunner_SetLevel_Result'>ElementRunner_SetLevel_Result</a></code>
            </td>
        </tr>
</table>

## LeaseControl {#LeaseControl}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=298)*
<p>Provides lease-scoped access to actions that can be taken on a lease
previously acquired via Lessor.Lease. Closing this control channel drops
the lease.
TODO(https://fxbug.dev/339474151): Switch from a protocol to an eventpair.</p>


### WatchStatus {#LeaseControl.WatchStatus}

<p>Get the current status of the lease.
If last_status is UNKNOWN, the call will return immediately
with the current status. Otherwise, the call will block
until the current status differs from last_status.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>



#### Request {#LeaseControl.WatchStatus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>last_status</code></td>
            <td>
                <code><a class='link' href='#LeaseStatus'>LeaseStatus</a></code>
            </td>
        </tr>
</table>


#### Response {#LeaseControl.WatchStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LeaseControl_WatchStatus_Result'>LeaseControl_WatchStatus_Result</a></code>
            </td>
        </tr>
</table>

## Lessor {#Lessor}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=258)*
<p>Provides element-scoped access to request leases to raise the levels of an
element previously added via Topology.AddElement.</p>


### Lease {#Lessor.Lease}

<p>Request made to indicate client intends to raise the given element
to the given power level and wants to have its direct and transitive
power dependencies satisfied. When <code>LeaseControl.WatchStatus</code> reports
<code>LeaseStatus::SATISFIED</code> this does not indicate the <code>PowerElement</code> is at
the leased <code>PowerLevel</code>. Instead this indicates that the dependencies of
the leased <code>PowerLevel</code> are at level required by the <code>PowerLevel</code>.</p>
<p>Requesting an invalid level returns <code>LeaseError::INVALID_LEVEL</code>.</p>



#### Request {#Lessor.Lease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
        </tr>
</table>


#### Response {#Lessor.Lease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Lessor_Lease_Result'>Lessor_Lease_Result</a></code>
            </td>
        </tr>
</table>

## RequiredLevel {#RequiredLevel}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=241)*
<p>Part of the power level handshake with Power Broker used for receiving
required levels from Power Broker. See above note on CurrentLevel.
Established via Topology.AddElement.</p>


### Watch {#RequiredLevel.Watch}

<p>Returns the required power level for this element. The first call on
this channel will return immediately. Subsequent calls will block until
the required power level has changed.</p>



#### Request {#RequiredLevel.Watch_Request}

&lt;EMPTY&gt;


#### Response {#RequiredLevel.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RequiredLevel_Watch_Result'>RequiredLevel_Watch_Result</a></code>
            </td>
        </tr>
</table>

## Status {#Status}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=317)*
<p>Provides read-only access to the current PowerLevel of an element and the
ability to watch changes to an element's power level. A new channel to
this protocol can be obtained by calling OpenStatus on the element's
ElementControl channel (and passed to other clients who need access
to the element's current power level).</p>


### WatchPowerLevel {#Status.WatchPowerLevel}

<p>Returns the current power level for this element. The first call on
this channel will return immediately. Subsequent calls will block until
the current power level has changed.</p>



#### Request {#Status.WatchPowerLevel_Request}

&lt;EMPTY&gt;


#### Response {#Status.WatchPowerLevel_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Status_WatchPowerLevel_Result'>Status_WatchPowerLevel_Result</a></code>
            </td>
        </tr>
</table>

## Topology {#Topology}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=87)*
<p>This is the primary initial protocol used by Power Element Owners to
communicate with Power Broker. Power Element Owners should add the
elements they own to the Power Topology through AddElement. All further
interactions with Power Broker are done through channels opened by the
AddElement call, which are scoped to the added element.</p>


### AddElement {#Topology.AddElement}

<p>Called by a Power Element owner to register a new Power Element and
open control channels for that element.</p>



#### Request {#Topology.AddElement_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementSchema'>ElementSchema</a></code>
            </td>
        </tr>
</table>


#### Response {#Topology.AddElement_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Topology_AddElement_Result'>Topology_AddElement_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CurrentLevel_Update_Response  {#CurrentLevel_Update_Response data-text="CurrentLevel_Update_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=231)*

&lt;EMPTY&gt;

### ElementControl_RegisterDependencyToken_Response  {#ElementControl_RegisterDependencyToken_Response data-text="ElementControl_RegisterDependencyToken_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=167)*

&lt;EMPTY&gt;

### ElementControl_UnregisterDependencyToken_Response  {#ElementControl_UnregisterDependencyToken_Response data-text="ElementControl_UnregisterDependencyToken_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=172)*

&lt;EMPTY&gt;

### ElementInfoProvider_GetElementPowerLevelNames_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementInfoProvider_GetElementPowerLevelNames_Response data-text="ElementInfoProvider_GetElementPowerLevelNames_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=362)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ElementInfoProvider_GetElementPowerLevelNames_Response.level_names">
            <td><code>level_names</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ElementPowerLevelNames'>ElementPowerLevelNames</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ElementInfoProvider_GetStatusEndpoints_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementInfoProvider_GetStatusEndpoints_Response data-text="ElementInfoProvider_GetStatusEndpoints_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=369)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ElementInfoProvider_GetStatusEndpoints_Response.endpoints">
            <td><code>endpoints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ElementStatusEndpoint'>ElementStatusEndpoint</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ElementRunner_SetLevel_Response  {#ElementRunner_SetLevel_Response data-text="ElementRunner_SetLevel_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=190)*

&lt;EMPTY&gt;

### LeaseControl_WatchStatus_Response  {#LeaseControl_WatchStatus_Response data-text="LeaseControl_WatchStatus_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=307)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LeaseControl_WatchStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#LeaseStatus'>LeaseStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Lessor_Lease_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Lessor_Lease_Response data-text="Lessor_Lease_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=270)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Lessor_Lease_Response.lease_control">
            <td><code>lease_control</code></td>
            <td>
                <code>client_end:<a class='link' href='#LeaseControl'>LeaseControl</a></code>
            </td>
            <td><p>Channel for actions to be taken on the lease.
When this channel is closed, the lease will be dropped.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### LevelControlChannels [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LevelControlChannels data-text="LevelControlChannels"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=130)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LevelControlChannels.current">
            <td><code>current</code></td>
            <td>
                <code>server_end:<a class='link' href='#CurrentLevel'>CurrentLevel</a></code>
            </td>
            <td><p>Channel on which Power Broker will receive current level updates
for this element.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LevelControlChannels.required">
            <td><code>required</code></td>
            <td>
                <code>server_end:<a class='link' href='#RequiredLevel'>RequiredLevel</a></code>
            </td>
            <td><p>Channel on which Power Broker will send required power levels
for this element.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### LevelDependency [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LevelDependency data-text="LevelDependency"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=58)*
<p>Describes a dependency from one power element's level on another power
element's level.
For example if element <code>PowerElement_A</code> has a level <code>PowerLevel_A3</code> which
depends on an element <code>PowerElement_B</code> being at <code>PowerLevel_B2</code> where the
dependency is <code>DependencyType::ASSERTIVE</code> then we would fill out the struct
to convey the meaning:</p>
<ul>
<li><code>dependent_level</code> = <code>PowerLevel_A3</code></li>
<li><code>requires_token</code> = <code>PowerElement_B</code>,</li>
<li><code>dependency_type = </code>ASSERTIVE`,</li>
<li><code>requires_level_by_preference</code> = <code>[PowerLevel_B2]</code>
(Note the values above are only <em>symbolic</em>, eg. <code>dependent_level</code> requires
an integer value, not a string.)</li>
</ul>
<p>The dependent Element's identity is not specified in this struct and must
be specified as a separate argument in a request or be inferred, perhaps
because a channel is scoped to the dependent element.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LevelDependency.dependency_type">
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>Must match the expected type of the DependencyToken, i.e. ASSERTIVE must be used if the
token is specified to be an assertive dependency token and OPPORTUNISTIC must be used if
the token is specified to be an opportunistic dependency token.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LevelDependency.dependent_level">
            <td><code>dependent_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>The power element level that this <code>LevelDependency</code> struct declaration
supports. This is level that has a dependency on
<code>requires_level_by_preference</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LevelDependency.requires_token">
            <td><code>requires_token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
            </td>
            <td><p>Must supply a token registered via the RegisterDependencyToken call of
the required element's ElementControl protocol.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LevelDependency.requires_level_by_preference">
            <td><code>requires_level_by_preference</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerLevel'>PowerLevel</a>&gt;:256</code>
            </td>
            <td><p>A list of levels in decreasing preferential order that power broker
should attempt to make required for this dependency to be satisfied.
The first level in list that is a valid level will become the required
level.</p>
<p>Platform clients can use this list to keep backwards compatibility with
dependencies by providing multiple levels that the dependency may have
implemented in older API levels.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RequiredLevel_Watch_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RequiredLevel_Watch_Response data-text="RequiredLevel_Watch_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=245)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RequiredLevel_Watch_Response.required_level">
            <td><code>required_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Status_WatchPowerLevel_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Status_WatchPowerLevel_Response data-text="Status_WatchPowerLevel_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=321)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Status_WatchPowerLevel_Response.current_level">
            <td><code>current_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Topology_AddElement_Response  {#Topology_AddElement_Response data-text="Topology_AddElement_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=90)*

&lt;EMPTY&gt;


## **ENUMS**

### AddElementError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddElementError data-text="AddElementError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=144)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AddElementError.INVALID">
<td><h3 id="AddElementError.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="AddElementError.NOT_AUTHORIZED">
<td><h3 id="AddElementError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### BinaryPowerLevel [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BinaryPowerLevel data-text="BinaryPowerLevel"}
Type: <code>uint8</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=20)*
<p>BinaryPowerLevel is a well-known set of PowerLevels with only two
states: OFF and ON.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BinaryPowerLevel.OFF">
<td><h3 id="BinaryPowerLevel.OFF" class="add-link hide-from-toc">OFF</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="BinaryPowerLevel.ON">
<td><h3 id="BinaryPowerLevel.ON" class="add-link hide-from-toc">ON</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### CurrentLevelError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CurrentLevelError data-text="CurrentLevelError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=234)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CurrentLevelError.NOT_AUTHORIZED">
<td><h3 id="CurrentLevelError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### DependencyType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DependencyType data-text="DependencyType"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=30)*
<p>An assertive dependency is strongly-fulfilled and orderly-on-termination.
An opportunistic dependency is weakly-fulfilled but still orderly-on-termination.</p>
<p>See https://fuchsia.dev/fuchsia-src/contribute/governance/rfcs/0250_power_topology#dependency_types
for more details on these definitions.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DependencyType.ASSERTIVE">
<td><h3 id="DependencyType.ASSERTIVE" class="add-link hide-from-toc">ASSERTIVE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DependencyType.OPPORTUNISTIC">
<td><h3 id="DependencyType.OPPORTUNISTIC" class="add-link hide-from-toc">OPPORTUNISTIC</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### ElementInfoProviderError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ElementInfoProviderError data-text="ElementInfoProviderError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=374)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ElementInfoProviderError.UNKNOWN">
<td><h3 id="ElementInfoProviderError.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ElementInfoProviderError.FAILED">
<td><h3 id="ElementInfoProviderError.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### LeaseError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LeaseError data-text="LeaseError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=277)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LeaseError.INTERNAL">
<td><h3 id="LeaseError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="LeaseError.NOT_AUTHORIZED">
<td><h3 id="LeaseError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="LeaseError.INVALID_LEVEL">
<td><h3 id="LeaseError.INVALID_LEVEL" class="add-link hide-from-toc">INVALID_LEVEL</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### LeaseStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LeaseStatus data-text="LeaseStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=283)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LeaseStatus.UNKNOWN">
<td><h3 id="LeaseStatus.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="LeaseStatus.PENDING">
<td><h3 id="LeaseStatus.PENDING" class="add-link hide-from-toc">PENDING</h3></td>
            <td><code>1</code></td>
            <td><p>The dependencies of the leased <code>PowerLevel</code> are not at their required
levels.</p>
</td>
        </tr>
        <tr id="LeaseStatus.SATISFIED">
<td><h3 id="LeaseStatus.SATISFIED" class="add-link hide-from-toc">SATISFIED</h3></td>
            <td><code>2</code></td>
            <td><p>The <code>PowerElement</code> is <strong>not</strong> necessarily at the <code>PowerLevel</code> leased,
but the <code>PowerElement</code>s requried by the leased <code>PowerLevel</code>' are at
their required <code>PowerLevel</code>s.</p>
</td>
        </tr>
</table>

### ModifyDependencyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ModifyDependencyError data-text="ModifyDependencyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=193)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ModifyDependencyError.ALREADY_EXISTS">
<td><h3 id="ModifyDependencyError.ALREADY_EXISTS" class="add-link hide-from-toc">ALREADY_EXISTS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ModifyDependencyError.INVALID">
<td><h3 id="ModifyDependencyError.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ModifyDependencyError.NOT_AUTHORIZED">
<td><h3 id="ModifyDependencyError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ModifyDependencyError.NOT_FOUND">
<td><h3 id="ModifyDependencyError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### RegisterDependencyTokenError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegisterDependencyTokenError data-text="RegisterDependencyTokenError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=200)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegisterDependencyTokenError.ALREADY_IN_USE">
<td><h3 id="RegisterDependencyTokenError.ALREADY_IN_USE" class="add-link hide-from-toc">ALREADY_IN_USE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="RegisterDependencyTokenError.INTERNAL">
<td><h3 id="RegisterDependencyTokenError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### RequiredLevelError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RequiredLevelError data-text="RequiredLevelError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=250)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RequiredLevelError.INTERNAL">
<td><h3 id="RequiredLevelError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="RequiredLevelError.NOT_AUTHORIZED">
<td><h3 id="RequiredLevelError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="RequiredLevelError.UNKNOWN">
<td><h3 id="RequiredLevelError.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### StatusError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StatusError data-text="StatusError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=326)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StatusError.UNKNOWN">
<td><h3 id="StatusError.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### UnregisterDependencyTokenError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UnregisterDependencyTokenError data-text="UnregisterDependencyTokenError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=205)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UnregisterDependencyTokenError.NOT_AUTHORIZED">
<td><h3 id="UnregisterDependencyTokenError.NOT_AUTHORIZED" class="add-link hide-from-toc">NOT_AUTHORIZED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UnregisterDependencyTokenError.NOT_FOUND">
<td><h3 id="UnregisterDependencyTokenError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ElementPowerLevelNames  {#ElementPowerLevelNames data-text="ElementPowerLevelNames"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=352)*
<p>Mapping of a vector of <a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#PowerLevelName'>PowerLevelName</a> to a Power Element via
its plaintext name. Names are expected to be unique between elements and persistent
across reboots of the same build, but consistency is not guaranteed between different builds.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementPowerLevelNames.identifier">
<td><h3 id="ElementPowerLevelNames.identifier" class="add-link hide-from-toc">1</h3></td>
            <td><code>identifier</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementPowerLevelNames.levels">
<td><h3 id="ElementPowerLevelNames.levels" class="add-link hide-from-toc">2</h3></td>
            <td><code>levels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerLevelName'>PowerLevelName</a>&gt;:256</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementSchema [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementSchema data-text="ElementSchema"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=94)*
<p>Passed to Topology.AddElement.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementSchema.element_name">
<td><h3 id="ElementSchema.element_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>element_name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>Human-readable name for logging and debug purposes.</p>
</td>
        </tr>
        <tr id="ElementSchema.initial_current_level">
<td><h3 id="ElementSchema.initial_current_level" class="add-link hide-from-toc">2</h3></td>
            <td><code>initial_current_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>The initial current power level of the element.</p>
</td>
        </tr>
        <tr id="ElementSchema.valid_levels">
<td><h3 id="ElementSchema.valid_levels" class="add-link hide-from-toc">3</h3></td>
            <td><code>valid_levels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerLevel'>PowerLevel</a>&gt;:256</code>
            </td>
            <td><p>All power levels that are valid for this element. Any level not
specified here will be treated as invalid.</p>
<p>Levels must be listed in ascending order from low to high. Note, levels are enums and their
integer values do not have an inherent meaning. For example, <em>theoretically</em> a binary
(off, on) could be represented with (0, 1), (1, 0), (17, 19) or any combination of two
two numbers. (But please use BinaryPowerLevel above!)</p>
</td>
        </tr>
        <tr id="ElementSchema.dependencies">
<td><h3 id="ElementSchema.dependencies" class="add-link hide-from-toc">4</h3></td>
            <td><code>dependencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LevelDependency'>LevelDependency</a>&gt;:128</code>
            </td>
            <td><p>List of dependencies for this element's power levels.
Note: dependencies UPON this element's levels cannot be added here.</p>
</td>
        </tr>
        <tr id="ElementSchema.level_control_channels">
<td><h3 id="ElementSchema.level_control_channels" class="add-link hide-from-toc">7</h3></td>
            <td><code>level_control_channels</code></td>
            <td>
                <code><a class='link' href='#LevelControlChannels'>LevelControlChannels</a></code>
            </td>
            <td><p>DEPRECATED. Channels on which Power Broker will send required power
levels and receive current level updates.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span></div>
</td>
        </tr>
        <tr id="ElementSchema.lessor_channel">
<td><h3 id="ElementSchema.lessor_channel" class="add-link hide-from-toc">8</h3></td>
            <td><code>lessor_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Lessor'>Lessor</a></code>
            </td>
            <td><p>Optional. If passed, this will be treated as a consumer element and
Leases for this element can be requested via this channel.</p>
</td>
        </tr>
        <tr id="ElementSchema.element_control">
<td><h3 id="ElementSchema.element_control" class="add-link hide-from-toc">9</h3></td>
            <td><code>element_control</code></td>
            <td>
                <code>server_end:<a class='link' href='#ElementControl'>ElementControl</a></code>
            </td>
            <td><p>Caller-provided ElementControl channel to be passed to Power Broker.
When this channel is dropped, the element will be removed from the
topology. All channels associated with this element will be
closed and all tokens registered to this element will be
unregistered.</p>
</td>
        </tr>
        <tr id="ElementSchema.element_runner">
<td><h3 id="ElementSchema.element_runner" class="add-link hide-from-toc">10</h3></td>
            <td><code>element_runner</code></td>
            <td>
                <code>client_end:<a class='link' href='#ElementRunner'>ElementRunner</a></code>
            </td>
            <td><p>If passed, Power Broker will use this instead of
<code>level_control_channels</code> for the required level control loop.
The server_end of this should be retained and the ElementRunner
protocol implemented by the element's runner.</p>
</td>
        </tr>
</table>

### ElementStatusEndpoint [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementStatusEndpoint data-text="ElementStatusEndpoint"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=336)*
<p>Status client endpoint and a plaintext name for a specific Power Element. Names are
expected to be unique between elements and persistent across reboots of the same build,
but consistency is not guaranteed between different builds.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementStatusEndpoint.identifier">
<td><h3 id="ElementStatusEndpoint.identifier" class="add-link hide-from-toc">1</h3></td>
            <td><code>identifier</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementStatusEndpoint.status">
<td><h3 id="ElementStatusEndpoint.status" class="add-link hide-from-toc">2</h3></td>
            <td><code>status</code></td>
            <td>
                <code>client_end:<a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PowerLevelName  {#PowerLevelName data-text="PowerLevelName"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=344)*
<p>Mapping of a plaintext name to a PowerLevel. Names are expected to be unique between
elements and persistent across reboots of the same build, but consistency is not
guaranteed between different builds.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerLevelName.level">
<td><h3 id="PowerLevelName.level" class="add-link hide-from-toc">1</h3></td>
            <td><code>level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevelName.name">
<td><h3 id="PowerLevelName.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:16</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### CurrentLevel_Update_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CurrentLevel_Update_Result data-text="CurrentLevel_Update_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=231)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CurrentLevel_Update_Result.response">
<td><h3 id="CurrentLevel_Update_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CurrentLevel_Update_Response'>CurrentLevel_Update_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CurrentLevel_Update_Result.err">
<td><h3 id="CurrentLevel_Update_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CurrentLevelError'>CurrentLevelError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CurrentLevel_Update_Result.framework_err">
<td><h3 id="CurrentLevel_Update_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementControl_RegisterDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_RegisterDependencyToken_Result data-text="ElementControl_RegisterDependencyToken_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=167)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementControl_RegisterDependencyToken_Result.response">
<td><h3 id="ElementControl_RegisterDependencyToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementControl_RegisterDependencyToken_Response'>ElementControl_RegisterDependencyToken_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_RegisterDependencyToken_Result.err">
<td><h3 id="ElementControl_RegisterDependencyToken_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterDependencyTokenError'>RegisterDependencyTokenError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_RegisterDependencyToken_Result.framework_err">
<td><h3 id="ElementControl_RegisterDependencyToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementControl_UnregisterDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_UnregisterDependencyToken_Result data-text="ElementControl_UnregisterDependencyToken_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=172)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementControl_UnregisterDependencyToken_Result.response">
<td><h3 id="ElementControl_UnregisterDependencyToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementControl_UnregisterDependencyToken_Response'>ElementControl_UnregisterDependencyToken_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_UnregisterDependencyToken_Result.err">
<td><h3 id="ElementControl_UnregisterDependencyToken_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#UnregisterDependencyTokenError'>UnregisterDependencyTokenError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_UnregisterDependencyToken_Result.framework_err">
<td><h3 id="ElementControl_UnregisterDependencyToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementInfoProvider_GetElementPowerLevelNames_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementInfoProvider_GetElementPowerLevelNames_Result data-text="ElementInfoProvider_GetElementPowerLevelNames_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=362)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementInfoProvider_GetElementPowerLevelNames_Result.response">
<td><h3 id="ElementInfoProvider_GetElementPowerLevelNames_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProvider_GetElementPowerLevelNames_Response'>ElementInfoProvider_GetElementPowerLevelNames_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementInfoProvider_GetElementPowerLevelNames_Result.err">
<td><h3 id="ElementInfoProvider_GetElementPowerLevelNames_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProviderError'>ElementInfoProviderError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementInfoProvider_GetElementPowerLevelNames_Result.framework_err">
<td><h3 id="ElementInfoProvider_GetElementPowerLevelNames_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementInfoProvider_GetStatusEndpoints_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementInfoProvider_GetStatusEndpoints_Result data-text="ElementInfoProvider_GetStatusEndpoints_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=369)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementInfoProvider_GetStatusEndpoints_Result.response">
<td><h3 id="ElementInfoProvider_GetStatusEndpoints_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProvider_GetStatusEndpoints_Response'>ElementInfoProvider_GetStatusEndpoints_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementInfoProvider_GetStatusEndpoints_Result.err">
<td><h3 id="ElementInfoProvider_GetStatusEndpoints_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ElementInfoProviderError'>ElementInfoProviderError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementInfoProvider_GetStatusEndpoints_Result.framework_err">
<td><h3 id="ElementInfoProvider_GetStatusEndpoints_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementRunner_SetLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementRunner_SetLevel_Result data-text="ElementRunner_SetLevel_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=190)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementRunner_SetLevel_Result.response">
<td><h3 id="ElementRunner_SetLevel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementRunner_SetLevel_Response'>ElementRunner_SetLevel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementRunner_SetLevel_Result.framework_err">
<td><h3 id="ElementRunner_SetLevel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### LeaseControl_WatchStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LeaseControl_WatchStatus_Result data-text="LeaseControl_WatchStatus_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=307)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LeaseControl_WatchStatus_Result.response">
<td><h3 id="LeaseControl_WatchStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LeaseControl_WatchStatus_Response'>LeaseControl_WatchStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LeaseControl_WatchStatus_Result.framework_err">
<td><h3 id="LeaseControl_WatchStatus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Lessor_Lease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Lessor_Lease_Result data-text="Lessor_Lease_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=270)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Lessor_Lease_Result.response">
<td><h3 id="Lessor_Lease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Lessor_Lease_Response'>Lessor_Lease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Lessor_Lease_Result.err">
<td><h3 id="Lessor_Lease_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LeaseError'>LeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Lessor_Lease_Result.framework_err">
<td><h3 id="Lessor_Lease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RequiredLevel_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RequiredLevel_Watch_Result data-text="RequiredLevel_Watch_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=245)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RequiredLevel_Watch_Result.response">
<td><h3 id="RequiredLevel_Watch_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RequiredLevel_Watch_Response'>RequiredLevel_Watch_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RequiredLevel_Watch_Result.err">
<td><h3 id="RequiredLevel_Watch_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RequiredLevelError'>RequiredLevelError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RequiredLevel_Watch_Result.framework_err">
<td><h3 id="RequiredLevel_Watch_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Status_WatchPowerLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Status_WatchPowerLevel_Result data-text="Status_WatchPowerLevel_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=321)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Status_WatchPowerLevel_Result.response">
<td><h3 id="Status_WatchPowerLevel_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Status_WatchPowerLevel_Response'>Status_WatchPowerLevel_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Status_WatchPowerLevel_Result.err">
<td><h3 id="Status_WatchPowerLevel_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StatusError'>StatusError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Status_WatchPowerLevel_Result.framework_err">
<td><h3 id="Status_WatchPowerLevel_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Topology_AddElement_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Topology_AddElement_Result data-text="Topology_AddElement_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Topology_AddElement_Result.response">
<td><h3 id="Topology_AddElement_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Topology_AddElement_Response'>Topology_AddElement_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Topology_AddElement_Result.err">
<td><h3 id="Topology_AddElement_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AddElementError'>AddElementError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Topology_AddElement_Result.framework_err">
<td><h3 id="Topology_AddElement_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### Permissions [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Permissions data-text="Permissions"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=211)*
<p>Element Permissions</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Permissions.MODIFY_ASSERTIVE_DEPENDENT">
<td><h3 id="Permissions.MODIFY_ASSERTIVE_DEPENDENT" class="add-link hide-from-toc">MODIFY_ASSERTIVE_DEPENDENT</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="Permissions.MODIFY_OPPORTUNISTIC_DEPENDENT">
<td><h3 id="Permissions.MODIFY_OPPORTUNISTIC_DEPENDENT" class="add-link hide-from-toc">MODIFY_OPPORTUNISTIC_DEPENDENT</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="Permissions.MODIFY_DEPENDENCY">
<td><h3 id="Permissions.MODIFY_DEPENDENCY" class="add-link hide-from-toc">MODIFY_DEPENDENCY</h3></td>
            <td>4</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DEPENDENCIES_IN_ADD_ELEMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=140">MAX_DEPENDENCIES_IN_ADD_ELEMENT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ELEMENT_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=35">MAX_ELEMENT_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_LEVEL_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=331">MAX_LEVEL_NAME_LEN</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>PowerLevel name lengths are limited to reduce Inspect space usage</p>
</td>
        </tr>
        <tr id="MAX_TOKENS_IN_ADD_ELEMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=141">MAX_TOKENS_IN_ADD_ELEMENT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_VALID_POWER_LEVELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=142">MAX_VALID_POWER_LEVELS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DependencyToken">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=40">DependencyToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A token that represents the right to add a dependency upon another
element. Should first be registered with Power Broker via
ElementControl.RegisterDependencyToken of the required element.</p>
</td>
        </tr>
        <tr id="PowerLevel">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=16">PowerLevel</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>Used to describe the power level of an element.
Could extend this further to support additional types of power
levels, such as ACPI.</p>
</td>
        </tr>
</table>

## **SERVICES**

### ElementInfoProviderService {#ElementInfoProviderService data-text="ElementInfoProviderService"}

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=379)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="status_provider">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=380">status_provider</a></td>
            <td>
                <code>fuchsia.power.broker/ElementInfoProvider</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
