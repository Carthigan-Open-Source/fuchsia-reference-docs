<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.broker

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## ElementControl {#ElementControl}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=199)*
<p>Provides element-scoped access to an element previously added via
Topology.AddElement.</p>


### AddDependency {#ElementControl.AddDependency}

<p>Add a new dependency to an existing element.
If any open leases would incorporate this dependency, the required
element and any transitively required elements must complete all
necessary transitions (via ElementRunner.SetLevel calls) before this
method will return.</p>



#### Request {#ElementControl.AddDependency_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LevelDependency'>LevelDependency</a></code>
            </td>
        </tr>
</table>


#### Response {#ElementControl.AddDependency_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementControl_AddDependency_Result'>ElementControl_AddDependency_Result</a></code>
            </td>
        </tr>
</table>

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

<p>Register a token which will permit the bearer to add either a
dependency upon this element.</p>



#### Request {#ElementControl.RegisterDependencyToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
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

### RemoveDependency {#ElementControl.RemoveDependency}

<p>Remove an existing dependency from this element.</p>
<p>The dependency to remove is described by a <code>LevelDependency</code>, which is
interpreted as it is for AddDependency: the dependency of this element
at <code>dependent_level</code> upon the element that <code>requires_token</code> was
registered for, at the first valid level in <code>requires_level_by_preference</code>.
Passing the <code>LevelDependency</code> that was used to add a dependency, either
to AddDependency or in <code>ElementSchema.dependencies</code>, removes it. Other
dependencies of this element are not affected, including those upon the
same element on other levels. <code>remove_with_required_element</code> is ignored.</p>
<p>The dependency is removed immediately. Open leases stop requiring it,
and the required element may be lowered right away if nothing else
requires it to remain at its current level. Elements that were only
required transitively through the removed dependency are lowered in
order, as when a lease is dropped: each of them stays at its current
level until the element that requires it has been lowered. This method
does not wait for these transitions.</p>
<p>Returns <code>INVALID</code> if <code>dependent_level</code>, <code>requires_token</code> or
<code>requires_level_by_preference</code> is missing or not valid,
<code>NOT_AUTHORIZED</code> if <code>requires_token</code> is not a currently registered
dependency token (for example, if the token was unregistered or the
required element was removed), and <code>NOT_FOUND</code> if this element does not
have the dependency.</p>



#### Request {#ElementControl.RemoveDependency_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LevelDependency'>LevelDependency</a></code>
            </td>
        </tr>
</table>


#### Response {#ElementControl.RemoveDependency_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ElementControl_RemoveDependency_Result'>ElementControl_RemoveDependency_Result</a></code>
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=413)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=261)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=352)*
<p>Provides lease-scoped access to actions that can be taken on a lease
previously acquired via Lessor.Lease. Closing this control channel drops
the lease.
TODO(https://fxbug.dev/339474151): Switch from a protocol to an eventpair.</p>


### WatchStatus {#LeaseControl.WatchStatus}

<p>Get the current status of the lease.
If last_status is UNKNOWN, the call will return immediately
with the current status. Otherwise, the call will block
until the current status differs from last_status.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=299)*
<p>DEPRECATED. Use <code>Topology.Lease</code> instead.
Provides element-scoped access to request leases to raise the levels of an
element previously added via Topology.AddElement.</p>


### Lease {#Lessor.Lease}

<p>Request made to indicate the client wants the element raised to the given
level. When the call returns, this <strong>does</strong> <strong>not</strong> mean the
corresponding element is at the requested level, only that the requested
level is valid and request is being worked on.</p>
<p>Fulfilling the request will raise the level of all the level's direct
and transitive power dependencies to their required levels. When
<code>LeaseControl.WatchStatus</code> reports <code>LeaseStatus::SATISFIED</code> this means
given element is at the level specified by the lease.</p>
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

## Status {#Status}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=371)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=74)*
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

### Lease {#Topology.Lease}

