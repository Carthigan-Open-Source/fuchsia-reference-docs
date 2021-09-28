<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component



## **PROTOCOLS**

## Binder {#Binder}
*Defined in [fuchsia.component/binder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/binder.fidl;l=20)*

<p>A framework-provided protocol that allows components that use it to bind to
the component that exposes it. The act of connecting to this protocol will
trigger the bind. Thus, this protocol contains no methods. For more details
on binding, see
https://fuchsia.dev/fuchsia-src/concepts/components/v2/lifecycle#binding.</p>
<p>When a component connects to protocol, the component exposing this capability
will be started if it's not already running. Upon a failure to start, the
component framework will close the server end of the channel with a
zx.status epitaph.</p>
<p>Note: The component doesn't need to serve this protocol, it is implemented
by the framework.</p>


## ChildIterator {#ChildIterator}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=148)*

<p>A protocol to iterate over the list of children in a realm.</p>


### Next {#ChildIterator.Next}

<p>Advance the iterator and return the next batch of children.</p>
<p>Returns a vector of <code>ChildRef</code>. Returns an empty vector when there are
no more children.</p>


#### Request {#ChildIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#ChildIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>children</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChildRef'>ChildRef</a>&gt;[128]</code>
            </td>
        </tr></table>

## Realm {#Realm}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=32)*

<p>A protocol used by a component instance to manage its own realm, such as for
binding to its children.</p>
<p>Requests to this protocol are processed in the order they are received.
Clients that wish to send requests in parallel should open multiple
connections.</p>
<p>The component framework provides this service to components that use
<code>fuchsia.component.Realm</code>.</p>


### CreateChild {#Realm.CreateChild}

<p>Creates a child component instance dynamically. When this function
returns successfully, the instance exists, but it may not be running.</p>
<p>The environment of the child instance is determined by the environment
of the collection. <code>decl</code> must not set <code>environment</code>.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGUMENTS</code>: <code>collection</code> is not a valid reference or <code>child</code>
is not a valid declaration.</li>
<li><code>COLLECTION_NOT_FOUND</code>: <code>collection</code> does not exist.</li>
<li><code>INSTANCE_ALREADY_EXISTS</code>: <code>decl.name</code> already exists in <code>collection</code>.</li>
<li><code>INSTANCE_CANNOT_RESOLVE</code>: <code>child</code>'s component declaration failed to resolve
in a <code>SingleRun</code> collection.</li>
<li><code>NO_SPACE</code>: Could not allocate storage for the new instance.</li>
<li><code>INSTANCE_DIED</code>: This realm no longer exists.</li>
</ul>


#### Request {#Realm.CreateChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#CollectionRef'>CollectionRef</a></code>
            </td>
        </tr><tr>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='#ChildDecl'>ChildDecl</a></code>
            </td>
        </tr><tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#CreateChildArgs'>CreateChildArgs</a></code>
            </td>
        </tr></table>


#### Response {#Realm.CreateChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_CreateChild_Result'>Realm_CreateChild_Result</a></code>
            </td>
        </tr></table>

### DestroyChild {#Realm.DestroyChild}

<p>Destroys a dynamically-created component instance. When this function
returns, the instance is destroyed and has stopped running.  However,
cleanup of the component's resources (such as its isolated storage) may
happen in the background after this function returns.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGUMENTS</code>: <code>child</code> is not a valid reference or does not refer
to a dynamic instance.</li>
<li><code>INSTANCE_NOT_FOUND</code>: <code>child</code> does not exist.</li>
<li><code>COLLECTION_NOT_FOUND</code>: <code>collection</code> does not exist.</li>
<li><code>INSTANCE_DIED</code>: This realm no longer exists.</li>
</ul>


#### Request {#Realm.DestroyChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='#ChildRef'>ChildRef</a></code>
            </td>
        </tr></table>


#### Response {#Realm.DestroyChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_DestroyChild_Result'>Realm_DestroyChild_Result</a></code>
            </td>
        </tr></table>

### ListChildren {#Realm.ListChildren}

