<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.framework

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## CompositeNodeManager {#CompositeNodeManager}
*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=79)*
<p>Protocol through which board drivers can create composite node specs.</p>
<p>Composite node specs are created at runtime to dynamically bridge the
static bind rules of a composite driver with the dynamic bind properties
of nodes in the system so that the driver bind rules are more generic and reusable.</p>


### AddSpec {#CompositeNodeManager.AddSpec}

<p>Adds the given composite node specification to the driver framework.</p>



#### Request {#CompositeNodeManager.AddSpec_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CompositeNodeSpec'>CompositeNodeSpec</a></code>
            </td>
        </tr>
</table>


#### Response {#CompositeNodeManager.AddSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CompositeNodeManager_AddSpec_Result'>CompositeNodeManager_AddSpec_Result</a></code>
            </td>
        </tr>
</table>

## Driver {#Driver}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=17)*
<p>This protocol is used by the Driver Framework's Driver Host to communicate various messages and
lifecycle hooks to the driver. The connection for this protocol is established through the
|DriverRegistration| defined in the <code>driver_symbols</code> library.</p>
<p>Once the driver has closed its server end, the Driver Framework will initiate the shutdown
of all dispatchers belonging to this driver.</p>


### HealthCheck {#Driver.HealthCheck}

<p>Requests the driver to perform a self-diagnostic check.</p>
<p>The Driver Host never issues <code>HealthCheck</code> between <code>Driver.Suspend</code> and
the completion of <code>Driver.Resume</code>, answering
<code>HealthCheckError.INVALID_STATE</code> itself while the driver is suspended or
transitioning power states.</p>



#### Request {#Driver.HealthCheck_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#HealthCheckRequest'>HealthCheckRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Driver.HealthCheck_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Health_HealthCheck_Result'>Health_HealthCheck_Result</a></code>
            </td>
        </tr>
</table>

### OnHealthAlert {#Driver.OnHealthAlert}

<p>Proactively emitted by the driver when it detects an asynchronous
self-fault or suspects an upstream/downstream neighbor.</p>




#### Response {#Driver.OnHealthAlert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>alert</code></td>
            <td>
                <code><a class='link' href='#HealthAlert'>HealthAlert</a></code>
            </td>
        </tr>
</table>

### Resume {#Driver.Resume}

<p>Returns when the driver has resumed the hardware.
This is called when the power framework requests the power element move to the on power state.
The driver should turn the hardware back on as a response to this call.</p>
<p>|power_element_lease| is the lease associated with the current wake if the
wake was from a wake vector. Otherwise it is None.</p>
<p>Note on execution order after a resume is requested by the power element:</p>
<ul>
<li>This method is called (the dispatcher does not accept any other work at this point)</li>
<li>Once this method completes, dispatchers start accepting new work in the work queue</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Driver.Resume_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>power_element_lease</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#LeaseToken'>LeaseToken</a></code>
            </td>
        </tr>
</table>


#### Response {#Driver.Resume_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Driver_Resume_Result'>Driver_Resume_Result</a></code>
            </td>
        </tr>
</table>

### Start {#Driver.Start}

<p>Starts the driver with the given |start_args|.</p>
<p>Drivers should finish their initial setup and enumeration before returning from |Start|.
In particular they should enumerate all currently available nodes by utilizing
<code>fuchsia.driver.framework/Node.AddChild</code> and waiting for all calls to be completed.</p>
<p>The Framework will not consider the driver to be started until this call has returned
successfully. Therefore a driver will not have |Stop| called on it until after it has
replied to |Start| successfully.</p>
<p>If a driver returns an error, it will not have |Stop| called on it before the
Driver Framework initiates shutdown of the driver's dispatchers. Therefore it should have
performed all necessary cleanup before returning an error.</p>



#### Request {#Driver.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>start_args</code></td>
            <td>
                <code><a class='link' href='#DriverStartArgs'>DriverStartArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#Driver.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Driver_Start_Result'>Driver_Start_Result</a></code>
            </td>
        </tr>
</table>

### Stop {#Driver.Stop}

<p>Stops the driver. To stop, the driver should teardown any resources it set up in or after
|Start|. This is a one-way FIDL method. When the driver has completed stopping, it should
close its server end. Asynchronous operations should fully complete before closing
the server end.</p>



#### Request {#Driver.Stop_Request}

&lt;EMPTY&gt;


### Suspend {#Driver.Suspend}

<p>Returns when the driver has suspended the hardware.
This is called when the power element requests the off power state.
The driver should turn off the hardware as a response to this call.</p>
<p>Note on execution order after a suspend is requested by the power element:</p>
<ul>
<li>dispatchers stop accepting new work in the work queue</li>
<li>dispatcher drains previously queued work</li>
<li>Once all work is drained, this method is called</li>
</ul>
<p>The driver will not immediately |Stop| after it has been suspended.
It will first go through |Resume| before it is told to |Stop|.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Driver.Suspend_Request}

&lt;EMPTY&gt;


#### Response {#Driver.Suspend_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Driver_Suspend_Result'>Driver_Suspend_Result</a></code>
            </td>
        </tr>
</table>

## Health {#Health}
*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=141)*
<p>Protocol composed into <code>Driver</code> for performing active health checks and
receiving proactive health alerts.</p>


### HealthCheck {#Health.HealthCheck}

<p>Requests the driver to perform a self-diagnostic check.</p>
<p>The Driver Host never issues <code>HealthCheck</code> between <code>Driver.Suspend</code> and
the completion of <code>Driver.Resume</code>, answering
<code>HealthCheckError.INVALID_STATE</code> itself while the driver is suspended or
transitioning power states.</p>



#### Request {#Health.HealthCheck_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#HealthCheckRequest'>HealthCheckRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Health.HealthCheck_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Health_HealthCheck_Result'>Health_HealthCheck_Result</a></code>
            </td>
        </tr>
</table>

### OnHealthAlert {#Health.OnHealthAlert}

<p>Proactively emitted by the driver when it detects an asynchronous
self-fault or suspects an upstream/downstream neighbor.</p>




#### Response {#Health.OnHealthAlert_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>alert</code></td>
            <td>
                <code><a class='link' href='#HealthAlert'>HealthAlert</a></code>
            </td>
        </tr>
</table>

## Node {#Node}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=352)*
<p>Protocol through which a driver manages a node that it is bound to.
Drivers should maintain their client connection to the node. Dropping
the client connection while the driver is running will cause the
driver framework to remove the driver and node from the topology.
If the driver has set <code>host_restart_on_crash</code> to "true" in their
component manifest, dropping the connection will initiate a restart of
the driver host and driver.</p>


### AddChild {#Node.AddChild}

<p>Adds a child node to this node.</p>
<p>If <code>node</code> is present, this driver takes responsibility for binding to
the newly created child. Otherwise, the driver framework will locate an
appropriate driver to bind the child to.</p>



#### Request {#Node.AddChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#NodeAddArgs'>NodeAddArgs</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#NodeController'>NodeController</a></code>
            </td>
        </tr>
        <tr>
            <td><code>node</code></td>
            <td>
                <code>server_end:<a class='link' href='#Node'>Node</a>?</code>
            </td>
        </tr>
</table>


#### Response {#Node.AddChild_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Result'>Node_AddChild_Result</a></code>
            </td>
        </tr>
</table>

### ProvideResource {#Node.ProvideResource}

<p>Provides a resource that other nodes can depend on. The lifetime of the
provided resource is tied to the <code>controller</code> client connection. Dropping
the client connection will cause the resource to be removed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Node.ProvideResource_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>resource</code></td>
            <td>
                <code><a class='link' href='#ResourceArgs'>ResourceArgs</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#ResourceController'>ResourceController</a></code>
            </td>
        </tr>
</table>


#### Response {#Node.ProvideResource_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_ProvideResource_Result'>Node_ProvideResource_Result</a></code>
            </td>
        </tr>
</table>

## NodeController {#NodeController}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=266)*
<p>Protocol through which a parent node controls one of its children.</p>


### OnBind {#NodeController.OnBind}

<p>Event that is triggered when the associated <code>Node</code> is bound to a driver.
Replaced with WaitForDriver.</p>




#### Response {#NodeController.OnBind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeControllerOnBindRequest'>NodeControllerOnBindRequest</a></code>
            </td>
        </tr>
</table>

### Remove {#NodeController.Remove}

<p>Removes the node and all of its children.</p>



#### Request {#NodeController.Remove_Request}

&lt;EMPTY&gt;


### RequestBind {#NodeController.RequestBind}

<p>Request that the framework attempts to bind a driver to this node.
This is an <em>additional</em> request for binding as the framework attempts to bind a node once
when the node is created.</p>
<ul>
<li>error <code>ZX_ERR_ALREADY_BOUND</code> if the node is already bound and <code>force_rebind</code> is false.</li>
<li>error <code>ZX_ERR_ALREADY_EXISTS</code> if the node has an outstanding |RequestBind| call which has
not completed.</li>
</ul>



#### Request {#NodeController.RequestBind_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeControllerRequestBindRequest'>NodeControllerRequestBindRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#NodeController.RequestBind_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeController_RequestBind_Result'>NodeController_RequestBind_Result</a></code>
            </td>
        </tr>
</table>

### WaitForDriver {#NodeController.WaitForDriver}

<p>Hanging get style call that returns a terminal state for the associated <code>Node</code>,
or the composite node that is parented by this node.
For a successfully started driver this returns immediately with the token of the
node that the driver started on.
If an error happens we wait until bootup is complete, which is when all drivers that
can bind and start have done so, before returning the error.</p>



#### Request {#NodeController.WaitForDriver_Request}

&lt;EMPTY&gt;


#### Response {#NodeController.WaitForDriver_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeController_WaitForDriver_Result'>NodeController_WaitForDriver_Result</a></code>
            </td>
        </tr>
