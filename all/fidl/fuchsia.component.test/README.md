<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component.test



## **PROTOCOLS**

## Counter {#Counter}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuchsia-component/tests/test.test.fidl;l=7)*

<p>A 32-bit counter.</p>


### GetAndIncrement {#Counter.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>


#### Request {#Counter.GetAndIncrement_Request}
&lt;EMPTY&gt;


#### Response {#Counter.GetAndIncrement_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## CounterV2 {#CounterV2}
*Defined in [fuchsia.component.test/test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuchsia-component/tests/test.test.fidl;l=15)*

<p>A new, 64-bit counter.</p>


### GetAndIncrement {#CounterV2.GetAndIncrement}

<p>Return the current counter value, then increment it.</p>


#### Request {#CounterV2.GetAndIncrement_Request}
&lt;EMPTY&gt;


#### Response {#CounterV2.GetAndIncrement_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## RealmBuilder {#RealmBuilder}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=170)*

<p>This stateful protocol can be used to construct a new component realm at
runtime. This new realm is built iteratively by calling the methods on this
protocol to add new components and capability routes between them. Due to
the stateful nature of this protocol, one realm may be constructed per
connection.</p>
<p>Once the realm details are successfully processed, <code>Commit</code> should be called
to produce a URL which can be used to create the component.</p>


### Commit {#RealmBuilder.Commit}

<p>Assembles the realm being constructed and returns the URL for the root
component in the realm, which may then be used to create a new component
in any collection where fuchsia-test-component is properly set up.</p>


#### Request {#RealmBuilder.Commit_Request}
&lt;EMPTY&gt;


#### Response {#RealmBuilder.Commit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Commit_Result'>RealmBuilder_Commit_Result</a></code>
            </td>
        </tr></table>

### Contains {#RealmBuilder.Contains}

<p>Returns true if the component exists in this realm.</p>


#### Request {#RealmBuilder.Contains_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.Contains_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>exists</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetComponentDecl {#RealmBuilder.GetComponentDecl}

<p>Returns the current value of a component decl in the realm being
constructed. Note that this cannot retrieve decls through external
URLs, so for example if <code>SetComponent</code> is called with <code>Component::url</code>
and then <code>GetComponentDecl</code> is called with the same moniker, an error
will be returned.</p>


#### Request {#RealmBuilder.GetComponentDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.GetComponentDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_GetComponentDecl_Result'>RealmBuilder_GetComponentDecl_Result</a></code>
            </td>
        </tr></table>

### Init {#RealmBuilder.Init}

<p>Initializes this connection to the framework intermediary. This function
should be called at the stat of every new RealmBuilder
connection, with the <code>pkg_dir_handle</code> argument providing a connection
to the test's package with rx* permissions. Components that are added
with a relative URL are loaded from this directory handle. If this call
is not made, any call to SetComponent with a relative URL will return an
error.</p>


#### Request {#RealmBuilder.Init_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pkg_dir_handle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.Init_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Init_Result'>RealmBuilder_Init_Result</a></code>
            </td>
        </tr></table>

### MarkAsEager {#RealmBuilder.MarkAsEager}

<p>Marks the component and any ancestors of it as eager, ensuring that the
component is started immediately once the realm is bound to.</p>


#### Request {#RealmBuilder.MarkAsEager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.MarkAsEager_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_MarkAsEager_Result'>RealmBuilder_MarkAsEager_Result</a></code>
            </td>
        </tr></table>

### OnMockRunRequest {#RealmBuilder.OnMockRunRequest}

<p>The component framework is requesting that a mock component start
running</p>




#### Response {#RealmBuilder.OnMockRunRequest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
        </tr><tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#MockComponentStartInfo'>MockComponentStartInfo</a></code>
            </td>
        </tr></table>

### OnMockStopRequest {#RealmBuilder.OnMockStopRequest}

<p>The component framework is requesting that a mock component stop
running</p>




#### Response {#RealmBuilder.OnMockStopRequest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
        </tr></table>

### RouteCapability {#RealmBuilder.RouteCapability}

<p>Adds a capability route to the realm being constructed, adding any
necessary offers, exposes, uses, and capability declarations to any
component involved in the route. Note that components added with
<code>Component::url</code> can not be modified, and they are presumed to already
have the declarations needed for the route to be valid. If an error is
returned some of the components in the route may have been updated while
others were not.</p>