<p>Returns an iterator that lists all instances in a collection.</p>
<p>NOTE: The results are not guaranteed to be consistent. Instances may be
created or destroyed while the iterator is live, but those changes
won't be observed by the iterator after this method returns.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGUMENTS</code>: <code>collection</code> is not a valid reference or <code>iter</code>
does not have <code>ZX_RIGHT_WAIT</code>.</li>
<li><code>COLLECTION_NOT_FOUND</code>: <code>collection</code> does not exist.</li>
<li><code>INSTANCE_DIED</code>: This realm no longer exists.</li>
<li>If <code>iter</code> does not have standard channel rights, this function may
return <code>ACCESS_DENIED</code> or component manager may close <code>iter</code>.</li>
</ul>


#### Request {#Realm.ListChildren_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#CollectionRef'>CollectionRef</a></code>
            </td>
        </tr><tr>
            <td><code>iter</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ChildIterator'>ChildIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Realm.ListChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_ListChildren_Result'>Realm_ListChildren_Result</a></code>
            </td>
        </tr></table>

### OpenExposedDir {#Realm.OpenExposedDir}

<p>Opens the exposed directory of a child component instance. When this
function successfully returns, <code>exposed_dir</code> is bound to a directory
that contains the capabilities which the child exposed to its realm
via <code>ComponentDecl.exposes</code> (specified via &quot;expose&quot; declarations in
the component's manifest). The child component will not start as a
result of this call. Instead, starting will occur iff the parent binds
to one of the capabilities contained within <code>exposed_dir</code>.</p>
<p><code>exposed_dir</code> is open as long as <code>child</code> exists.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGUMENTS</code>: <code>child</code> is not a valid child reference.</li>
<li><code>INSTANCE_NOT_FOUND</code>: <code>child</code> does not exist.</li>
<li><code>INSTANCE_CANNOT_RESOLVE</code>: <code>child</code>'s component declaration failed to resolve.</li>
<li><code>INSTANCE_DIED</code>: This realm no longer exists.</li>
</ul>


#### Request {#Realm.OpenExposedDir_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='#ChildRef'>ChildRef</a></code>
            </td>
        </tr><tr>
            <td><code>exposed_dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Realm.OpenExposedDir_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenExposedDir_Result'>Realm_OpenExposedDir_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CapabilityRef  {#CapabilityRef data-text="CapabilityRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=48)*

<p>A reference to a capability declared in this component.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CapabilityRef.name">
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ChildRef  {#ChildRef data-text="ChildRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=28)*

<p>A reference to one of the component's child instances.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChildRef.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name assigned to the child by its parent. If <code>collection</code> is set,
<code>name</code> is scoped to <code>collection</code> and the child is a dynamic instance.
Required.</p>

</td>
            <td>No default</td>
        </tr><tr id="ChildRef.collection">
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The collection <code>name</code> belongs to. If omitted, <code>name</code> references a static
instance. This field must be omitted if the <code>ChildRef</code> is being used in
a component declaration. Optional.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### CollectionRef  {#CollectionRef data-text="CollectionRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=40)*

<p>A reference to one of the component's collections.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CollectionRef.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DebugRef  {#DebugRef data-text="DebugRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=25)*

<p>A reference to the environment's debug capabilities.</p>



&lt;EMPTY&gt;

### FrameworkRef  {#FrameworkRef data-text="FrameworkRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=45)*

<p>A reference to the component framework itself.</p>



&lt;EMPTY&gt;

### ParentRef  {#ParentRef data-text="ParentRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=19)*

<p>A reference to a component's parent instance.</p>



&lt;EMPTY&gt;

### Realm_CreateChild_Response  {#Realm_CreateChild_Response data-text="Realm_CreateChild_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=72)*




&lt;EMPTY&gt;

### Realm_DestroyChild_Response  {#Realm_DestroyChild_Response data-text="Realm_DestroyChild_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=87)*




&lt;EMPTY&gt;

### Realm_ListChildren_Response  {#Realm_ListChildren_Response data-text="Realm_ListChildren_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=105)*




&lt;EMPTY&gt;

### Realm_OpenExposedDir_Response  {#Realm_OpenExposedDir_Response data-text="Realm_OpenExposedDir_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=51)*




&lt;EMPTY&gt;

### SelfRef  {#SelfRef data-text="SelfRef"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=22)*

<p>A reference to the component itself.</p>



&lt;EMPTY&gt;



## **ENUMS**

### AllowedOffers [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AllowedOffers}
Type: <code>uint32</code>

*Defined in [fuchsia.component/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/collection_decl.fidl;l=43)*

<p>The kinds of offers that can target the children in a collection.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AllowedOffers.STATIC_ONLY">
            <td><code>STATIC_ONLY</code></td>
            <td><code>1</code></td>
            <td><p>Only static offers may target components in the collection. &quot;Static
offers&quot; are the offers in the <code>ComponentDecl</code> that target the collection
itself.</p>
<p>This is the default behavior.</p>

</td>
        </tr><tr id="AllowedOffers.STATIC_AND_DYNAMIC">
            <td><code>STATIC_AND_DYNAMIC</code></td>
            <td><code>2</code></td>
            <td><p>Both static offers and dynamic offers may target components in the
collection. &quot;Static offers&quot; are the offers in the <code>ComponentDecl</code> that
target the collection itself. &quot;Dynamic offers&quot; are additional offers
that are passed to <code>CreateChild</code> at runtime.</p>

</td>
        </tr></table>

### DependencyType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DependencyType}
Type: <code>uint32</code>

*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=23)*

<p>Describes the type of dependency implied by the capability.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DependencyType.STRONG">
            <td><code>STRONG</code></td>
            <td><code>1</code></td>
            <td><p>A strong dependency which may be required by components that use it.</p>

</td>
        </tr><tr id="DependencyType.WEAK">
            <td><code>WEAK</code></td>
            <td><code>2</code></td>
            <td><p>A weak dependency which is allowed to form a cycle. Components that use
a weak dependency must support the dependency being unavailable at
arbitrary times.</p>

</td>
        </tr><tr id="DependencyType.WEAK_FOR_MIGRATION">
            <td><code>WEAK_FOR_MIGRATION</code></td>
            <td><code>3</code></td>
            <td><p>A weak dependency specifically used to mark cyclic dependencies from
migrated v1 components.</p>

</td>
        </tr></table>

### Durability [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Durability}
Type: <code>uint32</code>

*Defined in [fuchsia.component/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/collection_decl.fidl;l=31)*

<p>The durability of component instances created in a collection.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Durability.PERSISTENT">
            <td><code>PERSISTENT</code></td>
            <td><code>1</code></td>
            <td><p>An instance exists until either it or its parent is destroyed.</p>

</td>
        </tr><tr id="Durability.TRANSIENT">
            <td><code>TRANSIENT</code></td>
            <td><code>2</code></td>
            <td><p>An instance exists until either its parent instance is stopped
or it is explicitly destroyed.</p>

</td>
        </tr><tr id="Durability.SINGLE_RUN">
            <td><code>SINGLE_RUN</code></td>
            <td><code>3</code></td>
            <td><p>An instance is started upon creation and is immediately destroyed when
it stops.</p>

</td>
        </tr></table>

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.component/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/error.fidl;l=7)*