</table>

## NodeManager {#NodeManager}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=426)*
<p>Protocol through which a client can add a Node2 to the driver topology.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### AddNode {#NodeManager.AddNode}

<p>Adds a Node2 to the driver framework.</p>



#### Request {#NodeManager.AddNode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node2'>Node2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#NodeController'>NodeController</a></code>
            </td>
        </tr>
        <tr>
            <td><code>node_ref</code></td>
            <td>
                <code>server_end:<a class='link' href='#Node'>Node</a>?</code>
            </td>
        </tr>
</table>


#### Response {#NodeManager.AddNode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeManager_AddNode_Result'>NodeManager_AddNode_Result</a></code>
            </td>
        </tr>
</table>

## ResourceController {#ResourceController}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=376)*
<p>Protocol through which the resource's provider can use to control it.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Remove {#ResourceController.Remove}

<p>Removes the resource.</p>



#### Request {#ResourceController.Remove_Request}

&lt;EMPTY&gt;



## **STRUCTS**

### BindRule2  {#BindRule2 data-text="BindRule2"}
*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=16)*
<p>Represents a bind rule in a parent specification.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BindRule2.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#NodePropertyKeyString'>NodePropertyKeyString</a></code>
            </td>
            <td><p>Property key.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BindRule2.condition">
            <td><code>condition</code></td>
            <td>
                <code><a class='link' href='#Condition'>Condition</a></code>
            </td>
            <td><p>Condition for evaluating the property values in
the matching process. The values must be ACCEPT
or REJECT.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="BindRule2.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodePropertyValue'>NodePropertyValue</a>&gt;:64</code>
            </td>
            <td><p>A list of property values. Must not be empty. The property
values must be the same type.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CompositeNodeManager_AddSpec_Response  {#CompositeNodeManager_AddSpec_Response data-text="CompositeNodeManager_AddSpec_Response"}
*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=81)*

&lt;EMPTY&gt;

### Driver_Resume_Response  {#Driver_Resume_Response data-text="Driver_Resume_Response"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=70)*

&lt;EMPTY&gt;

### Driver_Start_Response  {#Driver_Start_Response data-text="Driver_Start_Response"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=35)*

&lt;EMPTY&gt;

### Driver_Suspend_Response  {#Driver_Suspend_Response data-text="Driver_Suspend_Response"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=55)*

&lt;EMPTY&gt;

### HealthDiagnosticItem  {#HealthDiagnosticItem data-text="HealthDiagnosticItem"}
*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=76)*
<p>Key-value diagnostic property captured during a driver health check.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HealthDiagnosticItem.key">
            <td><code>key</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="HealthDiagnosticItem.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HealthDiagnosticValue'>HealthDiagnosticValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NodeController_RequestBind_Response  {#NodeController_RequestBind_Response data-text="NodeController_RequestBind_Response"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=284)*

&lt;EMPTY&gt;

### NodeManager_AddNode_Response  {#NodeManager_AddNode_Response data-text="NodeManager_AddNode_Response"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=432)*

&lt;EMPTY&gt;

### NodeProperty2  {#NodeProperty2 data-text="NodeProperty2"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=71)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodeProperty2.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#NodePropertyKeyString'>NodePropertyKeyString</a></code>
            </td>
            <td><p>Property key.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NodeProperty2.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValue'>NodePropertyValue</a></code>
            </td>
            <td><p>Property value.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NodePropertyEntry2  {#NodePropertyEntry2 data-text="NodePropertyEntry2"}
*Defined in [fuchsia.driver.framework/driver_start_args.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_start_args.fidl;l=17)*
<p>Contains the node properties that belong to a node.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NodePropertyEntry2.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#NodeName'>NodeName</a></code>
            </td>
            <td><p>Name of the node that has |node_properties|.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NodePropertyEntry2.properties">
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#NodeProperties'>NodeProperties</a></code>
            </td>
            <td><p>Node properties that belong to the node whose name is |node_name|. If
the node is a composite then |properties| is empty and does not contain
its parents' properties.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Node_AddChild_Response  {#Node_AddChild_Response data-text="Node_AddChild_Response"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=362)*

&lt;EMPTY&gt;

### Node_ProvideResource_Response  {#Node_ProvideResource_Response data-text="Node_ProvideResource_Response"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=371)*

&lt;EMPTY&gt;

### ParentSpec2  {#ParentSpec2 data-text="ParentSpec2"}
*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=33)*
<p>Specification for a node that parents the composite node created from the
composite node specification.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ParentSpec2.bind_rules">
            <td><code>bind_rules</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BindRule2'>BindRule2</a>&gt;:64</code>
            </td>
            <td><p>Parent's bind rules. Property keys must be unique. Must not be empty.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ParentSpec2.properties">
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeProperty2'>NodeProperty2</a>&gt;:64</code>
            </td>
            <td><p>Properties for matching against a composite driver's bind rules.
Keys must be unique and string-based.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ResourceProperty  {#ResourceProperty data-text="ResourceProperty"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=382)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ResourceProperty.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Key for the property.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ResourceProperty.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ResourcePropertyValue'>ResourcePropertyValue</a></code>
            </td>
            <td><p>Value for the property.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BusType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BusType data-text="BusType"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=124)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BusType.PLATFORM">
<td><h3 id="BusType.PLATFORM" class="add-link hide-from-toc">PLATFORM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="BusType.ACPI">
<td><h3 id="BusType.ACPI" class="add-link hide-from-toc">ACPI</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="BusType.DEVICE_TREE">
<td><h3 id="BusType.DEVICE_TREE" class="add-link hide-from-toc">DEVICE_TREE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="BusType.PCI">
<td><h3 id="BusType.PCI" class="add-link hide-from-toc">PCI</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="BusType.USB">
<td><h3 id="BusType.USB" class="add-link hide-from-toc">USB</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="BusType.GPIO">
<td><h3 id="BusType.GPIO" class="add-link hide-from-toc">GPIO</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="BusType.I2C">
<td><h3 id="BusType.I2C" class="add-link hide-from-toc">I2C</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="BusType.SPI">
<td><h3 id="BusType.SPI" class="add-link hide-from-toc">SPI</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="BusType.SDIO">
<td><h3 id="BusType.SDIO" class="add-link hide-from-toc">SDIO</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="BusType.UART">
<td><h3 id="BusType.UART" class="add-link hide-from-toc">UART</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="BusType.SPMI">
<td><h3 id="BusType.SPMI" class="add-link hide-from-toc">SPMI</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="BusType.USB_PERIPHERAL">
<td><h3 id="BusType.USB_PERIPHERAL" class="add-link hide-from-toc">USB_PERIPHERAL</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="BusType.VIRTIO">
<td><h3 id="BusType.VIRTIO" class="add-link hide-from-toc">VIRTIO</h3></td>
            <td><code>13</code></td>
            <td></td>
        </tr>
</table>

### CompositeNodeSpecError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompositeNodeSpecError data-text="CompositeNodeSpecError"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=59)*
<p>Error codes for the CompositeNodeManager protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompositeNodeSpecError.MISSING_ARGS">
<td><h3 id="CompositeNodeSpecError.MISSING_ARGS" class="add-link hide-from-toc">MISSING_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>An argument of the composite node spec was not provided.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpecError.EMPTY_NODES">
<td><h3 id="CompositeNodeSpecError.EMPTY_NODES" class="add-link hide-from-toc">EMPTY_NODES</h3></td>
            <td><code>2</code></td>
            <td><p>The given composite node spec's <code>nodes</code> is empty.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpecError.ALREADY_EXISTS">
<td><h3 id="CompositeNodeSpecError.ALREADY_EXISTS" class="add-link hide-from-toc">ALREADY_EXISTS</h3></td>
            <td><code>3</code></td>
            <td><p>The <code>name</code> in the given composite node spec is a duplicate of an already
created composite node spec.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpecError.DRIVER_INDEX_FAILURE">
<td><h3 id="CompositeNodeSpecError.DRIVER_INDEX_FAILURE" class="add-link hide-from-toc">DRIVER_INDEX_FAILURE</h3></td>
            <td><code>4</code></td>
            <td><p>The spec failed to be added to the driver index.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpecError.DUPLICATE_PARENTS">
<td><h3 id="CompositeNodeSpecError.DUPLICATE_PARENTS" class="add-link hide-from-toc">DUPLICATE_PARENTS</h3></td>
            <td><code>5</code></td>
            <td><p>The <code>parents</code> and <code>parents2</code> fields were both specified.</p>
</td>
        </tr>
</table>

### Condition [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Condition data-text="Condition"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=8)*
<p>Represents a bind rule condition.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Condition.UNKNOWN">
<td><h3 id="Condition.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Condition.ACCEPT">
<td><h3 id="Condition.ACCEPT" class="add-link hide-from-toc">ACCEPT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Condition.REJECT">
<td><h3 id="Condition.REJECT" class="add-link hide-from-toc">REJECT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### DeviceAddressStability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceAddressStability data-text="DeviceAddressStability"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=157)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceAddressStability.UNSTABLE_BETWEEN_DRIVER_RESTART">
<td><h3 id="DeviceAddressStability.UNSTABLE_BETWEEN_DRIVER_RESTART" class="add-link hide-from-toc">UNSTABLE_BETWEEN_DRIVER_RESTART</h3></td>
            <td><code>0</code></td>
            <td><p>When the driver is restarted, the device address may change.</p>
</td>
        </tr>
        <tr id="DeviceAddressStability.UNSTABLE_BETWEEN_BOOT">
<td><h3 id="DeviceAddressStability.UNSTABLE_BETWEEN_BOOT" class="add-link hide-from-toc">UNSTABLE_BETWEEN_BOOT</h3></td>
            <td><code>1</code></td>
            <td><p>When the system is restarted, the device address may change.</p>