#### Request {#RealmBuilder.RouteCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#CapabilityRoute'>CapabilityRoute</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.RouteCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_RouteCapability_Result'>RealmBuilder_RouteCapability_Result</a></code>
            </td>
        </tr></table>

### SetComponent {#RealmBuilder.SetComponent}

<p>Sets the component to the provided component source. If the source is
a <code>Component::decl</code> then a new node is added to the internal tree
structure maintained for this connection. If the source is a
<code>Component::url</code> then a new ChildDecl is added to the parent of the
moniker. If any parents for the component do not exist then they are
added. If a different component already exists under this moniker,
then it is replaced.</p>


#### Request {#RealmBuilder.SetComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#Component'>Component</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.SetComponent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetComponent_Result'>RealmBuilder_SetComponent_Result</a></code>
            </td>
        </tr></table>

### SetMockComponent {#RealmBuilder.SetMockComponent}

<p>Sets the component to be a mock component. A new Component decl is
generated for the component, and assigned a new mock id. This id is
returned by this function, and when the mock component should start
running a new OnMockRunRequest is issued with this same id.</p>


#### Request {#RealmBuilder.SetMockComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.SetMockComponent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetMockComponent_Result'>RealmBuilder_SetMockComponent_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AboveRoot  {#AboveRoot data-text="AboveRoot"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=155)*

<p>The capability route's endpoint exists above the constructed realm, and is
offered to the realm's collection or will be accessed by the parent using
<code>fuchsia.component#Realm</code>.</p>



&lt;EMPTY&gt;

### Debug  {#Debug data-text="Debug"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=159)*

<p>The capability route's endpoint exists in the environment and is offered as
&quot;debug&quot;.</p>



&lt;EMPTY&gt;