<p>Standard error codes for component framework protocols.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>Component manager encountered an otherwise unspecified error while
performing the operation.</p>

</td>
        </tr><tr id="Error.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>2</code></td>
            <td><p>At least one argument had an invalid format.</p>

</td>
        </tr><tr id="Error.UNSUPPORTED">
            <td><code>UNSUPPORTED</code></td>
            <td><code>3</code></td>
            <td><p>The feature is not yet supported.</p>

</td>
        </tr><tr id="Error.ACCESS_DENIED">
            <td><code>ACCESS_DENIED</code></td>
            <td><code>4</code></td>
            <td><p>The caller did not have permission to perform the specified operation,
or one of the handles provided to the call had insufficient rights.</p>

</td>
        </tr><tr id="Error.INSTANCE_NOT_FOUND">
            <td><code>INSTANCE_NOT_FOUND</code></td>
            <td><code>5</code></td>
            <td><p>The component instance was not found.</p>

</td>
        </tr><tr id="Error.INSTANCE_ALREADY_EXISTS">
            <td><code>INSTANCE_ALREADY_EXISTS</code></td>
            <td><code>6</code></td>
            <td><p>The component instance already exists.</p>

</td>
        </tr><tr id="Error.INSTANCE_CANNOT_START">
            <td><code>INSTANCE_CANNOT_START</code></td>
            <td><code>7</code></td>
            <td><p>The component instance could not be started.</p>