</td>
        </tr>
        <tr id="DeviceAddressStability.UNSTABLE_BETWEEN_SOFTWARE_UPDATE">
<td><h3 id="DeviceAddressStability.UNSTABLE_BETWEEN_SOFTWARE_UPDATE" class="add-link hide-from-toc">UNSTABLE_BETWEEN_SOFTWARE_UPDATE</h3></td>
            <td><code>2</code></td>
            <td><p>When the system is updated, the device address may change.</p>
</td>
        </tr>
        <tr id="DeviceAddressStability.STABLE">
<td><h3 id="DeviceAddressStability.STABLE" class="add-link hide-from-toc">STABLE</h3></td>
            <td><code>3</code></td>
            <td><p>The device address on the bus is guaranteed stable for the lifetime of the system.</p>
</td>
        </tr>
</table>

### DriverPackageType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DriverPackageType data-text="DriverPackageType"}
Type: <code>uint8</code>

*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=11)*
<p>The type of Fuchsia package that a driver component is inside of.
More details about the various package categories are available at:
https://fuchsia.dev/fuchsia-src/concepts/packages/package#types_of_packages</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriverPackageType.BOOT">
<td><h3 id="DriverPackageType.BOOT" class="add-link hide-from-toc">BOOT</h3></td>
            <td><code>0</code></td>
            <td><p>BOOT packages are inside the Zircon boot image.</p>
</td>
        </tr>
        <tr id="DriverPackageType.BASE">
<td><h3 id="DriverPackageType.BASE" class="add-link hide-from-toc">BASE</h3></td>
            <td><code>1</code></td>
            <td><p>BASE packages are included in the Fuchsia build as static local packages.</p>
</td>
        </tr>
        <tr id="DriverPackageType.CACHED">
<td><h3 id="DriverPackageType.CACHED" class="add-link hide-from-toc">CACHED</h3></td>
            <td><code>2</code></td>
            <td><p>CACHED packages are BASE packages that can be updated during a resolve if a full package
resolver is available.</p>
</td>
        </tr>
        <tr id="DriverPackageType.UNIVERSE">
<td><h3 id="DriverPackageType.UNIVERSE" class="add-link hide-from-toc">UNIVERSE</h3></td>
            <td><code>3</code></td>
            <td><p>UNIVERSE packages get onto the device only when resolved by the full package resolver.</p>
</td>
        </tr>
</table>

### HealthCheckError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HealthCheckError data-text="HealthCheckError"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=43)*
<p>Error codes returned when a health check cannot be completed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HealthCheckError.TIMEOUT">
<td><h3 id="HealthCheckError.TIMEOUT" class="add-link hide-from-toc">TIMEOUT</h3></td>
            <td><code>1</code></td>
            <td><p>The driver did not respond within the level's deadline (dispatcher wedged).</p>
</td>
        </tr>
        <tr id="HealthCheckError.INTERNAL_ERROR">
<td><h3 id="HealthCheckError.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>Internal framework or transport error while routing the check.</p>
</td>
        </tr>
        <tr id="HealthCheckError.NOT_SUPPORTED">
<td><h3 id="HealthCheckError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>3</code></td>
            <td><p>The driver or requested <code>HealthCheckRequest</code> level is not supported.</p>
</td>
        </tr>
        <tr id="HealthCheckError.INVALID_STATE">
<td><h3 id="HealthCheckError.INVALID_STATE" class="add-link hide-from-toc">INVALID_STATE</h3></td>
            <td><code>4</code></td>
            <td><p>The driver is not in the RUNNING state (e.g., Starting, Stopping, Suspended).</p>
</td>
        </tr>
        <tr id="HealthCheckError.UNAVAILABLE">
<td><h3 id="HealthCheckError.UNAVAILABLE" class="add-link hide-from-toc">UNAVAILABLE</h3></td>
            <td><code>5</code></td>
            <td><p>The requested level cannot be evaluated right now: hardware powered
off, suspended, not yet initialized, or transiently busy. Consumers
must treat this as no information, not as unhealthy. <code>PING</code> must never
return this.</p>
</td>
        </tr>
        <tr id="HealthCheckError.COMMUNICATION_ERROR">
<td><h3 id="HealthCheckError.COMMUNICATION_ERROR" class="add-link hide-from-toc">COMMUNICATION_ERROR</h3></td>
            <td><code>6</code></td>
            <td><p>A bus, MMIO, or transport error occurred while performing the check
itself.</p>
</td>
        </tr>
        <tr id="HealthCheckError.NOT_FOUND">
<td><h3 id="HealthCheckError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>7</code></td>
            <td><p>No bound node matched the requested moniker (returned by
<code>fuchsia.driver.development/Manager.RunHealthCheck</code>).</p>
</td>
        </tr>
</table>

### HealthCheckRequest [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HealthCheckRequest data-text="HealthCheckRequest"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=10)*
<p>Specifies the depth and latency budget of a driver health check.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HealthCheckRequest.PING">
<td><h3 id="HealthCheckRequest.PING" class="add-link hide-from-toc">PING</h3></td>
            <td><code>1</code></td>
            <td><p>Software-only liveness: dispatcher responsive, locks acquirable,
in-memory state consistent. No bus I/O (I2C/SPI/DSI); MMIO reads only
if the block is known to be powered and clocked. Must never return
<code>UNAVAILABLE</code>. Recommended: &lt; 1ms. Deadline (enforced by driver-host):
250ms.</p>
</td>
        </tr>
        <tr id="HealthCheckRequest.FAST">
<td><h3 id="HealthCheckRequest.FAST" class="add-link hide-from-toc">FAST</h3></td>
            <td><code>2</code></td>
            <td><p>Bounded, non-destructive hardware reads or progress windows (wait one
frame period for a TE/VSync edge, read a status register over
I2C/DSI). Must not clear read-on-clear registers or disturb active DMA
or scanout. Recommended: &lt; 25ms. Deadline: 2s.</p>
</td>
        </tr>
        <tr id="HealthCheckRequest.DEEP">
<td><h3 id="HealthCheckRequest.DEEP" class="add-link hide-from-toc">DEEP</h3></td>
            <td><code>3</code></td>
            <td><p>Extended self-test / BIST. May interrupt active I/O for the duration of
the check but must restore prior state. Only issued on explicit
operator request (ffx / lab tests), never during framework-initiated
sweeps. Recommended: &lt; 10s. Deadline: 2min.</p>
</td>
        </tr>
</table>

### HealthStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HealthStatus data-text="HealthStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=32)*
<p>Operational health status reported for a driver or condition.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HealthStatus.OK">
<td><h3 id="HealthStatus.OK" class="add-link hide-from-toc">OK</h3></td>
            <td><code>1</code></td>
            <td><p>Driver and hardware are operating within normal parameters.</p>
</td>
        </tr>
        <tr id="HealthStatus.DEGRADED">
<td><h3 id="HealthStatus.DEGRADED" class="add-link hide-from-toc">DEGRADED</h3></td>
            <td><code>2</code></td>
            <td><p>Driver is functioning but experiencing elevated errors, resource leaks,
or quality degradation.</p>
</td>
        </tr>
        <tr id="HealthStatus.UNHEALTHY">
<td><h3 id="HealthStatus.UNHEALTHY" class="add-link hide-from-toc">UNHEALTHY</h3></td>
            <td><code>3</code></td>
            <td><p>Driver or underlying hardware is wedged, unresponsive, or failed initialization.</p>
</td>
        </tr>
</table>

### NodeError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NodeError data-text="NodeError"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=305)*
<p>Error codes for the Node protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NodeError.INTERNAL">
<td><h3 id="NodeError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="NodeError.NODE_REMOVED">
<td><h3 id="NodeError.NODE_REMOVED" class="add-link hide-from-toc">NODE_REMOVED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="NodeError.NAME_MISSING">
<td><h3 id="NodeError.NAME_MISSING" class="add-link hide-from-toc">NAME_MISSING</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="NodeError.NAME_INVALID">
<td><h3 id="NodeError.NAME_INVALID" class="add-link hide-from-toc">NAME_INVALID</h3></td>
            <td><code>4</code></td>
            <td><p>The Node's name is invalid. Specifically, it must not contain a period
in its name.</p>
</td>
        </tr>
        <tr id="NodeError.NAME_ALREADY_EXISTS">
<td><h3 id="NodeError.NAME_ALREADY_EXISTS" class="add-link hide-from-toc">NAME_ALREADY_EXISTS</h3></td>
            <td><code>5</code></td>
            <td><p>A sibling Node exists with the same name.</p>
</td>
        </tr>
        <tr id="NodeError.OFFER_SOURCE_NAME_MISSING">
<td><h3 id="NodeError.OFFER_SOURCE_NAME_MISSING" class="add-link hide-from-toc">OFFER_SOURCE_NAME_MISSING</h3></td>
            <td><code>6</code></td>
            <td><p>An offer for this Node is missing a source name.</p>
</td>
        </tr>
        <tr id="NodeError.OFFER_REF_EXISTS">
<td><h3 id="NodeError.OFFER_REF_EXISTS" class="add-link hide-from-toc">OFFER_REF_EXISTS</h3></td>
            <td><code>7</code></td>
            <td><p>An offer for this Node should not have a source or target.</p>
</td>
        </tr>
        <tr id="NodeError.SYMBOL_NAME_MISSING">
<td><h3 id="NodeError.SYMBOL_NAME_MISSING" class="add-link hide-from-toc">SYMBOL_NAME_MISSING</h3></td>
            <td><code>8</code></td>
            <td><p>A symbol for this Node is missing a name.</p>
</td>
        </tr>
        <tr id="NodeError.SYMBOL_ADDRESS_MISSING">