<p>Called by a client to directly open a lease on the given dependencies
without the need for creating and managing a new element.</p>



#### Request {#Topology.Lease_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LeaseSchema'>LeaseSchema</a></code>
            </td>
        </tr>
</table>


#### Response {#Topology.Lease_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Topology_Lease_Result'>Topology_Lease_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ElementControl_AddDependency_Response  {#ElementControl_AddDependency_Response data-text="ElementControl_AddDependency_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=225)*

&lt;EMPTY&gt;

### ElementControl_RegisterDependencyToken_Response  {#ElementControl_RegisterDependencyToken_Response data-text="ElementControl_RegisterDependencyToken_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=213)*

&lt;EMPTY&gt;

### ElementControl_RemoveDependency_Response  {#ElementControl_RemoveDependency_Response data-text="ElementControl_RemoveDependency_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=252)*

&lt;EMPTY&gt;

### ElementControl_UnregisterDependencyToken_Response  {#ElementControl_UnregisterDependencyToken_Response data-text="ElementControl_UnregisterDependencyToken_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=218)*

&lt;EMPTY&gt;

### ElementInfoProvider_GetElementPowerLevelNames_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementInfoProvider_GetElementPowerLevelNames_Response data-text="ElementInfoProvider_GetElementPowerLevelNames_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=416)*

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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=423)*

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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=270)*

&lt;EMPTY&gt;

### LeaseControl_WatchStatus_Response  {#LeaseControl_WatchStatus_Response data-text="LeaseControl_WatchStatus_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=361)*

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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=314)*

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

### Status_WatchPowerLevel_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Status_WatchPowerLevel_Response data-text="Status_WatchPowerLevel_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=375)*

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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=77)*

&lt;EMPTY&gt;

### Topology_Lease_Response  {#Topology_Lease_Response data-text="Topology_Lease_Response"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=81)*

&lt;EMPTY&gt;


## **ENUMS**

### AddElementError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AddElementError data-text="AddElementError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=192)*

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

### ElementInfoProviderError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ElementInfoProviderError data-text="ElementInfoProviderError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=428)*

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

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=321)*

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
        <tr id="LeaseError.INVALID_ARGUMENT">
<td><h3 id="LeaseError.INVALID_ARGUMENT" class="add-link hide-from-toc">INVALID_ARGUMENT</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### LeaseStatus [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LeaseStatus data-text="LeaseStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=328)*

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
            <td><p>The lease has been received by Power Broker, and the upward power
transition has begun, but has not yet completed. That is, one or more
dependencies of the leased <code>PowerLevel</code> are not yet at their required
levels.</p>
</td>
        </tr>
        <tr id="LeaseStatus.SATISFIED">
<td><h3 id="LeaseStatus.SATISFIED" class="add-link hide-from-toc">SATISFIED</h3></td>
            <td><code>2</code></td>
            <td><p>All dependencies required by the leased <code>PowerLevel</code> are at their
required <code>PowerLevel</code>s, and the leased <code>PowerElement</code> has transitioned
to the requested level.</p>
</td>
        </tr>
        <tr id="LeaseStatus.POWERING_DOWN">
<td><h3 id="LeaseStatus.POWERING_DOWN" class="add-link hide-from-toc">POWERING_DOWN</h3></td>
            <td><code>3</code></td>
            <td><p>The lease has been dropped by the client and acknowledged by Power
Broker, and the downward power transition has begun, but has not yet
completed.</p>
</td>
        </tr>
        <tr id="LeaseStatus.VACATED">
<td><h3 id="LeaseStatus.VACATED" class="add-link hide-from-toc">VACATED</h3></td>
            <td><code>4</code></td>
            <td><p>The lease has been removed, and all resulting power transitions have
been completed.</p>
</td>
        </tr>
</table>

### ModifyDependencyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ModifyDependencyError data-text="ModifyDependencyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=273)*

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

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=280)*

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