</td>
        </tr><tr id="Error.INSTANCE_CANNOT_RESOLVE">
            <td><code>INSTANCE_CANNOT_RESOLVE</code></td>
            <td><code>8</code></td>
            <td><p>Failed to resolve the component's declaration.</p>

</td>
        </tr><tr id="Error.COLLECTION_NOT_FOUND">
            <td><code>COLLECTION_NOT_FOUND</code></td>
            <td><code>9</code></td>
            <td><p>The component collection was not found.</p>

</td>
        </tr><tr id="Error.RESOURCE_UNAVAILABLE">
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>10</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>

</td>
        </tr><tr id="Error.INSTANCE_DIED">
            <td><code>INSTANCE_DIED</code></td>
            <td><code>11</code></td>
            <td><p>The component instance died unexpectedly.</p>

</td>
        </tr><tr id="Error.RESOURCE_NOT_FOUND">
            <td><code>RESOURCE_NOT_FOUND</code></td>
            <td><code>12</code></td>
            <td><p>The requested resource does not exist.</p>

</td>
        </tr></table>

### EventMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EventMode}
Type: <code>uint32</code>

*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=7)*

<p>Describes the consumption mode of an event.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EventMode.ASYNC">
            <td><code>ASYNC</code></td>
            <td><code>0</code></td>
            <td><p>The event source dispatches the event and doesn't wait for the listener
to handle it.</p>

</td>
        </tr><tr id="EventMode.SYNC">
            <td><code>SYNC</code></td>
            <td><code>1</code></td>
            <td><p>The event source awaits the listener to notify it that it's done handling the event.</p>

</td>
        </tr></table>

### OnTerminate [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OnTerminate}
Type: <code>uint32</code>

*Defined in [fuchsia.component/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/child_decl.fidl;l=54)*

<p>Describes the action to take if this component instance terminates
unexpectedly.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OnTerminate.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td><p>No action, the default</p>

</td>
        </tr><tr id="OnTerminate.REBOOT">
            <td><code>REBOOT</code></td>
            <td><code>1</code></td>
            <td><p>Trigger a graceful system reboot if the component terminates for any
reason. This is a specialized feature gated by Component Framework
security policy.</p>

</td>
        </tr></table>

### StartupMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StartupMode}
Type: <code>uint32</code>

*Defined in [fuchsia.component/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/child_decl.fidl;l=43)*

<p>Describes under what conditions the component may be started.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StartupMode.LAZY">
            <td><code>LAZY</code></td>
            <td><code>0</code></td>
            <td><p>Start component instance only when another instance binds to it.</p>

</td>
        </tr><tr id="StartupMode.EAGER">
            <td><code>EAGER</code></td>
            <td><code>1</code></td>
            <td><p>Start component instance as soon as parent starts. This mode is only
supported for statically declared children -- a dynamic instance may only be
started by binding to it.</p>

</td>
        </tr></table>



## **TABLES**

### ChildDecl  {#ChildDecl data-text="ChildDecl"}


*Defined in [fuchsia.component/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/child_decl.fidl;l=9)*

<p>Statically declares a child component instance.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name assigned to the child by its parent.</p>
<p>Must be non-empty, unique among all siblings, and contain only the
following characters: [a-z0-9-_.].</p>

</td>
        </tr><tr id="ChildDecl.url">
            <td>2</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The child component's URL.</p>
<p>Must be non-empty and a well-formed URL.</p>

</td>
        </tr><tr id="ChildDecl.startup">
            <td>3</td>
            <td><code>startup</code></td>
            <td>
                <code><a class='link' href='#StartupMode'>StartupMode</a></code>
            </td>
            <td><p>The startup mode for the component instance.</p>

</td>
        </tr><tr id="ChildDecl.environment">
            <td>4</td>
            <td><code>environment</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The environment assigned to this child.</p>
<p>Must be non-empty, reference an environment defined in the containing
<code>ComponentDecl</code>, and contain only the following characters:
[a-z0-9-_.].</p>