<td><h3 id="NodeError.SYMBOL_ADDRESS_MISSING" class="add-link hide-from-toc">SYMBOL_ADDRESS_MISSING</h3></td>
            <td><code>9</code></td>
            <td><p>A symbol for this Node is missing an address.</p>
</td>
        </tr>
        <tr id="NodeError.SYMBOL_ALREADY_EXISTS">
<td><h3 id="NodeError.SYMBOL_ALREADY_EXISTS" class="add-link hide-from-toc">SYMBOL_ALREADY_EXISTS</h3></td>
            <td><code>10</code></td>
            <td><p>There is another symbol for this Node with the same name.</p>
</td>
        </tr>
        <tr id="NodeError.UNBIND_CHILDREN_IN_PROGRESS">
<td><h3 id="NodeError.UNBIND_CHILDREN_IN_PROGRESS" class="add-link hide-from-toc">UNBIND_CHILDREN_IN_PROGRESS</h3></td>
            <td><code>11</code></td>
            <td><p>The node is in the process of unbinding all of its children.</p>
</td>
        </tr>
        <tr id="NodeError.UNSUPPORTED_ARGS">
<td><h3 id="NodeError.UNSUPPORTED_ARGS" class="add-link hide-from-toc">UNSUPPORTED_ARGS</h3></td>
            <td><code>12</code></td>
            <td><p>The Node contains unsupported arguments, such as deprecated property keys, offers, or a
<code>devfs_args.class_name</code> that is not permitted for the owning driver component (or has no
owning driver component).</p>
</td>
        </tr>
        <tr id="NodeError.DUPLICATE_PROPERTY_KEYS">
<td><h3 id="NodeError.DUPLICATE_PROPERTY_KEYS" class="add-link hide-from-toc">DUPLICATE_PROPERTY_KEYS</h3></td>
            <td><code>13</code></td>
            <td><p>The Node contains multiple properties with the same key.</p>
</td>
        </tr>
        <tr id="NodeError.OFFER_SOURCE_INSTANCE_FILTER_MISSING">
<td><h3 id="NodeError.OFFER_SOURCE_INSTANCE_FILTER_MISSING" class="add-link hide-from-toc">OFFER_SOURCE_INSTANCE_FILTER_MISSING</h3></td>
            <td><code>14</code></td>
            <td><p>The Node is missing source instance filters,</p>
</td>
        </tr>
        <tr id="NodeError.OFFER_RENAMED_INSTANCES_MISSING">
<td><h3 id="NodeError.OFFER_RENAMED_INSTANCES_MISSING" class="add-link hide-from-toc">OFFER_RENAMED_INSTANCES_MISSING</h3></td>
            <td><code>15</code></td>
            <td><p>The Node is missing renamed instances,</p>
</td>
        </tr>
</table>


## **TABLES**

### BusInfo  {#BusInfo data-text="BusInfo"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=171)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BusInfo.bus">
<td><h3 id="BusInfo.bus" class="add-link hide-from-toc">1</h3></td>
            <td><code>bus</code></td>
            <td>
                <code><a class='link' href='#BusType'>BusType</a></code>
            </td>
            <td><p>The type of bus this node sits on.</p>
</td>
        </tr>
        <tr id="BusInfo.address">
<td><h3 id="BusInfo.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#DeviceAddress'>DeviceAddress</a></code>
            </td>
            <td><p>A unique identifier that describes the identity of this device on the given bus.</p>
</td>
        </tr>
        <tr id="BusInfo.address_stability">
<td><h3 id="BusInfo.address_stability" class="add-link hide-from-toc">3</h3></td>
            <td><code>address_stability</code></td>
            <td>
                <code><a class='link' href='#DeviceAddressStability'>DeviceAddressStability</a></code>
            </td>
            <td><p>How stable the address.</p>
</td>
        </tr>
</table>

### CompositeDriverInfo  {#CompositeDriverInfo data-text="CompositeDriverInfo"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=69)*
<p>Information for a composite driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeDriverInfo.composite_name">
<td><h3 id="CompositeDriverInfo.composite_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>composite_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the composite as specified in the driver's composite bind rules.</p>
</td>
        </tr>
        <tr id="CompositeDriverInfo.driver_info">
<td><h3 id="CompositeDriverInfo.driver_info" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_info</code></td>
            <td>
                <code><a class='link' href='#DriverInfo'>DriverInfo</a></code>
            </td>
            <td><p>General information for the driver.</p>
</td>
        </tr>
</table>

### CompositeDriverMatch  {#CompositeDriverMatch data-text="CompositeDriverMatch"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=78)*
<p>Information for a composite driver that has matched with a composite.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeDriverMatch.composite_driver">
<td><h3 id="CompositeDriverMatch.composite_driver" class="add-link hide-from-toc">1</h3></td>
            <td><code>composite_driver</code></td>
            <td>
                <code><a class='link' href='#CompositeDriverInfo'>CompositeDriverInfo</a></code>
            </td>
            <td><p>Information for the composite driver that has matched.</p>
</td>
        </tr>
        <tr id="CompositeDriverMatch.parent_names">
<td><h3 id="CompositeDriverMatch.parent_names" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of all the parent names, ordered by index.
These names come from the node definitions in the driver's composite bind rules.</p>
</td>
        </tr>
        <tr id="CompositeDriverMatch.primary_parent_index">
<td><h3 id="CompositeDriverMatch.primary_parent_index" class="add-link hide-from-toc">3</h3></td>
            <td><code>primary_parent_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The primary node index. Identified by the primary node in the driver's
composite bind rules.</p>
</td>
        </tr>
</table>

### CompositeInfo  {#CompositeInfo data-text="CompositeInfo"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=92)*
<p>Information for a composite that is defined by a composite node spec.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeInfo.spec">
<td><h3 id="CompositeInfo.spec" class="add-link hide-from-toc">1</h3></td>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#CompositeNodeSpec'>CompositeNodeSpec</a></code>
            </td>
            <td><p>The spec information that this composite node spec was created with.</p>
</td>
        </tr>
        <tr id="CompositeInfo.matched_driver">
<td><h3 id="CompositeInfo.matched_driver" class="add-link hide-from-toc">2</h3></td>
            <td><code>matched_driver</code></td>
            <td>
                <code><a class='link' href='#CompositeDriverMatch'>CompositeDriverMatch</a></code>
            </td>
            <td><p>Information for the node spec that is available only when a driver
has matched to the properties in this spec's parents.</p>
</td>
        </tr>
</table>

### CompositeNodeSpec  {#CompositeNodeSpec data-text="CompositeNodeSpec"}


*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=43)*
<p>Struct that represents a composite node specification.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeNodeSpec.name">
<td><h3 id="CompositeNodeSpec.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The composite node spec's name.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpec.parents2">
<td><h3 id="CompositeNodeSpec.parents2" class="add-link hide-from-toc">3</h3></td>
            <td><code>parents2</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ParentSpec2'>ParentSpec2</a>&gt;</code>
            </td>
            <td><p>The nodes in the composite node spec. Must not be empty. The first node is
the primary node.</p>
</td>
        </tr>
        <tr id="CompositeNodeSpec.driver_host">
<td><h3 id="CompositeNodeSpec.driver_host" class="add-link hide-from-toc">4</h3></td>
            <td><code>driver_host</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>An identifier for the driver host which a driver that binds to this node spec should live
in. All drivers which specify the same identifier will be colocated into the same driver
host. If the driver host hasn't been started, it will be started upon the time the node is
bound to.</p>
</td>
        </tr>
</table>

### CompositeParent  {#CompositeParent data-text="CompositeParent"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=102)*
<p>A parent to a composite that is defined by a composite node spec.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeParent.composite">
<td><h3 id="CompositeParent.composite" class="add-link hide-from-toc">1</h3></td>
            <td><code>composite</code></td>
            <td>
                <code><a class='link' href='#CompositeInfo'>CompositeInfo</a></code>
            </td>
            <td><p>Information about the composite that this is a parent of.</p>
</td>
        </tr>
        <tr id="CompositeParent.index">
<td><h3 id="CompositeParent.index" class="add-link hide-from-toc">2</h3></td>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of this parent in the spec's parents.</p>
</td>
        </tr>
</table>

### Dependency  {#Dependency data-text="Dependency"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=407)*
<p>Represents a dependency that a node has on a resource.
The dependency is resolved by matching a resource against the <code>selector</code>'s constraints.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Dependency.selector">
<td><h3 id="Dependency.selector" class="add-link hide-from-toc">1</h3></td>
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='#Selector'>Selector</a></code>
            </td>
            <td><p>The resources must match the selector's constraints to be depended on.</p>
</td>
        </tr>
        <tr id="Dependency.tags">
<td><h3 id="Dependency.tags" class="add-link hide-from-toc">2</h3></td>
            <td><code>tags</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResourceProperty'>ResourceProperty</a>&gt;:64</code>
            </td>
            <td><p>Additional properties tagged to the resource for driver binding</p>
</td>
        </tr>
</table>

### DevfsAddArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DevfsAddArgs data-text="DevfsAddArgs"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=80)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DevfsAddArgs.connector">
<td><h3 id="DevfsAddArgs.connector" class="add-link hide-from-toc">1</h3></td>
            <td><code>connector</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.device.fs/'>fuchsia.device.fs</a>/<a class='link' href='../fuchsia.device.fs/#Connector'>Connector</a></code>
            </td>
            <td><p>This is the connector to be installed in devfs.