### StatusError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StatusError data-text="StatusError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=380)*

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

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=285)*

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


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=406)*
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


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=85)*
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
            <td><p>The initial current power level of the element.
To be used with <code>initial_lease_token</code>, see note below.</p>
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
        <tr id="ElementSchema.lessor_channel">
<td><h3 id="ElementSchema.lessor_channel" class="add-link hide-from-toc">8</h3></td>
            <td><code>lessor_channel</code></td>
            <td>
                <code>server_end:<a class='link' href='#Lessor'>Lessor</a></code>
            </td>
            <td><p>REMOVED: 7: level_control_channels, use <code>element_runner</code> instead (see below).</p>
<p>DEPRECATED. Use <code>Topology.Lease</code> instead.
Optional. If passed, Leases for this element can be requested via this
channel.</p>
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
            <td><p>The client-end that Power Broker should use to set the power level of this element.
The server_end of this should be retained and the ElementRunner
protocol implemented by the element's runner.</p>
</td>
        </tr>
        <tr id="ElementSchema.initial_lease_token">
<td><h3 id="ElementSchema.initial_lease_token" class="add-link hide-from-toc">11</h3></td>
            <td><code>initial_lease_token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>If <code>initial_lease_token</code> is set, a lease will be immediately taken at
<code>initial_current_level</code> and all SetLevel calls prior to reaching
<code>initial_current_level</code> will be suppressed. The first SetLevel call
will be for <code>initial_current_level</code>.
The client should pass here the half of an eventpair to be held by
Power Broker. The other half of the pair should be retained by the
client.
Note: this lease will likely not be SATISFIED when returned, as that
would require the ElementRunner server to already have received and
responded to a SetLevel request from Power Broker.
Clients can listen for <code>LEASE_SIGNAL_SATISFIED</code> to know when the
lease has been <code>SATISFIED</code>.</p>
</td>
        </tr>
</table>

### ElementStatusEndpoint [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementStatusEndpoint data-text="ElementStatusEndpoint"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=390)*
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

### LeaseDependency [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LeaseDependency data-text="LeaseDependency"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=153)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LeaseDependency.requires_token">
<td><h3 id="LeaseDependency.requires_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>requires_token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
            </td>
            <td><p>Must supply a token registered via the RegisterDependencyToken call of
the required element's ElementControl protocol.</p>
</td>
        </tr>
        <tr id="LeaseDependency.requires_level">
<td><h3 id="LeaseDependency.requires_level" class="add-link hide-from-toc">2</h3></td>
            <td><code>requires_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>Level of the element required. Most clients will want to use this, but
for forward compatibility, requires_level_by_preference may be used
instead.</p>
</td>
        </tr>
        <tr id="LeaseDependency.requires_level_by_preference">
<td><h3 id="LeaseDependency.requires_level_by_preference" class="add-link hide-from-toc">3</h3></td>
            <td><code>requires_level_by_preference</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerLevel'>PowerLevel</a>&gt;:256</code>
            </td>
            <td><p>Advanced Options</p>
<p>(Optional) For forward compatibility, the list of levels in decreasing
preferential order that power broker should attempt to make required for
this dependency to be satisfied. The first level in list that is a valid
level will become the required level. If this is set, <code>requires_level</code>
will be ignored.</p>
<p>Platform clients can use this list to keep backwards compatibility with
dependencies by providing multiple levels that the dependency may have
implemented in older API levels.</p>
</td>
        </tr>
</table>

### LeaseSchema [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LeaseSchema data-text="LeaseSchema"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=134)*
<p>Passed to Topology.Lease.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LeaseSchema.lease_token">
<td><h3 id="LeaseSchema.lease_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>lease_token</code></td>
            <td>
                <code><a class='link' href='#LeaseToken'>LeaseToken</a></code>
            </td>
            <td><p>The half of an eventpair to be held by the Power Broker. The other
half of the pair should be retained by the client. See <code>LeaseToken</code>
below for more usage details.</p>
</td>
        </tr>
        <tr id="LeaseSchema.lease_name">