</td>
        </tr><tr id="ChildDecl.on_terminate">
            <td>5</td>
            <td><code>on_terminate</code></td>
            <td>
                <code><a class='link' href='#OnTerminate'>OnTerminate</a></code>
            </td>
            <td><p>The action to take if this component instance terminates unexpectedly.</p>
<p>May be unset, in which case defaults to <code>NONE</code>.</p>

</td>
        </tr></table>

### CollectionDecl  {#CollectionDecl data-text="CollectionDecl"}


*Defined in [fuchsia.component/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/collection_decl.fidl;l=7)*

<p>Statically declares a component instance collection.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CollectionDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name of the collection. Instances created in the collection are
scoped to this name.</p>

</td>
        </tr><tr id="CollectionDecl.durability">
            <td>2</td>
            <td><code>durability</code></td>
            <td>
                <code><a class='link' href='#Durability'>Durability</a></code>
            </td>
            <td><p>The durability of instances in the collection.</p>

</td>
        </tr><tr id="CollectionDecl.allowed_offers">
            <td>4</td>
            <td><code>allowed_offers</code></td>
            <td>
                <code><a class='link' href='#AllowedOffers'>AllowedOffers</a></code>
            </td>
            <td><p>The kinds of offers that can target the child instances in this
collection. The default value is <code>STATIC_ONLY</code>.</p>
<p>Only components using the <code>dynamic_offers</code> restricted feature may set
this field.</p>

</td>
        </tr><tr id="CollectionDecl.environment">
            <td>3</td>
            <td><code>environment</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The environment assigned to child instances in this collection.</p>
<p>Must be non-empty, reference an environment defined in the containing
<code>ComponentDecl</code>, and contain only the following characters:
[a-z0-9-_.].</p>

</td>
        </tr></table>

### CreateChildArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CreateChildArgs data-text="CreateChildArgs"}


*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=108)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CreateChildArgs.numbered_handles">
            <td>1</td>
            <td><code>numbered_handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.process/'>fuchsia.process</a>/<a class='link' href='../fuchsia.process/#HandleInfo'>HandleInfo</a>&gt;[128]</code>
            </td>
            <td><p>The numbered handles to pass to the component instance.</p>
<p>Only PA_FD and PA_USER* handles are valid arguments, and inclusion of any other
handles will result in an error. This argument is only supported for components
in a collection with <code>SingleRun</code> durability.</p>
<p>If the runner for the component does not support the numbered handles it is
expected to close the handles.</p>

</td>
        </tr><tr id="CreateChildArgs.dynamic_offers">
            <td>2</td>
            <td><code>dynamic_offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OfferDecl'>OfferDecl</a>&gt;[128]</code>
            </td>
            <td><p>Dynamic offers that will target the component instance.</p>
<p>Including <code>OfferDecl</code>s in this vector will cause additional capabilities
to be offered to the newly created child, beyond the <code>OfferDecl</code>s in the
parent's <code>ComponentDecl</code> that target the collection.</p>
<p>Any kind of offer (e.g., protocol, directory) can be used as a dynamic
offer. Any source that would be valid for a static offer is also valid
for a dynamic offer. Additionally, unlike static offers, dynamic offers
can use a &quot;sibling&quot; dynamic child component as a source by setting the
source to a <code>ChildRef</code> that sets the <code>collection</code> field.</p>
<p>Dynamic offers always target the newly created child component. As a
result, <code>OfferDecl</code>s in <code>dynamic_offers</code> must not set the <code>target</code>
field, as its value is implied.</p>
<p>If either the source (that is, the component named in the <code>source</code> field
of the <code>OfferDecl</code>) or the target of a dynamic offer is destroyed, the
offer itself is destroyed simultaneously.</p>
<p>In order to set this field to a non-empty value, the collection in which
the child component is being created must specify
<code>ComponentDecl.allowed_offers = STATIC_AND_DYNAMIC</code>.</p>
<p>TODO(fxbug.dev/81109): Implementation is in progress.</p>

</td>
        </tr></table>

### OfferDirectoryDecl  {#OfferDirectoryDecl data-text="OfferDirectoryDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=85)*

<p>Declares a directory offered by a component to one of its children, which
may have been offered by the component's containing realm, the component
itself, or one of its other children.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferDirectoryDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name identifying the directory being offered.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target of the capability. Must be <code>child</code> or
<code>collection</code>.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being offered.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.rights">
            <td>5</td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td><p>The maximum rights that can be set by a component using this directory,