<code>Connect()</code> will be called when a client connects to this node in the filesystem.
Optional: If this is not provided then an empty node will appear in devfs.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.class_name">
<td><h3 id="DevfsAddArgs.class_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>class_name</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td><p>Deprecated: Prefer exposing FIDL service capabilities instead of publishing to devfs.</p>
<p>This is the class name for installing this node in devfs. The owning driver component
(located by walking primary parents while in <code>OwnedByParent</code> state) must be permitted to
use <code>class_name</code> via <code>program.devfs_class_names</code> in raw <code>.cml</code> (or
<code>capabilities[].devfs_class</code> in <code>.dml</code>). Setting <code>program.devfs_class_names</code> (including
<code>[]</code>) replaces the transition allowlist with no fallback; omitting it currently falls back
to the transition allowlist for unmigrated drivers. If <code>class_name</code> is not permitted, or if
no owning driver component is found, <code>Node.AddChild</code> fails with
<code>NodeError.UNSUPPORTED_ARGS</code> and no node is created.</p>
<p>When permitted and recognized in <code>src/devices/bin/driver_manager/devfs/class_names.h</code>, the
node is placed within <code>/dev/class/{class_name}</code>. If permitted (for example via the
transition allowlist or raw <code>.cml</code>) but not recognized in <code>class_names.h</code>, the node is
added via topological path only without a <code>/dev/class/{class_name}</code> entry.
Optional: If this is not provided then the node will only be added via topological path
(allowed even when <code>program.devfs_class_names</code> is <code>[]</code>).</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.inspect">
<td><h3 id="DevfsAddArgs.inspect" class="add-link hide-from-toc">3</h3></td>
            <td><code>inspect</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>This is a vmo of inspect data that will be installed in devfs.
Optional: If this is not provided then the devfs's inspect data will be empty.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.connector_supports">
<td><h3 id="DevfsAddArgs.connector_supports" class="add-link hide-from-toc">4</h3></td>
            <td><code>connector_supports</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device.fs/'>fuchsia.device.fs</a>/<a class='link' href='../fuchsia.device.fs/#ConnectionType'>ConnectionType</a></code>
            </td>
            <td><p>The connection types that are supported by the |connector| given.
The driver framework should handle connection types that are not supported by the
connector.
If not provided, only the device type is assumed as supported by the connector.</p>
</td>
        </tr>
        <tr id="DevfsAddArgs.controller_connector">
<td><h3 id="DevfsAddArgs.controller_connector" class="add-link hide-from-toc">5</h3></td>
            <td><code>controller_connector</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.device.fs/'>fuchsia.device.fs</a>/<a class='link' href='../fuchsia.device.fs/#Connector'>Connector</a></code>
            </td>
            <td><p>This is the controller connector to be installed in devfs.
<code>Connect()</code> will be called when a client connects to the device_controller connection
for this node in the filesystem.
Optional: If this is not provided then the Node will handle the connection natively.
This option should only be used by the compat shim or in tests</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### DeviceCategory  {#DeviceCategory data-text="DeviceCategory"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=24)*
<p>Device categories as provided in the driver's component manifest.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceCategory.category">
<td><h3 id="DeviceCategory.category" class="add-link hide-from-toc">1</h3></td>
            <td><code>category</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="DeviceCategory.subcategory">
<td><h3 id="DeviceCategory.subcategory" class="add-link hide-from-toc">2</h3></td>
            <td><code>subcategory</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
</table>

### DriverInfo  {#DriverInfo data-text="DriverInfo"}


*Defined in [fuchsia.driver.framework/driver_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_info.fidl;l=30)*
<p>General information for a driver, used with both composite and normal drivers.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverInfo.url">
<td><h3 id="DriverInfo.url" class="add-link hide-from-toc">1</h3></td>
            <td><code>url</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>URL of the driver component.</p>
</td>
        </tr>
        <tr id="DriverInfo.name">
<td><h3 id="DriverInfo.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the driver, taken from the first field of the <code>ZIRCON_DRIVER</code>
macro in the driver.</p>
</td>
        </tr>
        <tr id="DriverInfo.colocate">
<td><h3 id="DriverInfo.colocate" class="add-link hide-from-toc">3</h3></td>
            <td><code>colocate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true then the driver should be colocated in its parent's DriverHost.</p>
</td>
        </tr>
        <tr id="DriverInfo.package_type">
<td><h3 id="DriverInfo.package_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>package_type</code></td>
            <td>
                <code><a class='link' href='#DriverPackageType'>DriverPackageType</a></code>
            </td>
            <td><p>The type of package this driver is in.</p>
</td>
        </tr>
        <tr id="DriverInfo.is_fallback">
<td><h3 id="DriverInfo.is_fallback" class="add-link hide-from-toc">5</h3></td>
            <td><code>is_fallback</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true then the driver is a fallback driver. Fallback drivers have a
lesser priority for binding, so they will only be chosen for binding if there
is no non-fallback driver that has matched.</p>
</td>
        </tr>
        <tr id="DriverInfo.device_categories">
<td><h3 id="DriverInfo.device_categories" class="add-link hide-from-toc">6</h3></td>
            <td><code>device_categories</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DeviceCategory'>DeviceCategory</a>&gt;</code>
            </td>
            <td><p>Device categories</p>
</td>
        </tr>
        <tr id="DriverInfo.bind_rules_bytecode">
<td><h3 id="DriverInfo.bind_rules_bytecode" class="add-link hide-from-toc">7</h3></td>
            <td><code>bind_rules_bytecode</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Bind rules which declare set of constraints to evaluate in order to
determine whether the driver indexer should bind this driver to a
device.</p>
</td>
        </tr>
        <tr id="DriverInfo.driver_framework_version">
<td><h3 id="DriverInfo.driver_framework_version" class="add-link hide-from-toc">8</h3></td>
            <td><code>driver_framework_version</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The version of the driver framework that this driver is using.
Supported values are 1 (DFv1) and 2 (DFv2).
If not provided, 1 is the assumed version.</p>
</td>
        </tr>
        <tr id="DriverInfo.is_disabled">
<td><h3 id="DriverInfo.is_disabled" class="add-link hide-from-toc">9</h3></td>
            <td><code>is_disabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the driver is disabled. If true, this driver is not chosen to bind to nodes.</p>
</td>
        </tr>
</table>

### DriverStartArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DriverStartArgs data-text="DriverStartArgs"}


*Defined in [fuchsia.driver.framework/driver_start_args.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_start_args.fidl;l=37)*
<p>Arguments for starting a driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverStartArgs.node">
<td><h3 id="DriverStartArgs.node" class="add-link hide-from-toc">1</h3></td>
            <td><code>node</code></td>
            <td>
                <code>client_end:<a class='link' href='#Node'>Node</a></code>
            </td>
            <td><p>Node that the driver is bound to.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.symbols">
<td><h3 id="DriverStartArgs.symbols" class="add-link hide-from-toc">2</h3></td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeSymbol'>NodeSymbol</a>&gt;:64</code>
            </td>
            <td><p>Symbols provided to the driver, for |node|. These come from the driver
that added |node|, and are filtered to the symbols requested in the bind
program.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.url">
<td><h3 id="DriverStartArgs.url" class="add-link hide-from-toc">3</h3></td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL of the package containing the driver. This is purely informational,
used only to provide data for inspect.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.program">
<td><h3 id="DriverStartArgs.program" class="add-link hide-from-toc">4</h3></td>
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>Information about the driver to start. Currently, we support the
following entries:</p>
<ol>
<li>"binary": a string containing the package-relative path to the
driver binary.</li>
<li>"colocate" (optional): a string containing "true" or "false"
specifying whether the driver should be colocated in the same
driver host as the driver that added |node|. If not specified, the
driver will be launched in a new driver host.</li>
<li>"default_dispatcher_opts" (optional): an array of strings specifying
the options for creating the default dispatcher. A string can be one
of the following:
<ul>
<li><code>allow_sync_calls</code>: allows synchronous calls to be done on the
default dispatcher's thread.</li>
</ul>
</li>
<li>"default_dispatcher_scheduler_role" (optional): the scheduler role to
set for the default dispatcher created for the driver.</li>
<li>"devfs_class_names" (optional, legacy): an array of strings listing
the <code>/dev/class/</code> names this driver may pass in
<code>DevfsAddArgs.class_name</code> (deprecated in favor of FIDL services;
generated from <code>capabilities[].devfs_class</code> in <code>.dml</code>). Fails
driver start with <code>ZX_ERR_INVALID_ARGS</code> if set to any other value
type. Setting this field (including <code>[]</code>, which denies all class
names) replaces the temporary transition allowlist with no
fallback; omitting it currently falls back to the temporary
transition allowlist for unmigrated drivers.</li>
</ol>
</td>
        </tr>
        <tr id="DriverStartArgs.incoming">
<td><h3 id="DriverStartArgs.incoming" class="add-link hide-from-toc">5</h3></td>
            <td><code>incoming</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;:32</code>
            </td>
            <td><p>Incoming namespace provided to the driver.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.outgoing_dir">
<td><h3 id="DriverStartArgs.outgoing_dir" class="add-link hide-from-toc">6</h3></td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>Outgoing directory served by the driver.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.config">
<td><h3 id="DriverStartArgs.config" class="add-link hide-from-toc">7</h3></td>
            <td><code>config</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Configuration passed to the driver.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.node_name">
<td><h3 id="DriverStartArgs.node_name" class="add-link hide-from-toc">8</h3></td>
            <td><code>node_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the node the driver is bound to.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.node_offers">
<td><h3 id="DriverStartArgs.node_offers" class="add-link hide-from-toc">10</h3></td>
            <td><code>node_offers</code></td>
            <td>
                <code><a class='link' href='#NodeOffersVector'>NodeOffersVector</a></code>
            </td>
            <td><p>Node offers of the node the driver is bound to.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.node_token">
<td><h3 id="DriverStartArgs.node_token" class="add-link hide-from-toc">11</h3></td>
            <td><code>node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>Provides a token representing this node which can be exchanged with the