<td><h3 id="LeaseSchema.lease_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>lease_name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>Human-readable name for logging and debug purposes.</p>
</td>
        </tr>
        <tr id="LeaseSchema.dependencies">
<td><h3 id="LeaseSchema.dependencies" class="add-link hide-from-toc">3</h3></td>
            <td><code>dependencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LeaseDependency'>LeaseDependency</a>&gt;:128</code>
            </td>
            <td><p>List of dependencies for this lease. Must not be empty or absent, and
each entry must target a distinct element; otherwise, the lease is
rejected with <code>LeaseError::INVALID_ARGUMENT</code>.</p>
</td>
        </tr>
        <tr id="LeaseSchema.should_return_pending_lease">
<td><h3 id="LeaseSchema.should_return_pending_lease" class="add-link hide-from-toc">4</h3></td>
            <td><code>should_return_pending_lease</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>(Optional) By default, <code>Topology.Lease</code> will wait until the lease is
<code>SATISFIED</code> before returning. If <code>should_return_pending_lease</code> is true,
it will instead return as soon as the lease has been granted by Power
Broker but it may still be <code>PENDING</code>. Clients can listen for
<code>LEASE_SIGNAL_SATISFIED</code> to know when the lease has been <code>SATISFIED</code>.</p>
</td>
        </tr>
</table>

### LevelDependency [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LevelDependency data-text="LevelDependency"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=46)*
<p>Describes a dependency from one power element's level on another power
element's level.
For example if element <code>PowerElement_A</code> has a level <code>PowerLevel_A3</code> which
depends on an element <code>PowerElement_B</code> being at <code>PowerLevel_B2</code> then we would
fill out the struct to convey the meaning:</p>
<ul>
<li><code>dependent_level</code> = <code>PowerLevel_A3</code></li>
<li><code>requires_token</code> = <code>PowerElement_B</code></li>
<li><code>requires_level_by_preference</code> = <code>[PowerLevel_B2]</code>
(Note the values above are only <em>symbolic</em>, eg. <code>dependent_level</code> requires
an integer value, not a string.)</li>
</ul>
<p>The dependent Element's identity is not specified in this struct and must
be specified as a separate argument in a request or be inferred, perhaps
because a channel is scoped to the dependent element.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LevelDependency.dependent_level">
<td><h3 id="LevelDependency.dependent_level" class="add-link hide-from-toc">1</h3></td>
            <td><code>dependent_level</code></td>
            <td>
                <code><a class='link' href='#PowerLevel'>PowerLevel</a></code>
            </td>
            <td><p>The power element level that this <code>LevelDependency</code> struct declaration
supports. This is level that has a dependency on
<code>requires_level_by_preference</code>.</p>
</td>
        </tr>
        <tr id="LevelDependency.requires_token">
<td><h3 id="LevelDependency.requires_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>requires_token</code></td>
            <td>
                <code><a class='link' href='#DependencyToken'>DependencyToken</a></code>
            </td>
            <td><p>Must supply a token registered via the RegisterDependencyToken call of
the required element's ElementControl protocol.</p>
</td>
        </tr>
        <tr id="LevelDependency.requires_level_by_preference">
<td><h3 id="LevelDependency.requires_level_by_preference" class="add-link hide-from-toc">3</h3></td>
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
        </tr>
        <tr id="LevelDependency.remove_with_required_element">
<td><h3 id="LevelDependency.remove_with_required_element" class="add-link hide-from-toc">4</h3></td>
            <td><code>remove_with_required_element</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, this dependency will be automatically removed if/when the
required element is removed.</p>
</td>
        </tr>
</table>

### PowerLevelName  {#PowerLevelName data-text="PowerLevelName"}


*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=398)*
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