required iff <code>source == self</code>.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.subdir">
            <td>6</td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The subdirectory of this directory to offer instead of the root. Optional.</p>

</td>
        </tr><tr id="OfferDirectoryDecl.dependency_type">
            <td>7</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this offer represents. A component which recieves a
weak offer must support the offered capability being unavailable at any
point.</p>

</td>
        </tr></table>

### OfferEventDecl  {#OfferEventDecl data-text="OfferEventDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=170)*

<p>Declares an event offered by a component.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferEventDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the event. Must be <code>parent</code>.</p>

</td>
        </tr><tr id="OfferEventDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name of the event being offered.</p>

</td>
        </tr><tr id="OfferEventDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target of the event. Must be <code>child</code> or <code>collection</code>.</p>

</td>
        </tr><tr id="OfferEventDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name under which the event is being offered.</p>

</td>
        </tr><tr id="OfferEventDecl.mode">
            <td>5</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#EventMode'>EventMode</a></code>
            </td>
            <td><p>The mode offered for the event.</p>

</td>
        </tr><tr id="OfferEventDecl.filter">
            <td>6</td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>Filter for the event. The structure of the filter depends on the event type. May be absent
for some events.</p>

</td>
        </tr></table>

### OfferProtocolDecl  {#OfferProtocolDecl data-text="OfferProtocolDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=62)*

<p>Declares a protocol offered by a component to one of its children,
which may have been offered by the component's containing realm, the
component itself, or one of its other children.</p>
<p>To learn more about protocols, see:
https://fuchsia.dev/fuchsia-src/glossary#protocol</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferProtocolDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="OfferProtocolDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name identifying the protocol being offered.</p>

</td>
        </tr><tr id="OfferProtocolDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target. Must be <code>child</code> or <code>collection</code>.</p>

</td>
        </tr><tr id="OfferProtocolDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being offered.</p>

</td>
        </tr><tr id="OfferProtocolDecl.dependency_type">
            <td>5</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this offer represents. A component which recieves a
weak offer must support the offered capability being unavailable at any
point.</p>

</td>
        </tr></table>

### OfferResolverDecl  {#OfferResolverDecl data-text="OfferResolverDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=153)*

<p>Declares a resolver capability offered by a component to one of its children, which
may have been offered by the component's containing realm, the component itself,
or one of its other children.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferResolverDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="OfferResolverDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name of the resolver being offered.</p>

</td>
        </tr><tr id="OfferResolverDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target of the capability. Must be <code>child</code> or
<code>collection</code>.</p>

</td>
        </tr><tr id="OfferResolverDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferRunnerDecl  {#OfferRunnerDecl data-text="OfferRunnerDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=134)*

<p>Declares a runner offered by a component to one of its children, which may
have been offered by the component's containing realm, the component itself,
or one of its other children.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferRunnerDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="OfferRunnerDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name of the runner being offered.</p>

</td>
        </tr><tr id="OfferRunnerDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target of the capability. Must be <code>child</code> or
<code>collection</code>.</p>

</td>
        </tr><tr id="OfferRunnerDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferServiceDecl  {#OfferServiceDecl data-text="OfferServiceDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=41)*

<p>Declares a service offered by a component to one of its children, which may
have been offered by the component's containing realm, the component itself,
or one of its other children.</p>
<p>To learn more about services, see:
https://fuchsia.dev/fuchsia-src/glossary#service</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferServiceDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="OfferServiceDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>Name identifying the service being offered.</p>

</td>
        </tr><tr id="OfferServiceDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target. Must be <code>child</code> or <code>collection</code>.</p>

</td>
        </tr><tr id="OfferServiceDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferStorageDecl  {#OfferStorageDecl data-text="OfferStorageDecl"}


*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=116)*

<p>Declares a storage capability offered by a component to one of its children,
such as meta storage offered by the component's containing realm or cache
storage offered by the component itself.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferStorageDecl.source_name">
            <td>1</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name of the storage capability being offered</p>

</td>
        </tr><tr id="OfferStorageDecl.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The source of the storage capability. Must be <code>parent</code> or <code>storage</code>.</p>