driver framework to discern additional information about this node.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.node_properties_2">
<td><h3 id="DriverStartArgs.node_properties_2" class="add-link hide-from-toc">12</h3></td>
            <td><code>node_properties_2</code></td>
            <td>
                <code><a class='link' href='#NodePropertyDictionary2'>NodePropertyDictionary2</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DriverStartArgs.vmar">
<td><h3 id="DriverStartArgs.vmar" class="add-link hide-from-toc">13</h3></td>
            <td><code>vmar</code></td>
            <td>
                <code>handle&lt;vmar&gt;</code>
            </td>
            <td><p>Root VMAR the driver is mapped into. All child mappings should be placed into this VMAR
if they want to have the same scheduler profile applied to them.</p>
</td>
        </tr>
        <tr id="DriverStartArgs.power_element_args">
<td><h3 id="DriverStartArgs.power_element_args" class="add-link hide-from-toc">14</h3></td>
            <td><code>power_element_args</code></td>
            <td>
                <code><a class='link' href='#PowerElementArgs'>PowerElementArgs</a></code>
            </td>
            <td><p>Handles related to the driver's power elements on products where suspend is enabled by the
<code>fuchsia.power.SuspendEnabled</code> config capability.
If the driver's manifest contains <code>power_managed_dispatchers_enabled = "true"</code> in its
program section, <code>runner_server</code> is retained by the driver host and only <code>token</code> is passed
to the driver; otherwise, if it contains <code>suspend_enabled = "true"</code>, <code>runner_server</code> and
<code>token</code> are passed to the driver; otherwise all handles are dropped. The driver host also
drops all handles if any of <code>control_client</code>, <code>runner_server</code>, or <code>token</code> is missing.
<code>control_client</code> is never passed to the driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DriverStartArgs.log_sink">
<td><h3 id="DriverStartArgs.log_sink" class="add-link hide-from-toc">15</h3></td>
            <td><code>log_sink</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.logger/'>fuchsia.logger</a>/<a class='link' href='../fuchsia.logger/#LogSink'>LogSink</a></code>
            </td>
            <td><p>Log sink channel.</p>
</td>
        </tr>
</table>

### HealthCheckResponse  {#HealthCheckResponse data-text="HealthCheckResponse"}


*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=104)*
<p>Response returned by a driver health check.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthCheckResponse.diagnostics">
<td><h3 id="HealthCheckResponse.diagnostics" class="add-link hide-from-toc">1</h3></td>
            <td><code>diagnostics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HealthDiagnosticItem'>HealthDiagnosticItem</a>&gt;:32</code>
            </td>
            <td><p>Diagnostic key-value telemetry for the driver as a whole (power mode,
activity counters, last-event timestamps), as opposed to a single
condition.</p>
</td>
        </tr>
        <tr id="HealthCheckResponse.conditions">
<td><h3 id="HealthCheckResponse.conditions" class="add-link hide-from-toc">2</h3></td>
            <td><code>conditions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HealthCondition'>HealthCondition</a>&gt;:16</code>
            </td>
            <td><p>Active fault or warning conditions. Absent or empty when the driver is
healthy (<code>HealthStatus.OK</code>). Overall driver status is the maximum
severity across <code>conditions</code> (<code>UNHEALTHY &gt; DEGRADED &gt; OK</code>), or <code>OK</code> if
absent or empty.</p>
</td>
        </tr>
</table>

### HealthCondition  {#HealthCondition data-text="HealthCondition"}


*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=82)*
<p>One condition detected by a driver health check.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthCondition.status">
<td><h3 id="HealthCondition.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#HealthStatus'>HealthStatus</a></code>
            </td>
            <td><p>Severity of this condition. Consumers treat an omitted value as
<code>UNHEALTHY</code>, so always set it.</p>
</td>
        </tr>
        <tr id="HealthCondition.reason_code">
<td><h3 id="HealthCondition.reason_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>reason_code</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Short machine-readable token (e.g. "DSI_CRI_FIFO_WEDGED",
"TE_INTERRUPT_STALLED"). Must be unique within a response.</p>
</td>
        </tr>
        <tr id="HealthCondition.message">
<td><h3 id="HealthCondition.message" class="add-link hide-from-toc">3</h3></td>
            <td><code>message</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>Human-readable detail for this condition.</p>
</td>
        </tr>
        <tr id="HealthCondition.diagnostics">
<td><h3 id="HealthCondition.diagnostics" class="add-link hide-from-toc">4</h3></td>
            <td><code>diagnostics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HealthDiagnosticItem'>HealthDiagnosticItem</a>&gt;:32</code>
            </td>
            <td><p>Diagnostic values specific to this condition.</p>
</td>
        </tr>
        <tr id="HealthCondition.first_observed">
<td><h3 id="HealthCondition.first_observed" class="add-link hide-from-toc">5</h3></td>
            <td><code>first_observed</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
            <td><p>Boot-timeline instant at which this condition was first observed.</p>
</td>
        </tr>
        <tr id="HealthCondition.last_observed">
<td><h3 id="HealthCondition.last_observed" class="add-link hide-from-toc">6</h3></td>
            <td><code>last_observed</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
            <td><p>Boot-timeline instant at which this condition was most recently
observed.</p>
</td>
        </tr>
        <tr id="HealthCondition.occurrence_count">
<td><h3 id="HealthCondition.occurrence_count" class="add-link hide-from-toc">7</h3></td>
            <td><code>occurrence_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of times this condition has been observed since
<code>first_observed</code>.</p>
</td>
        </tr>
</table>

### Node2  {#Node2 data-text="Node2"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=418)*
<p>Represents a node added to the driver topology. The node is created after all of its dependencies
are matched to a resource.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node2.name">
<td><h3 id="Node2.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="Node2.dependencies">
<td><h3 id="Node2.dependencies" class="add-link hide-from-toc">2</h3></td>
            <td><code>dependencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Dependency'>Dependency</a>&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeAddArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeAddArgs data-text="NodeAddArgs"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=196)*
<p>Arguments for adding a node.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeAddArgs.name">
<td><h3 id="NodeAddArgs.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#NodeName'>NodeName</a></code>
            </td>
            <td><p>Name of the node.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.symbols">
<td><h3 id="NodeAddArgs.symbols" class="add-link hide-from-toc">3</h3></td>
            <td><code>symbols</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeSymbol'>NodeSymbol</a>&gt;:64</code>
            </td>
            <td><p>Functions to provide to the driver that is bound to this node.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.devfs_args">
<td><h3 id="NodeAddArgs.devfs_args" class="add-link hide-from-toc">5</h3></td>
            <td><code>devfs_args</code></td>
            <td>
                <code><a class='link' href='#DevfsAddArgs'>DevfsAddArgs</a></code>
            </td>
            <td><p>The arguments for how this node should be added to devfs.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.offers2">
<td><h3 id="NodeAddArgs.offers2" class="add-link hide-from-toc">6</h3></td>
            <td><code>offers2</code></td>
            <td>
                <code><a class='link' href='#NodeOffersVector'>NodeOffersVector</a></code>
            </td>
            <td><p>Capabilities to offer to the driver that is bound to this node.
The driver must ensure these capabilities are added to its outgoing directory or in the
|offers_dictionary| (if any of these are |dictionary_offer| type)
before adding the child node.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.bus_info">
<td><h3 id="NodeAddArgs.bus_info" class="add-link hide-from-toc">7</h3></td>
            <td><code>bus_info</code></td>
            <td>
                <code><a class='link' href='#BusInfo'>BusInfo</a></code>
            </td>
            <td><p>Information that feeds into a structured bus topology for the device. It should
only be specified by bus drivers, ideally those which are included by default.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.properties2">
<td><h3 id="NodeAddArgs.properties2" class="add-link hide-from-toc">8</h3></td>
            <td><code>properties2</code></td>
            <td>
                <code><a class='link' href='#NodeProperties'>NodeProperties</a></code>
            </td>
            <td><p>Properties of the node.</p>
</td>
        </tr>
        <tr id="NodeAddArgs.offers_dictionary">
<td><h3 id="NodeAddArgs.offers_dictionary" class="add-link hide-from-toc">9</h3></td>
            <td><code>offers_dictionary</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>This can be used to provide additional offers, through a dictionary, to the driver that is
bound to this node. The user MUST use the |offers2| field to specify |dictionary_offer|
type offers for offers that exist in this dictionary.</p>
<p>The handle must reference a dictionary that was created with
<code>fuchsia.component.runtime/Capabilities.DictionaryCreate</code> or obtained from an API such as
<code>fuchsia.component/Realm.GetChildOutputDictionary</code>. The |dictionary_offer| capabilities are
looked up in the dictionary when the node is added.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="NodeAddArgs.driver_host">
<td><h3 id="NodeAddArgs.driver_host" class="add-link hide-from-toc">10</h3></td>
            <td><code>driver_host</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>An identifier for the driver host which a driver that binds to this node should live in.
All drivers which specify the same identifier will be colocated into the same driver host.
If the driver host hasn't been started, it will be started upon the time the node is bound
to. Only respected if the driver binds directly to this node. If a composite binds to this
node, then this field will be ignored as it should be expressed in the composite node spec
instead.</p>
</td>
        </tr>
</table>

### NodeControllerOnBindRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeControllerOnBindRequest data-text="NodeControllerOnBindRequest"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=289)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeControllerOnBindRequest.node_token">
<td><h3 id="NodeControllerOnBindRequest.node_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>Provides a token representing this node which can be exchanged with the
driver framework to discern additional information about this node.</p>
</td>
        </tr>
</table>

### NodeControllerRequestBindRequest  {#NodeControllerRequestBindRequest data-text="NodeControllerRequestBindRequest"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=276)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeControllerRequestBindRequest.force_rebind">
<td><h3 id="NodeControllerRequestBindRequest.force_rebind" class="add-link hide-from-toc">1</h3></td>
            <td><code>force_rebind</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true, then the node unbinds from its matched driver before it attempts to