### RealmBuilder_Commit_Response  {#RealmBuilder_Commit_Response data-text="RealmBuilder_Commit_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=242)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_Commit_Response.root_component_url">
            <td><code>root_component_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RealmBuilder_GetComponentDecl_Response  {#RealmBuilder_GetComponentDecl_Response data-text="RealmBuilder_GetComponentDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=211)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_GetComponentDecl_Response.component_decl">
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RealmBuilder_Init_Response  {#RealmBuilder_Init_Response data-text="RealmBuilder_Init_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=180)*




&lt;EMPTY&gt;

### RealmBuilder_MarkAsEager_Response  {#RealmBuilder_MarkAsEager_Response data-text="RealmBuilder_MarkAsEager_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=230)*




&lt;EMPTY&gt;

### RealmBuilder_RouteCapability_Response  {#RealmBuilder_RouteCapability_Response data-text="RealmBuilder_RouteCapability_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=224)*




&lt;EMPTY&gt;

### RealmBuilder_SetComponent_Response  {#RealmBuilder_SetComponent_Response data-text="RealmBuilder_SetComponent_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=192)*




&lt;EMPTY&gt;

### RealmBuilder_SetMockComponent_Response  {#RealmBuilder_SetMockComponent_Response data-text="RealmBuilder_SetMockComponent_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=200)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_SetMockComponent_Response.mock_id">
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### RealmBuilderError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RealmBuilderError}
Type: <code>uint32</code>

*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RealmBuilderError.NODE_BEHIND_CHILD_DECL">
            <td><code>NODE_BEHIND_CHILD_DECL</code></td>
            <td><code>0</code></td>
            <td><p>An attempt was made to interact with a component declaration for a
component which is located behind a child declaration, and is thus not
directly available to RealmBuilder.</p>

</td>
        </tr><tr id="RealmBuilderError.NO_SUCH_CHILD">
            <td><code>NO_SUCH_CHILD</code></td>
            <td><code>1</code></td>
            <td><p>An attempt was made to retrieve a child of a component which does not
exist.</p>

</td>
        </tr><tr id="RealmBuilderError.ROOT_CANNOT_BE_SET_TO_URL">
            <td><code>ROOT_CANNOT_BE_SET_TO_URL</code></td>
            <td><code>2</code></td>
            <td><p>The root component cannot have a URL-based source.</p>

</td>
        </tr><tr id="RealmBuilderError.ROOT_CANNOT_BE_EAGER">
            <td><code>ROOT_CANNOT_BE_EAGER</code></td>
            <td><code>3</code></td>
            <td><p>The root component cannot be marked as eager.</p>

</td>
        </tr><tr id="RealmBuilderError.BAD_FIDL">
            <td><code>BAD_FIDL</code></td>
            <td><code>4</code></td>
            <td><p>RealmBuilder failed to parse the FIDL from one of the arguments.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_FIELD">
            <td><code>MISSING_FIELD</code></td>
            <td><code>5</code></td>
            <td><p>A required field was missing in the input.</p>

</td>
        </tr><tr id="RealmBuilderError.ROUTE_TARGETS_EMPTY">
            <td><code>ROUTE_TARGETS_EMPTY</code></td>
            <td><code>6</code></td>
            <td><p>The set of targets for a route is not allowed to be empty.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_ROUTE_SOURCE">
            <td><code>MISSING_ROUTE_SOURCE</code></td>
            <td><code>7</code></td>
            <td><p>The source for the route does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_ROUTE_TARGET">
            <td><code>MISSING_ROUTE_TARGET</code></td>
            <td><code>8</code></td>
            <td><p>A target for the route does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError.ROUTE_SOURCE_AND_TARGET_MATCH">
            <td><code>ROUTE_SOURCE_AND_TARGET_MATCH</code></td>
            <td><code>9</code></td>
            <td><p>A target for the route is equal to the source, and it is impossible to
route a component's capability to itself.</p>

</td>
        </tr><tr id="RealmBuilderError.VALIDATION_ERROR">
            <td><code>VALIDATION_ERROR</code></td>
            <td><code>10</code></td>
            <td><p>A component manifest has failed validation.</p>

</td>
        </tr><tr id="RealmBuilderError.UNABLE_TO_EXPOSE">
            <td><code>UNABLE_TO_EXPOSE</code></td>
            <td><code>11</code></td>
            <td><p>The requested route is impossible because the capability type cannot be
exposed.</p>

</td>
        </tr><tr id="RealmBuilderError.STORAGE_SOURCE_INVALID">
            <td><code>STORAGE_SOURCE_INVALID</code></td>
            <td><code>12</code></td>
            <td><p>The source of the route is invalid because currently &quot;above root&quot; is the
only supported source for storage capabilities.</p>

</td>
        </tr><tr id="RealmBuilderError.MONIKER_NOT_FOUND">
            <td><code>MONIKER_NOT_FOUND</code></td>
            <td><code>13</code></td>
            <td><p>There is no component in this realm with the given moniker.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_ALREADY_SET">
            <td><code>PKG_DIR_ALREADY_SET</code></td>
            <td><code>14</code></td>
            <td><p>The package directory has already been set for this connection.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_NOT_SET">
            <td><code>PKG_DIR_NOT_SET</code></td>
            <td><code>15</code></td>
            <td><p>Unable to load component from package, the package dir is not set.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_IO_ERROR">
            <td><code>PKG_DIR_IO_ERROR</code></td>
            <td><code>16</code></td>
            <td><p>Failed to load component from package due to IO error.</p>

</td>
        </tr><tr id="RealmBuilderError.FAILED_TO_LOAD_COMPONENT_DECL">
            <td><code>FAILED_TO_LOAD_COMPONENT_DECL</code></td>
            <td><code>17</code></td>
            <td><p>Failed to load the component decl.</p>

</td>
        </tr><tr id="RealmBuilderError.INVALID_CAPABILITY_FROM_DEBUG">
            <td><code>INVALID_CAPABILITY_FROM_DEBUG</code></td>
            <td><code>18</code></td>
            <td><p>An invalid capability was requested from the &quot;debug&quot; route endpoint.</p>
<p>Only protocols may be requested from the &quot;debug&quot; route endpoint in
RealmBuilder.</p>

</td>
        </tr></table>



## **TABLES**

### CapabilityRoute  {#CapabilityRoute data-text="CapabilityRoute"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=103)*

<p>A capability route, denoting where a capability comes from and where it goes
to.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRoute.capability">
            <td>1</td>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td><p>The capability to route</p>

</td>
        </tr><tr id="CapabilityRoute.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#RouteEndpoint'>RouteEndpoint</a></code>
            </td>
            <td><p>Where the capability comes from</p>

</td>
        </tr><tr id="CapabilityRoute.targets">
            <td>3</td>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteEndpoint'>RouteEndpoint</a>&gt;[100]</code>
            </td>
            <td><p>Where the capability goes to</p>

</td>
        </tr><tr id="CapabilityRoute.force_route">
            <td>4</td>
            <td><code>force_route</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true any components loaded in from the package will be modified as
needed to make the route valid. If false the package-local components
will not be modified.</p>

</td>
        </tr></table>

### DirectoryCapability  {#DirectoryCapability data-text="DirectoryCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=132)*

<p>A directory capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryCapability.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryCapability.path">
            <td>2</td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryCapability.rights">
            <td>3</td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MockComponentStartInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MockComponentStartInfo data-text="MockComponentStartInfo"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=87)*

<p>The handles a mock component uses to consume capabilities from and provide
capabilities to the framework.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MockComponentStartInfo.ns">
            <td>1</td>
            <td><code>ns</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;[32]</code>
            </td>
            <td>
</td>
        </tr><tr id="MockComponentStartInfo.outgoing_dir">
            <td>2</td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### ProtocolCapability  {#ProtocolCapability data-text="ProtocolCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=127)*

<p>A protocol capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ProtocolCapability.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr></table>

### StorageCapability  {#StorageCapability data-text="StorageCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=139)*

<p>A storage capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StorageCapability.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="StorageCapability.path">
            <td>2</td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Capability [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Capability data-text="Capability"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=120)*

<p>A capability to be routed</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Capability.protocol">
            <td>1</td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolCapability'>ProtocolCapability</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability.directory">
            <td>2</td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#DirectoryCapability'>DirectoryCapability</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability.storage">
            <td>3</td>
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#StorageCapability'>StorageCapability</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Component [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Component data-text="Component"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=95)*

<p>A component to be added to the realm, which is either a component
declaration that RealmBuilder should provide or an external URL that should
be referenced in a child decl.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Component.decl">
            <td>1</td>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Component.url">
            <td>2</td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr><tr id="Component.legacy_url">
            <td>3</td>
            <td><code>legacy_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_Commit_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_Commit_Result data-text="RealmBuilder_Commit_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=242)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_Commit_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Commit_Response'>RealmBuilder_Commit_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_Commit_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_GetComponentDecl_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_GetComponentDecl_Result data-text="RealmBuilder_GetComponentDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=211)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_GetComponentDecl_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_GetComponentDecl_Response'>RealmBuilder_GetComponentDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_GetComponentDecl_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_Init_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_Init_Result data-text="RealmBuilder_Init_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=180)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_Init_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Init_Response'>RealmBuilder_Init_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_Init_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_MarkAsEager_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_MarkAsEager_Result data-text="RealmBuilder_MarkAsEager_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=230)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_MarkAsEager_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_MarkAsEager_Response'>RealmBuilder_MarkAsEager_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_MarkAsEager_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_RouteCapability_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_RouteCapability_Result data-text="RealmBuilder_RouteCapability_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=224)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_RouteCapability_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_RouteCapability_Response'>RealmBuilder_RouteCapability_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_RouteCapability_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_SetComponent_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_SetComponent_Result data-text="RealmBuilder_SetComponent_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=192)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_SetComponent_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetComponent_Response'>RealmBuilder_SetComponent_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_SetComponent_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_SetMockComponent_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_SetMockComponent_Result data-text="RealmBuilder_SetMockComponent_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=200)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_SetMockComponent_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetMockComponent_Response'>RealmBuilder_SetMockComponent_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_SetMockComponent_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RouteEndpoint [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#RouteEndpoint data-text="RouteEndpoint"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=146)*

<p>The endpoint of a capability route, describing either the provider or
consumer of a capability.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RouteEndpoint.component">
            <td>1</td>
            <td><code>component</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="RouteEndpoint.above_root">
            <td>2</td>
            <td><code>above_root</code></td>
            <td>
                <code><a class='link' href='#AboveRoot'>AboveRoot</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RouteEndpoint.debug">
            <td>3</td>
            <td><code>debug</code></td>
            <td>
                <code><a class='link' href='#Debug'>Debug</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_LEN_ROUTE_ENDPOINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=83">MAX_LEN_ROUTE_ENDPOINTS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_MOCK_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=82">MAX_MOCK_ID_LENGTH</a></td>
            <td>
                    <code>1000</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