</td>
        </tr><tr id="OfferStorageDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>Reference to the target of the capability. Must be <code>child</code> or
<code>collection</code>.</p>

</td>
        </tr><tr id="OfferStorageDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name the storage capability is being offered as</p>

</td>
        </tr></table>



## **UNIONS**

### OfferDecl [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OfferDecl data-text="OfferDecl"}
*Defined in [fuchsia.component/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/offer_decl.fidl;l=12)*

<p>Declares a capability offered by a component to one of its children, which
may have been offered by the component's containing realm, the component
itself, or one of its other children.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OfferDecl.service">
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#OfferServiceDecl'>OfferServiceDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#OfferProtocolDecl'>OfferProtocolDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.directory">
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#OfferDirectoryDecl'>OfferDirectoryDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.storage">
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#OfferStorageDecl'>OfferStorageDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.runner">
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='#OfferRunnerDecl'>OfferRunnerDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.resolver">
            <td><code>resolver</code></td>
            <td>
                <code><a class='link' href='#OfferResolverDecl'>OfferResolverDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OfferDecl.event">
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#OfferEventDecl'>OfferEventDecl</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_CreateChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_CreateChild_Result data-text="Realm_CreateChild_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=72)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Realm_CreateChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_CreateChild_Response'>Realm_CreateChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_CreateChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_DestroyChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_DestroyChild_Result data-text="Realm_DestroyChild_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Realm_DestroyChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_DestroyChild_Response'>Realm_DestroyChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_DestroyChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_ListChildren_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_ListChildren_Result data-text="Realm_ListChildren_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Realm_ListChildren_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_ListChildren_Response'>Realm_ListChildren_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_ListChildren_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_OpenExposedDir_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_OpenExposedDir_Result data-text="Realm_OpenExposedDir_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=51)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Realm_OpenExposedDir_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenExposedDir_Response'>Realm_OpenExposedDir_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_OpenExposedDir_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Ref [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Ref data-text="Ref"}
*Defined in [fuchsia.component/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/decls/relative_refs.fidl;l=8)*

<p>A reference to a capability source or destination relative to this
component.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Ref.parent">
            <td><code>parent</code></td>
            <td>
                <code><a class='link' href='#ParentRef'>ParentRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.self">
            <td><code>self</code></td>
            <td>
                <code><a class='link' href='#SelfRef'>SelfRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.child">
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='#ChildRef'>ChildRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.collection">
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#CollectionRef'>CollectionRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.framework">
            <td><code>framework</code></td>
            <td>
                <code><a class='link' href='#FrameworkRef'>FrameworkRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.capability">
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#CapabilityRef'>CapabilityRef</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Ref.debug">
            <td><code>debug</code></td>
            <td>
                <code><a class='link' href='#DebugRef'>DebugRef</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_CHILD_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=20">MAX_CHILD_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of children that the a call <code>ChildIterator.Next</code>
can return.
Note, this is not a limit on the number of children that can be added
to a component. This is merely a limit for a single invocation of the
<code>Next</code> method.</p>

</td>
        </tr>
    <tr id="MAX_DYNAMIC_OFFER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=13">MAX_DYNAMIC_OFFER_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of dynamic offers that can target a created component.</p>

</td>
        </tr>
    <tr id="MAX_HANDLE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=10">MAX_HANDLE_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of handles that can be passed to a created component.</p>

</td>
        </tr>
    <tr id="MAX_MONIKER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=8">MAX_MONIKER_LENGTH</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=6">MAX_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_EVENTS_RECEIVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=15">MAX_NUM_EVENTS_RECEIVED</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of events that a receiver can listen to.</p>

</td>
        </tr>
    <tr id="MAX_PATH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=7">MAX_PATH_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SUBSCRIPTION_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=12">MAX_SUBSCRIPTION_REQUESTS</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of requests per event subscription.</p>

</td>
        </tr>
    <tr id="MAX_URL_SCHEME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=9">MAX_URL_SCHEME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=6">name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td>
</td>
        </tr><tr id="url_scheme">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=7">url_scheme</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_URL_SCHEME_LENGTH'>MAX_URL_SCHEME_LENGTH</a></code>]</td>
            <td>
</td>
        </tr></table>