bind through the normal bind process.</p>
</td>
        </tr>
        <tr id="NodeControllerRequestBindRequest.driver_url_suffix">
<td><h3 id="NodeControllerRequestBindRequest.driver_url_suffix" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_url_suffix</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>If this is set, then only drivers matching this URL suffix will be considered in
binding.
E.g: "gpt.cm", "meta/gpt.cm", "fuchsia-boot:///#meta/gpt.cm".</p>
</td>
        </tr>
</table>

### NodeSymbol  {#NodeSymbol data-text="NodeSymbol"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=44)*
<p>Definition of a symbol provided by a driver for a node. A symbol is local to
a driver host.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeSymbol.name">
<td><h3 id="NodeSymbol.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Name of the symbol.</p>
</td>
        </tr>
        <tr id="NodeSymbol.address">
<td><h3 id="NodeSymbol.address" class="add-link hide-from-toc">2</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Virtual address of the symbol, within a driver host's process.</p>
</td>
        </tr>
        <tr id="NodeSymbol.module_name">
<td><h3 id="NodeSymbol.module_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>module_name</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>Module name that provided the symbol.
Will not be provided when the symbol originates from the primary parent.</p>
</td>
        </tr>
</table>

### PowerElementArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerElementArgs data-text="PowerElementArgs"}


*Defined in [fuchsia.driver.framework/driver_start_args.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_start_args.fidl;l=28)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementArgs.control_client">
<td><h3 id="PowerElementArgs.control_client" class="add-link hide-from-toc">1</h3></td>
            <td><code>control_client</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#ElementControl'>ElementControl</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementArgs.runner_server">
<td><h3 id="PowerElementArgs.runner_server" class="add-link hide-from-toc">2</h3></td>
            <td><code>runner_server</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#ElementRunner'>ElementRunner</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementArgs.token">
<td><h3 id="PowerElementArgs.token" class="add-link hide-from-toc">4</h3></td>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power.broker/'>fuchsia.power.broker</a>/<a class='link' href='../fuchsia.power.broker/#DependencyToken'>DependencyToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ResourceArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ResourceArgs data-text="ResourceArgs"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=241)*
<p>Arguments for providing a resource.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ResourceArgs.name">
<td><h3 id="ResourceArgs.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#ResourceName'>ResourceName</a></code>
            </td>
            <td><p>Name of the resource. Required.</p>
</td>
        </tr>
        <tr id="ResourceArgs.properties">
<td><h3 id="ResourceArgs.properties" class="add-link hide-from-toc">2</h3></td>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ResourceProperties'>ResourceProperties</a></code>
            </td>
            <td><p>Properties of the resource. Required.</p>
</td>
        </tr>
        <tr id="ResourceArgs.offers">
<td><h3 id="ResourceArgs.offers" class="add-link hide-from-toc">3</h3></td>
            <td><code>offers</code></td>
            <td>
                <code><a class='link' href='#NodeOffersVector'>NodeOffersVector</a></code>
            </td>
            <td><p>Capabilities the resource offers to the node that depends on it. Required.</p>
</td>
        </tr>
        <tr id="ResourceArgs.bus_info">
<td><h3 id="ResourceArgs.bus_info" class="add-link hide-from-toc">4</h3></td>
            <td><code>bus_info</code></td>
            <td>
                <code><a class='link' href='#BusInfo'>BusInfo</a></code>
            </td>
            <td><p>Information that feeds into a structured bus topology for the device. It should
only be specified by bus drivers, ideally those which are included by default. Optional.</p>
</td>
        </tr>
</table>

### Selector  {#Selector data-text="Selector"}


*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=392)*
<p>Selector used to match resources as a dependency for nodes.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Selector.offers">
<td><h3 id="Selector.offers" class="add-link hide-from-toc">1</h3></td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Offer'>Offer</a>&gt;:128</code>
            </td>
            <td><p>The resource must contain these offers.</p>
</td>
        </tr>
        <tr id="Selector.include_properties">
<td><h3 id="Selector.include_properties" class="add-link hide-from-toc">2</h3></td>
            <td><code>include_properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResourceProperty'>ResourceProperty</a>&gt;:64</code>
            </td>
            <td><p>The resource must contain these properties. The property keys must be unique for
the Selector to be considered valid.</p>
</td>
        </tr>
        <tr id="Selector.exclude_properties">
<td><h3 id="Selector.exclude_properties" class="add-link hide-from-toc">3</h3></td>
            <td><code>exclude_properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResourceProperty'>ResourceProperty</a>&gt;:64</code>
            </td>
            <td><p>The resource must not contain these properties.</p>
</td>
        </tr>
</table>


## **UNIONS**

### CompositeNodeManager_AddSpec_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CompositeNodeManager_AddSpec_Result data-text="CompositeNodeManager_AddSpec_Result"}
*Defined in [fuchsia.driver.framework/composite_node_spec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/composite_node_spec.fidl;l=81)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CompositeNodeManager_AddSpec_Result.response">
<td><h3 id="CompositeNodeManager_AddSpec_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CompositeNodeManager_AddSpec_Response'>CompositeNodeManager_AddSpec_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CompositeNodeManager_AddSpec_Result.err">
<td><h3 id="CompositeNodeManager_AddSpec_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CompositeNodeSpecError'>CompositeNodeSpecError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CompositeNodeManager_AddSpec_Result.framework_err">
<td><h3 id="CompositeNodeManager_AddSpec_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### DeviceAddress [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DeviceAddress data-text="DeviceAddress"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=140)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceAddress.int_value">
<td><h3 id="DeviceAddress.int_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>A fixed integer id, eg a spi bus address</p>
</td>
        </tr>
        <tr id="DeviceAddress.array_int_value">
<td><h3 id="DeviceAddress.array_int_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>array_int_value</code></td>
            <td>
                <code>vector&lt;uint8&gt;:10</code>
            </td>
            <td><p>An array of integers, eg a PCI BDF.</p>
</td>
        </tr>
        <tr id="DeviceAddress.char_int_value">
<td><h3 id="DeviceAddress.char_int_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>char_int_value</code></td>
            <td>
                <code>string:4</code>
            </td>
            <td><p>A uint32 value that can be interpretted as a 4 character sequence.</p>
</td>
        </tr>
        <tr id="DeviceAddress.array_char_int_value">
<td><h3 id="DeviceAddress.array_char_int_value" class="add-link hide-from-toc">4</h3></td>
            <td><code>array_char_int_value</code></td>
            <td>
                <code>vector&lt;string:4&gt;:10</code>
            </td>
            <td><p>An array of character sequences, eg a ACPI node path.</p>
</td>
        </tr>
        <tr id="DeviceAddress.string_value">
<td><h3 id="DeviceAddress.string_value" class="add-link hide-from-toc">5</h3></td>
            <td><code>string_value</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>A generic string, eg the device tree node path.</p>
</td>
        </tr>
</table>

### DriverResult [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DriverResult data-text="DriverResult"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=256)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverResult.driver_started_node_token">
<td><h3 id="DriverResult.driver_started_node_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>driver_started_node_token</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The token that belongs to the node that a driver has started successfully on.</p>
</td>
        </tr>
        <tr id="DriverResult.match_error">
<td><h3 id="DriverResult.match_error" class="add-link hide-from-toc">2</h3></td>
            <td><code>match_error</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>The node failed to find a matching driver or composite spec.</p>
</td>
        </tr>
        <tr id="DriverResult.start_error">
<td><h3 id="DriverResult.start_error" class="add-link hide-from-toc">3</h3></td>
            <td><code>start_error</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Result'>Result</a></code>
            </td>
            <td><p>The driver that bound to the node failed to start successfully.</p>
</td>
        </tr>
</table>

### Driver_Resume_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Driver_Resume_Result data-text="Driver_Resume_Result"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=70)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Driver_Resume_Result.response">
<td><h3 id="Driver_Resume_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Driver_Resume_Response'>Driver_Resume_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Resume_Result.err">
<td><h3 id="Driver_Resume_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Resume_Result.framework_err">
<td><h3 id="Driver_Resume_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Driver_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Driver_Start_Result data-text="Driver_Start_Result"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=35)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Driver_Start_Result.response">
<td><h3 id="Driver_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Driver_Start_Response'>Driver_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Start_Result.err">
<td><h3 id="Driver_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Start_Result.framework_err">
<td><h3 id="Driver_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Driver_Suspend_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Driver_Suspend_Result data-text="Driver_Suspend_Result"}
*Defined in [fuchsia.driver.framework/driver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Driver_Suspend_Result.response">
<td><h3 id="Driver_Suspend_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Driver_Suspend_Response'>Driver_Suspend_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Suspend_Result.err">
<td><h3 id="Driver_Suspend_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Driver_Suspend_Result.framework_err">
<td><h3 id="Driver_Suspend_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### HealthAlert [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#HealthAlert data-text="HealthAlert"}
*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=121)*
<p>Payload of a proactive health alert emitted by a driver via <code>OnHealthAlert</code>.
"Upstream" is what the driver depends on (parents: buses, clocks, power
domains, composite parents). "Downstream" is what depends on the driver
(children / consumers).</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthAlert.self_fault">
<td><h3 id="HealthAlert.self_fault" class="add-link hide-from-toc">1</h3></td>
            <td><code>self_fault</code></td>
            <td>
                <code><a class='link' href='#HealthCheckResponse'>HealthCheckResponse</a></code>
            </td>
            <td><p>The driver detected an internal hardware or software fault, or