### ElementControl_AddDependency_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_AddDependency_Result data-text="ElementControl_AddDependency_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=225)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementControl_AddDependency_Result.response">
<td><h3 id="ElementControl_AddDependency_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementControl_AddDependency_Response'>ElementControl_AddDependency_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_AddDependency_Result.err">
<td><h3 id="ElementControl_AddDependency_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ModifyDependencyError'>ModifyDependencyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_AddDependency_Result.framework_err">
<td><h3 id="ElementControl_AddDependency_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementControl_RegisterDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_RegisterDependencyToken_Result data-text="ElementControl_RegisterDependencyToken_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=213)*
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

### ElementControl_RemoveDependency_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_RemoveDependency_Result data-text="ElementControl_RemoveDependency_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=252)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ElementControl_RemoveDependency_Result.response">
<td><h3 id="ElementControl_RemoveDependency_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementControl_RemoveDependency_Response'>ElementControl_RemoveDependency_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_RemoveDependency_Result.err">
<td><h3 id="ElementControl_RemoveDependency_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ModifyDependencyError'>ModifyDependencyError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ElementControl_RemoveDependency_Result.framework_err">
<td><h3 id="ElementControl_RemoveDependency_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ElementControl_UnregisterDependencyToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ElementControl_UnregisterDependencyToken_Result data-text="ElementControl_UnregisterDependencyToken_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=218)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=416)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=423)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=270)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=361)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=314)*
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

### Status_WatchPowerLevel_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Status_WatchPowerLevel_Result data-text="Status_WatchPowerLevel_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=375)*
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
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=77)*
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

### Topology_Lease_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Topology_Lease_Result data-text="Topology_Lease_Result"}
*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Topology_Lease_Result.response">
<td><h3 id="Topology_Lease_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Topology_Lease_Response'>Topology_Lease_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Topology_Lease_Result.err">
<td><h3 id="Topology_Lease_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LeaseError'>LeaseError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Topology_Lease_Result.framework_err">
<td><h3 id="Topology_Lease_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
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

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=291)*
<p>Element Permissions</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Permissions.MODIFY_DEPENDENT">
<td><h3 id="Permissions.MODIFY_DEPENDENT" class="add-link hide-from-toc">MODIFY_DEPENDENT</h3></td>
            <td>1</td>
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
        <tr id="LEASE_SIGNAL_SATISFIED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=185">LEASE_SIGNAL_SATISFIED</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Signal sent by Power Broker on the LeaseToken when the lease is satisfied.</p>
</td>
        </tr>
        <tr id="LEASE_TOKEN_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=180">LEASE_TOKEN_RIGHTS</a></td>
            <td><p>A token that represents an open lease. The client's handle should be
dropped to indicate the lease should be closed. This handle may be
duplicated if the lease will be shared; the lease will remain open
until the last handle is dropped.</p>
</td>
        </tr>
        <tr id="MAX_DEPENDENCIES_IN_ADD_ELEMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=188">MAX_DEPENDENCIES_IN_ADD_ELEMENT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ELEMENT_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=25">MAX_ELEMENT_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_LEVEL_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=385">MAX_LEVEL_NAME_LEN</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>PowerLevel name lengths are limited to reduce Inspect space usage</p>
</td>
        </tr>
        <tr id="MAX_TOKENS_IN_ADD_ELEMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=189">MAX_TOKENS_IN_ADD_ELEMENT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_VALID_POWER_LEVELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=190">MAX_VALID_POWER_LEVELS</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=30">DependencyToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td><p>A token that represents the right to add a dependency upon another
element. Should first be registered with Power Broker via
ElementControl.RegisterDependencyToken of the required element.</p>
</td>
        </tr>
        <tr id="LeaseToken">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=182">LeaseToken</a></td>
            <td>
                <code>zx/Handle</code></td>
            <td></td>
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

*Defined in [fuchsia.power.broker/broker.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=433)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="status_provider">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.broker/broker.fidl;l=434">status_provider</a></td>
            <td>
                <code>fuchsia.power.broker/ElementInfoProvider</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