recovered from a previously reported fault (when <code>conditions</code> is empty).
Edge-triggered: send when the driver's overall status worsens
(OK-&gt;DEGRADED, DEGRADED-&gt;UNHEALTHY) and again with empty <code>conditions</code>
when it recovers; never per occurrence of an already-reported condition.</p>
</td>
        </tr>
        <tr id="HealthAlert.upstream_neighbor_fault">
<td><h3 id="HealthAlert.upstream_neighbor_fault" class="add-link hide-from-toc">2</h3></td>
            <td><code>upstream_neighbor_fault</code></td>
            <td>
                <code><a class='link' href='#HealthCheckResponse'>HealthCheckResponse</a></code>
            </td>
            <td><p>The driver cannot make progress because an upstream dependency
(parent/bus/clock/power/register provider) is unresponsive or invalid.</p>
</td>
        </tr>
        <tr id="HealthAlert.downstream_neighbor_fault">
<td><h3 id="HealthAlert.downstream_neighbor_fault" class="add-link hide-from-toc">3</h3></td>
            <td><code>downstream_neighbor_fault</code></td>
            <td>
                <code><a class='link' href='#HealthCheckResponse'>HealthCheckResponse</a></code>
            </td>
            <td><p>The driver cannot make progress because a downstream consumer
(child/client) is wedged or failing to drain queues/buffers.</p>
</td>
        </tr>
</table>

### HealthDiagnosticValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#HealthDiagnosticValue data-text="HealthDiagnosticValue"}
*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=66)*
<p>Diagnostic value returned in a HealthCheckResponse.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="HealthDiagnosticValue.string_value">
<td><h3 id="HealthDiagnosticValue.string_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>string_value</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td></td>
        </tr>
        <tr id="HealthDiagnosticValue.int_value">
<td><h3 id="HealthDiagnosticValue.int_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="HealthDiagnosticValue.uint_value">
<td><h3 id="HealthDiagnosticValue.uint_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>uint_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="HealthDiagnosticValue.bool_value">
<td><h3 id="HealthDiagnosticValue.bool_value" class="add-link hide-from-toc">4</h3></td>
            <td><code>bool_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="HealthDiagnosticValue.timestamp">
<td><h3 id="HealthDiagnosticValue.timestamp" class="add-link hide-from-toc">5</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
            <td><p>Boot-timeline instant, e.g. time of the last interrupt or input report.</p>
</td>
        </tr>
</table>

### Health_HealthCheck_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Health_HealthCheck_Result data-text="Health_HealthCheck_Result"}
*Defined in [fuchsia.driver.framework/health.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/health.fidl;l=150)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Health_HealthCheck_Result.response">
<td><h3 id="Health_HealthCheck_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#HealthCheckResponse'>HealthCheckResponse</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_HealthCheck_Result.err">
<td><h3 id="Health_HealthCheck_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#HealthCheckError'>HealthCheckError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Health_HealthCheck_Result.framework_err">
<td><h3 id="Health_HealthCheck_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeController_RequestBind_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NodeController_RequestBind_Result data-text="NodeController_RequestBind_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=284)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeController_RequestBind_Result.response">
<td><h3 id="NodeController_RequestBind_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NodeController_RequestBind_Response'>NodeController_RequestBind_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeController_RequestBind_Result.err">
<td><h3 id="NodeController_RequestBind_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeController_RequestBind_Result.framework_err">
<td><h3 id="NodeController_RequestBind_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeController_WaitForDriver_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeController_WaitForDriver_Result data-text="NodeController_WaitForDriver_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=301)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeController_WaitForDriver_Result.response">
<td><h3 id="NodeController_WaitForDriver_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverResult'>DriverResult</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeController_WaitForDriver_Result.err">
<td><h3 id="NodeController_WaitForDriver_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeController_WaitForDriver_Result.framework_err">
<td><h3 id="NodeController_WaitForDriver_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeManager_AddNode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NodeManager_AddNode_Result data-text="NodeManager_AddNode_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=432)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeManager_AddNode_Result.response">
<td><h3 id="NodeManager_AddNode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NodeManager_AddNode_Response'>NodeManager_AddNode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeManager_AddNode_Result.err">
<td><h3 id="NodeManager_AddNode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#NodeError'>NodeError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeManager_AddNode_Result.framework_err">
<td><h3 id="NodeManager_AddNode_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### NodePropertyValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#NodePropertyValue data-text="NodePropertyValue"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=56)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="NodePropertyValue.int_value">
<td><h3 id="NodePropertyValue.int_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueUint'>NodePropertyValueUint</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodePropertyValue.string_value">
<td><h3 id="NodePropertyValue.string_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>string_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueString'>NodePropertyValueString</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodePropertyValue.bool_value">
<td><h3 id="NodePropertyValue.bool_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>bool_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueBool'>NodePropertyValueBool</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="NodePropertyValue.enum_value">
<td><h3 id="NodePropertyValue.enum_value" class="add-link hide-from-toc">4</h3></td>
            <td><code>enum_value</code></td>
            <td>
                <code><a class='link' href='#NodePropertyValueEnum'>NodePropertyValueEnum</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Node_AddChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_AddChild_Result data-text="Node_AddChild_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=362)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_AddChild_Result.response">
<td><h3 id="Node_AddChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_AddChild_Response'>Node_AddChild_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_AddChild_Result.err">
<td><h3 id="Node_AddChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#NodeError'>NodeError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_AddChild_Result.framework_err">
<td><h3 id="Node_AddChild_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_ProvideResource_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_ProvideResource_Result data-text="Node_ProvideResource_Result"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=371)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_ProvideResource_Result.response">
<td><h3 id="Node_ProvideResource_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_ProvideResource_Response'>Node_ProvideResource_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_ProvideResource_Result.err">
<td><h3 id="Node_ProvideResource_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#NodeError'>NodeError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_ProvideResource_Result.framework_err">
<td><h3 id="Node_ProvideResource_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Offer [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Offer data-text="Offer"}
*Defined in [fuchsia.driver.framework/topology.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=63)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Offer.zircon_transport">
<td><h3 id="Offer.zircon_transport" class="add-link hide-from-toc">1</h3></td>
            <td><code>zircon_transport</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Offer.driver_transport">
<td><h3 id="Offer.driver_transport" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_transport</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Offer.dictionary_offer">
<td><h3 id="Offer.dictionary_offer" class="add-link hide-from-toc">3</h3></td>
            <td><code>dictionary_offer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a></code>
            </td>
            <td><p>An offer that lives in the |offers_dictionary|. This is equivalent to a |zircon_transport|
offer for all other purposes (eg. bind property generation).</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DEVICE_ADDRESS_ARRAY_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=29">MAX_DEVICE_ADDRESS_ARRAY_LEN</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DEVICE_ADDRESS_STR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=30">MAX_DEVICE_ADDRESS_STR_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DRIVER_HOST_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=40">MAX_DRIVER_HOST_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_MODULE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=27">MAX_MODULE_NAME_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAMESPACE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_start_args.fidl;l=14">MAX_NAMESPACE_COUNT</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#MAX_NAMESPACE_COUNT'>MAX_NAMESPACE_COUNT</a></code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NODE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=24">MAX_NODE_NAME_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_OFFER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=20">MAX_OFFER_COUNT</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#MAX_DYNAMIC_OFFER_COUNT'>MAX_DYNAMIC_OFFER_COUNT</a></code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PROPERTY_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=22">MAX_PROPERTY_COUNT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_RESOURCE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=32">MAX_RESOURCE_NAME_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SYMBOL_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=21">MAX_SYMBOL_COUNT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_SYMBOL_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=25">MAX_SYMBOL_NAME_LENGTH</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NodeName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=36">NodeName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NODE_NAME_LENGTH'>MAX_NODE_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
        <tr id="NodeOffersVector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=34">NodeOffersVector</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_OFFER_COUNT'>MAX_OFFER_COUNT</a></code>]</td>
            <td></td>
        </tr>
        <tr id="NodeProperties">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=38">NodeProperties</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_PROPERTY_COUNT'>MAX_PROPERTY_COUNT</a></code>]</td>
            <td></td>
        </tr>
        <tr id="NodePropertyDictionary2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/driver_start_args.fidl;l=34">NodePropertyDictionary2</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='../fidl/'>fidl</a>/<a class='link' href='../fidl/#MAX'>MAX</a></code>]</td>
            <td></td>
        </tr>
        <tr id="NodePropertyKeyString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=13">NodePropertyKeyString</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td></td>
        </tr>
        <tr id="NodePropertyKeyUint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=14">NodePropertyKeyUint</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="NodePropertyValueBool">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=17">NodePropertyValueBool</a></td>
            <td>
                <code>bool</code></td>
            <td></td>
        </tr>
        <tr id="NodePropertyValueEnum">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=18">NodePropertyValueEnum</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td></td>
        </tr>
        <tr id="NodePropertyValueString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=16">NodePropertyValueString</a></td>
            <td>
                <code>string</code>[<code>256</code>]</td>
            <td></td>
        </tr>
        <tr id="NodePropertyValueUint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=15">NodePropertyValueUint</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="ResourceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=183">ResourceName</a></td>
            <td>
                <code>string</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ResourceProperties">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=185">ResourceProperties</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_PROPERTY_COUNT'>MAX_PROPERTY_COUNT</a></code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ResourcePropertyValue">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=193">ResourcePropertyValue</a></td>
            <td>
                <code>fuchsia.driver.framework/NodePropertyValue</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ResourcePropertyValueBool">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=191">ResourcePropertyValueBool</a></td>
            <td>
                <code>bool</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ResourcePropertyValueString">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=189">ResourcePropertyValueString</a></td>
            <td>
                <code>string</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="ResourcePropertyValueUint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.framework/topology.fidl;l=187">ResourcePropertyValueUint</a></td>
            <td>
                <code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>
