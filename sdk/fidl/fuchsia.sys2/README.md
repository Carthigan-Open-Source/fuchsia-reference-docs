<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.sys2



## **PROTOCOLS**

## ChildIterator {#ChildIterator}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=142)*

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
                <code>vector&lt;<a class='link' href='#ChildRef'>ChildRef</a>&gt;</code>
            </td>
        </tr></table>

## ComponentResolver {#ComponentResolver}
*Defined in [fuchsia.sys2/component_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/component_resolver.fidl;l=19)*

<p>An interface for resolving a URL to a component.</p>
<p>This interface is implemented by components that provide support
for loading components with a particular URL scheme.   For example,
the Fuchsia package component resolver exposes a service with this
interface to resolve component URLs using the &quot;fuchsia-pkg://&quot; scheme.</p>
<p>To use a resolver to resolve URLs within your realm, register it
in your realm's manifest.  (TODO: explain in more detail)</p>
<p>Note: The component manager is the only intended direct client of this
interface.</p>


### Resolve {#ComponentResolver.Resolve}

<p>Resolves a component with the given URL.</p>
<p><code>component_url</code> is the unescaped URL of the component to resolve.</p>
<p>If successful, returns information about the component
that was resolved.</p>
<p>On failure, returns a <code>ResolverError</code> error.</p>


#### Request {#ComponentResolver.Resolve_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#ComponentResolver.Resolve_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ComponentResolver_Resolve_Result'>ComponentResolver_Resolve_Result</a></code>
            </td>
        </tr></table>

## CrashIntrospect {#CrashIntrospect}
*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=21)*

<p>When a thread from a component using the ELF runner crashes, the thread
koid along with other information is stored. This protocol can be used to
retrieve that stored information.</p>


### FindComponentByThreadKoid {#CrashIntrospect.FindComponentByThreadKoid}

<p>Given a thread koid, returns the information that was stored when the
ELF runner observed a crash from that thread.</p>
<p>The information for a crash is deleted when it is accessed or when 10
minutes have passed, whichever comes first.</p>
<p>If there is no information available on the given thread koid,
<code>zx::Status::NOT_FOUND</code> is returned.</p>


#### Request {#CrashIntrospect.FindComponentByThreadKoid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>


#### Response {#CrashIntrospect.FindComponentByThreadKoid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#CrashIntrospect_FindComponentByThreadKoid_Result'>CrashIntrospect_FindComponentByThreadKoid_Result</a></code>
            </td>
        </tr></table>

## EventSource {#EventSource}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=299)*

<p>Subscribe to events in component manager.</p>


### Subscribe {#EventSource.Subscribe}

<p>Subscribes to the events of the provided EventTypes.</p>
<p>Returns a EventStreamSync which can be used
to expect the registered types.</p>
<p>Errors:</p>
<ul>
<li><code>RESOURCE_UNAVAILABLE</code> when the component hasn't been granted the capability to subscribe
to some event in the requested <code>events</code>.</li>
</ul>


#### Request {#EventSource.Subscribe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventSubscription'>EventSubscription</a>&gt;[2]</code>
            </td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='#EventStream'>EventStream</a></code>
            </td>
        </tr></table>


#### Response {#EventSource.Subscribe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EventSource_Subscribe_Result'>EventSource_Subscribe_Result</a></code>
            </td>
        </tr></table>

### TakeStaticEventStream {#EventSource.TakeStaticEventStream}

<p>Returns the server end of a static EventStream of the provided path if it exists.
If this stream is discarded afterward then all <code>sync</code> events on the channel will be
immediately canceled.
Errors:</p>
<ul>
<li><code>RESOURCE_UNAVAILABLE</code> when an event stream at the requested path is unavailable
or has already been taken.</li>
</ul>


#### Request {#EventSource.TakeStaticEventStream_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#EventSource.TakeStaticEventStream_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EventSource_TakeStaticEventStream_Result'>EventSource_TakeStaticEventStream_Result</a></code>
            </td>
        </tr></table>

## EventStream {#EventStream}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=329)*

<p>Listener for events on the component hierarchy. The server won't wait for the client
to handle the request before sending more events.</p>


### OnEvent {#EventStream.OnEvent}



#### Request {#EventStream.OnEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#Event'>Event</a></code>
            </td>
        </tr></table>



## Handler {#Handler}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=336)*

<p>Every Event supports this basic handler to allow resumption.</p>


### Resume {#Handler.Resume}

<p>Resumes/unblocks from an event.</p>


#### Request {#Handler.Resume_Request}
&lt;EMPTY&gt;


#### Response {#Handler.Resume_Response}
&lt;EMPTY&gt;

## LifecycleController {#LifecycleController}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=11)*

<p>A protocol exposed in a component's hub to allow component tools
to resolve, bind, stop component manifests.</p>


### Bind {#LifecycleController.Bind}

<p>Binds to the component designated by the provided relative moniker
relative to the component to which the protocol is scoped.</p>
<p>The function returns once the component is successfully bound, or the
operation fails.</p>


#### Request {#LifecycleController.Bind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#LifecycleController.Bind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Bind_Result'>LifecycleController_Bind_Result</a></code>
            </td>
        </tr></table>

### CreateChild {#LifecycleController.CreateChild}

<p>Creates a child component instance dynamically. This method is equivalent to
fuchsia.sys2/Realm.CreateChild. See its documentation for more details.</p>
<p><code>parent_moniker</code> is the moniker of the component that owns the collection
in which the child will be created, relative to the component to which
the protocol is scoped.</p>


#### Request {#LifecycleController.CreateChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>parent_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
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


#### Response {#LifecycleController.CreateChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_CreateChild_Result'>LifecycleController_CreateChild_Result</a></code>
            </td>
        </tr></table>

### DestroyChild {#LifecycleController.DestroyChild}

<p>Destroys a dynamically-created component instance. This method is equivalent to
fuchsia.sys2/Realm.DestroyChild. See its documentation for more details.</p>
<p><code>parent_moniker</code> is the moniker of the component that owns the collection
in which the child will be destroyed, relative to the component to which
the protocol is scoped.</p>


#### Request {#LifecycleController.DestroyChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>parent_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='#ChildRef'>ChildRef</a></code>
            </td>
        </tr></table>


#### Response {#LifecycleController.DestroyChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_DestroyChild_Result'>LifecycleController_DestroyChild_Result</a></code>
            </td>
        </tr></table>

### Resolve {#LifecycleController.Resolve}

<p>Resolves the component designated by the provided relative moniker
relative to the component to which the protocol is scoped.</p>
<p>The function returns once the component successfully resolves, or the
operation fails.</p>


#### Request {#LifecycleController.Resolve_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#LifecycleController.Resolve_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Resolve_Result'>LifecycleController_Resolve_Result</a></code>
            </td>
        </tr></table>

### Stop {#LifecycleController.Stop}

<p>Stops the component designated by the provided relative moniker
relative to the component to which the protocol is scoped.</p>
<p>The function returns once the component successfully stops, or the
operation fails.</p>


#### Request {#LifecycleController.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>is_recursive</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#LifecycleController.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Stop_Result'>LifecycleController_Stop_Result</a></code>
            </td>
        </tr></table>

## Realm {#Realm}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=26)*

<p>A protocol used by a component instance to manage its own realm, such as for
binding to its children.</p>
<p>Requests to this protocol are processed in the order they are received.
Clients that wish to send requests in parallel should open multiple
connections.</p>
<p>The component framework provides this service to components that use
<code>fuchsia.sys2.Realm</code>.</p>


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

## StorageAdmin {#StorageAdmin}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=15)*



### DeleteComponentStorage {#StorageAdmin.DeleteComponentStorage}

<p>Deletes the contents of the storage for this component. Does not delete the component's
subdirectory itself from the backing directory.</p>


#### Request {#StorageAdmin.DeleteComponentStorage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#StorageAdmin.DeleteComponentStorage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteComponentStorage_Result'>StorageAdmin_DeleteComponentStorage_Result</a></code>
            </td>
        </tr></table>

### ListStorageInRealm {#StorageAdmin.ListStorageInRealm}

<p>Lists the descendant components under the specified realm that use the storage
capability.
Returns INSTANCE_NOT_FOUND if the realm does not exist, and INVALID_ARGS if
|relative_moniker| is malformed.</p>


#### Request {#StorageAdmin.ListStorageInRealm_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StorageIterator'>StorageIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#StorageAdmin.ListStorageInRealm_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_ListStorageInRealm_Result'>StorageAdmin_ListStorageInRealm_Result</a></code>
            </td>
        </tr></table>

### OpenComponentStorage {#StorageAdmin.OpenComponentStorage}

<p>Opens the isolated directory for the given component. The open request will provision
the storage if it hasn't been already.</p>


#### Request {#StorageAdmin.OpenComponentStorage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>



### OpenComponentStorageById {#StorageAdmin.OpenComponentStorageById}

<p>Opens the isolated directory for the given storage ID. The open request will provision
the storage if it hasn't been already.</p>


#### Request {#StorageAdmin.OpenComponentStorageById_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#StorageAdmin.OpenComponentStorageById_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenComponentStorageById_Result'>StorageAdmin_OpenComponentStorageById_Result</a></code>
            </td>
        </tr></table>

## StorageIterator {#StorageIterator}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=50)*

<p>An iterator protocol for returning a set of components using a storage capability. See
|StorageAdmin.ListStorageInRealm| for more information.</p>


### Next {#StorageIterator.Next}

<p>Retrieve the next set of components using the storage capability. The returned monikers
are relative to the component that declares the storage capability. Returns an empty
vector after all components have been returned.</p>


#### Request {#StorageIterator.Next_Request}
&lt;EMPTY&gt;


#### Response {#StorageIterator.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>relative_monikers</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

## SystemController {#SystemController}
*Defined in [fuchsia.sys2/system_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/system_controller.fidl;l=9)*

<p>An interface implemented by ComponentManager that requests the
ComponentManager stop all components and exit.</p>


### Shutdown {#SystemController.Shutdown}

<p>Stop all components, return an empty result, close this protocol's
channel, and exit ComponentManager. If this is the root ComponentManager
is exited we expect the system will reboot.</p>


#### Request {#SystemController.Shutdown_Request}
&lt;EMPTY&gt;


#### Response {#SystemController.Shutdown_Response}
&lt;EMPTY&gt;

## WorkScheduler {#WorkScheduler}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=40)*

<p>Framework service: API for scheduling and canceling work. Each component instance can access
work items that it has scheduled (but not others' scheduled work items). Work items are
scheduled <em>roughly</em> at the specified time and frequency; the service implementation may specify
its notion of <em>roughly</em>, and may provide a configuration API to tune this notion.</p>
<p>Each scheduled work item is identified by a client-provided <code>WorkId</code>. Each scheduled work item
has a <code>WorkId</code> that is unique with respect to scheduled work items belonging to the same
component instance.</p>


### CancelWork {#WorkScheduler.CancelWork}

<p>Cancel the scheduled work item specified by <code>work_id</code>.</p>


#### Request {#WorkScheduler.CancelWork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>work_id</code></td>
            <td>
                <code><a class='link' href='#WorkId'>WorkId</a></code>
            </td>
        </tr></table>


#### Response {#WorkScheduler.CancelWork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WorkScheduler_CancelWork_Result'>WorkScheduler_CancelWork_Result</a></code>
            </td>
        </tr></table>

### ScheduleWork {#WorkScheduler.ScheduleWork}

<p>Schedule a new work item identified by <code>work_id</code>. The work item is to be scheduled roughly
at the time corresponding to <code>work_request.start</code>. When <code>work_request.period</code> is specified,
reschedule work roughly every <code>work_request.period</code> until the the work item is canceled.</p>


#### Request {#WorkScheduler.ScheduleWork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>work_id</code></td>
            <td>
                <code><a class='link' href='#WorkId'>WorkId</a></code>
            </td>
        </tr><tr>
            <td><code>work_request</code></td>
            <td>
                <code><a class='link' href='#WorkRequest'>WorkRequest</a></code>
            </td>
        </tr></table>


#### Response {#WorkScheduler.ScheduleWork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WorkScheduler_ScheduleWork_Result'>WorkScheduler_ScheduleWork_Result</a></code>
            </td>
        </tr></table>

## WorkSchedulerControl {#WorkSchedulerControl}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=76)*

<p>Framework service: Administrative API for controlling parameters of the <code>WorkScheduler</code>
framework service. So long as there are work items with deadlines in the next <code>batch_period</code>,
the <code>WorkScheduler</code> will sleep for <code>batch_period</code>, then wake up and immediately dispatch a batch
of work items: all those with past deadlines. It will repeat this process until no work items
would be scheduled in the next <code>batch_period</code>, at which point it will go to sleep until the next
deadline. This strategy ensures that each work item is dispatched approximately within
<code>batch_period</code> of its deadline.</p>


### GetBatchPeriod {#WorkSchedulerControl.GetBatchPeriod}

<p>Get the current period between <code>WorkScheduler</code> attempts to dispatch a batch of work.
<code>batch_period</code> is a non-negative 64-bit integer in the range [0, 2^63-1], representing a
number of nanoseconds between dispatching batches of work.</p>


#### Request {#WorkSchedulerControl.GetBatchPeriod_Request}
&lt;EMPTY&gt;


#### Response {#WorkSchedulerControl.GetBatchPeriod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WorkSchedulerControl_GetBatchPeriod_Result'>WorkSchedulerControl_GetBatchPeriod_Result</a></code>
            </td>
        </tr></table>

### SetBatchPeriod {#WorkSchedulerControl.SetBatchPeriod}

<p>Set the current period between <code>WorkScheduler</code> attempts to batch and dispatch a batch of
work. <code>batch_period</code> is a non-negative 64-bit integer in the range [0, 2^63-1], representing
a number of nanoseconds between dispatching batches of work.</p>


#### Request {#WorkSchedulerControl.SetBatchPeriod_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>batch_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response {#WorkSchedulerControl.SetBatchPeriod_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#WorkSchedulerControl_SetBatchPeriod_Result'>WorkSchedulerControl_SetBatchPeriod_Result</a></code>
            </td>
        </tr></table>

## Worker {#Worker}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=62)*

<p>Component-exposed service: Work scheduler connects to this service to invoke scheduled work item
callbacks. The service implementation is responsible for invoking the code that corresponds to
the scheduled work item identified by <code>work_id</code>.</p>
<p>Note: The intent of exposing this service is to expose it to the <code>WorkScheduler</code> service
provider (i.e., the framework) and no one else.</p>


### DoWork {#Worker.DoWork}



#### Request {#Worker.DoWork_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>work_id</code></td>
            <td>
                <code><a class='link' href='#WorkId'>WorkId</a></code>
            </td>
        </tr></table>


#### Response {#Worker.DoWork_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Worker_DoWork_Result'>Worker_DoWork_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### CapabilityRef  {#CapabilityRef data-text="CapabilityRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=50)*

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
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=30)*

<p>A reference to one of the component's child instances.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChildRef.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name assigned to the child by its parent. If <code>collection</code> is set,
<code>name</code> is scoped to <code>collection</code> and the child is a dynamic instance.
Required.</p>

</td>
            <td>No default</td>
        </tr><tr id="ChildRef.collection">
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The collection <code>name</code> belongs to. If omitted, <code>name</code> references a static
instance. This field must be omitted if the <code>ChildRef</code> is being used in
a component declaration. Optional.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### CollectionRef  {#CollectionRef data-text="CollectionRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=42)*

<p>A reference to one of the component's collections.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CollectionRef.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ComponentResolver_Resolve_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentResolver_Resolve_Response data-text="ComponentResolver_Resolve_Response"}
*Defined in [fuchsia.sys2/component_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/component_resolver.fidl;l=30)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ComponentResolver_Resolve_Response.component">
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#Component'>Component</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CrashIntrospect_FindComponentByThreadKoid_Response  {#CrashIntrospect_FindComponentByThreadKoid_Response data-text="CrashIntrospect_FindComponentByThreadKoid_Response"}
*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ComponentCrashInfo'>ComponentCrashInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DebugRef  {#DebugRef data-text="DebugRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=27)*

<p>A reference to the environment's debug capabilities.</p>



&lt;EMPTY&gt;

### Entry  {#Entry data-text="Entry"}
*Defined in [fuchsia.sys2/object.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/object.fidl;l=29)*

<p>A key/value pair in an <code>Object</code>.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Entry.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Entry.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EventSource_Subscribe_Response  {#EventSource_Subscribe_Response data-text="EventSource_Subscribe_Response"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=311)*




&lt;EMPTY&gt;

### EventSource_TakeStaticEventStream_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventSource_TakeStaticEventStream_Response data-text="EventSource_TakeStaticEventStream_Response"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=321)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EventSource_TakeStaticEventStream_Response.server_end">
            <td><code>server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EventStream'>EventStream</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FrameworkRef  {#FrameworkRef data-text="FrameworkRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=47)*

<p>A reference to the component framework itself.</p>



&lt;EMPTY&gt;

### LifecycleController_Bind_Response  {#LifecycleController_Bind_Response data-text="LifecycleController_Bind_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=52)*




&lt;EMPTY&gt;

### LifecycleController_CreateChild_Response  {#LifecycleController_CreateChild_Response data-text="LifecycleController_CreateChild_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=32)*




&lt;EMPTY&gt;

### LifecycleController_DestroyChild_Response  {#LifecycleController_DestroyChild_Response data-text="LifecycleController_DestroyChild_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=43)*




&lt;EMPTY&gt;

### LifecycleController_Resolve_Response  {#LifecycleController_Resolve_Response data-text="LifecycleController_Resolve_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=19)*




&lt;EMPTY&gt;

### LifecycleController_Stop_Response  {#LifecycleController_Stop_Response data-text="LifecycleController_Stop_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=62)*




&lt;EMPTY&gt;

### Object  {#Object data-text="Object"}
*Defined in [fuchsia.sys2/object.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/object.fidl;l=24)*

<p>An object is a sequence of key/value pairs.
Keys must be unique and sorted in lexicographically increasing order.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Object.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Entry'>Entry</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ParentRef  {#ParentRef data-text="ParentRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=21)*

<p>A reference to a component's parent instance.</p>



&lt;EMPTY&gt;

### Realm_CreateChild_Response  {#Realm_CreateChild_Response data-text="Realm_CreateChild_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=66)*




&lt;EMPTY&gt;

### Realm_DestroyChild_Response  {#Realm_DestroyChild_Response data-text="Realm_DestroyChild_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=81)*




&lt;EMPTY&gt;

### Realm_ListChildren_Response  {#Realm_ListChildren_Response data-text="Realm_ListChildren_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=99)*




&lt;EMPTY&gt;

### Realm_OpenExposedDir_Response  {#Realm_OpenExposedDir_Response data-text="Realm_OpenExposedDir_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=45)*




&lt;EMPTY&gt;

### SelfRef  {#SelfRef data-text="SelfRef"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=24)*

<p>A reference to the component itself.</p>



&lt;EMPTY&gt;

### StorageAdmin_DeleteComponentStorage_Response  {#StorageAdmin_DeleteComponentStorage_Response data-text="StorageAdmin_DeleteComponentStorage_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=45)*




&lt;EMPTY&gt;

### StorageAdmin_ListStorageInRealm_Response  {#StorageAdmin_ListStorageInRealm_Response data-text="StorageAdmin_ListStorageInRealm_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=32)*




&lt;EMPTY&gt;

### StorageAdmin_OpenComponentStorageById_Response  {#StorageAdmin_OpenComponentStorageById_Response data-text="StorageAdmin_OpenComponentStorageById_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=39)*




&lt;EMPTY&gt;

### Vector  {#Vector data-text="Vector"}
*Defined in [fuchsia.sys2/object.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/object.fidl;l=18)*

<p>A vector is a sequence of values.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Vector.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Value'>Value</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WorkSchedulerControl_GetBatchPeriod_Response  {#WorkSchedulerControl_GetBatchPeriod_Response data-text="WorkSchedulerControl_GetBatchPeriod_Response"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=80)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WorkSchedulerControl_GetBatchPeriod_Response.batch_period">
            <td><code>batch_period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WorkSchedulerControl_SetBatchPeriod_Response  {#WorkSchedulerControl_SetBatchPeriod_Response data-text="WorkSchedulerControl_SetBatchPeriod_Response"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=88)*




&lt;EMPTY&gt;

### WorkScheduler_CancelWork_Response  {#WorkScheduler_CancelWork_Response data-text="WorkScheduler_CancelWork_Response"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=52)*




&lt;EMPTY&gt;

### WorkScheduler_ScheduleWork_Response  {#WorkScheduler_ScheduleWork_Response data-text="WorkScheduler_ScheduleWork_Response"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=47)*




&lt;EMPTY&gt;

### Worker_DoWork_Response  {#Worker_DoWork_Response data-text="Worker_DoWork_Response"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=65)*




&lt;EMPTY&gt;



## **ENUMS**

### AllowedOffers [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AllowedOffers}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/collection_decl.fidl;l=45)*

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

*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=24)*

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

*Defined in [fuchsia.sys2/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/collection_decl.fidl;l=33)*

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

### EnvironmentExtends [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EnvironmentExtends}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=42)*

<p>Specifies how a declared environment's initial set of properties are assigned.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EnvironmentExtends.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td><p>The environment has no initial set of properties.</p>

</td>
        </tr><tr id="EnvironmentExtends.REALM">
            <td><code>REALM</code></td>
            <td><code>1</code></td>
            <td><p>The environment's initial set of properties are inherited from its realm.
Inherited properties include any fields defined in <code>EnvironmentDecl</code>.</p>

</td>
        </tr></table>

### EventMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EventMode}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=19)*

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

### EventType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EventType}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=31)*

<p>These EventTypes are used for the EventStream protocol.
They are FIDL versions of the EventType enum in hooks.rs and have
the same meaning.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EventType.CAPABILITY_REQUESTED">
            <td><code>CAPABILITY_REQUESTED</code></td>
            <td><code>1</code></td>
            <td><p>A capability provided by this component has been requested. The event
payload carries the request channel.</p>

</td>
        </tr><tr id="EventType.CAPABILITY_ROUTED">
            <td><code>CAPABILITY_ROUTED</code></td>
            <td><code>2</code></td>
            <td><p>A capability is being requested by a component and its routing
has also been determined.
The event propagation system is used to supply the capability being requested.</p>

</td>
        </tr><tr id="EventType.PURGED">
            <td><code>PURGED</code></td>
            <td><code>3</code></td>
            <td><p>An instance was purged successfully. The instance is stopped and no longer
exists in the parent's realm.</p>

</td>
        </tr><tr id="EventType.DIRECTORY_READY">
            <td><code>DIRECTORY_READY</code></td>
            <td><code>4</code></td>
            <td><p>A directory exposed to the framework by a component is available.</p>

</td>
        </tr><tr id="EventType.DISCOVERED">
            <td><code>DISCOVERED</code></td>
            <td><code>5</code></td>
            <td><p>A component instance was discovered. This is the first stage in the lifecycle
of components. Dispatched for dynamic children when they're created, for static
children when their parent is resolved, and for the root when the component manager
starts.</p>

</td>
        </tr><tr id="EventType.DESTROYED">
            <td><code>DESTROYED</code></td>
            <td><code>6</code></td>
            <td><p>Destruction of an instance has begun. The instance is guranteed to be shut down at
this point. The instance still exists in the parent's realm but will soon be removed.
The instance is considered destroyed when this event is received.
TODO(fxbug.dev/39417): Ensure the instance is stopped before this event.</p>

</td>
        </tr><tr id="EventType.RESOLVED">
            <td><code>RESOLVED</code></td>
            <td><code>7</code></td>
            <td><p>An instance's declaration was resolved successfully for the first time.</p>

</td>
        </tr><tr id="EventType.STARTED">
            <td><code>STARTED</code></td>
            <td><code>8</code></td>
            <td><p>This instance has started, according to component manager. However, if this is an
executable component, the runner has further work to do to launch the component.</p>

</td>
        </tr><tr id="EventType.STOPPED">
            <td><code>STOPPED</code></td>
            <td><code>9</code></td>
            <td><p>An instance was stopped successfully.
This event must occur before Purged.</p>

</td>
        </tr><tr id="EventType.RUNNING">
            <td><code>RUNNING</code></td>
            <td><code>10</code></td>
            <td><p>If requested, this event is dispatched on subscription and indicates
that the instance has already started and is still running.</p>

</td>
        </tr></table>

### OnTerminate [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OnTerminate}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/child_decl.fidl;l=55)*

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

### ResolverError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ResolverError}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/component_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/component_resolver.fidl;l=37)*

<p>The possible error conditions returned by ComponentResolver.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ResolverError.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>An unexpected error occurred.</p>

</td>
        </tr><tr id="ResolverError.IO">
            <td><code>IO</code></td>
            <td><code>2</code></td>
            <td><p>A general IO error occurred.</p>

</td>
        </tr><tr id="ResolverError.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>3</code></td>
            <td><p>The component URL was malformed.</p>

</td>
        </tr><tr id="ResolverError.NOT_SUPPORTED">
            <td><code>NOT_SUPPORTED</code></td>
            <td><code>4</code></td>
            <td><p>The repository specified in the URL is unsupported.</p>

</td>
        </tr><tr id="ResolverError.MANIFEST_NOT_FOUND">
            <td><code>MANIFEST_NOT_FOUND</code></td>
            <td><code>5</code></td>
            <td><p>The component manifest was not found.</p>

</td>
        </tr><tr id="ResolverError.PACKAGE_NOT_FOUND">
            <td><code>PACKAGE_NOT_FOUND</code></td>
            <td><code>6</code></td>
            <td><p>The component's package was not found.</p>

</td>
        </tr><tr id="ResolverError.NO_SPACE">
            <td><code>NO_SPACE</code></td>
            <td><code>7</code></td>
            <td><p>Insufficient space on device to store component's package.</p>

</td>
        </tr><tr id="ResolverError.RESOURCE_UNAVAILABLE">
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>8</code></td>
            <td><p>The component is temporarily unavailable.</p>

</td>
        </tr></table>

### StartupMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StartupMode}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/child_decl.fidl;l=44)*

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

### StorageId [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StorageId}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=83)*

<p>Declares which identifier to use to key a component's isolated storage directory.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StorageId.STATIC_INSTANCE_ID">
            <td><code>STATIC_INSTANCE_ID</code></td>
            <td><code>1</code></td>
            <td><p>Isolated storage directories are keyed using a component's instance ID specified in the
component ID index. Components which are not listed in the index cannot use or open this
storage capability.</p>

</td>
        </tr><tr id="StorageId.STATIC_INSTANCE_ID_OR_MONIKER">
            <td><code>STATIC_INSTANCE_ID_OR_MONIKER</code></td>
            <td><code>2</code></td>
            <td><p>Isolated storage directories are keyed using a component's instance ID if one is specified
in the component ID index. Otherwise, a component's relative moniker from the storage
capability is used to key its isolated storage directory.</p>

</td>
        </tr></table>



## **TABLES**

### CapabilityRequestedError  {#CapabilityRequestedError data-text="CapabilityRequestedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=138)*

<p>Error payload for CapabilityRequested events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRequestedError.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the capability being requested.</p>

</td>
        </tr></table>

### CapabilityRequestedPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityRequestedPayload data-text="CapabilityRequestedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=216)*

<p>Payload for CapabilityRequested events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRequestedPayload.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the capability.</p>

</td>
        </tr><tr id="CapabilityRequestedPayload.capability">
            <td>2</td>
            <td><code>capability</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>A handle to the server end of the channel to host
capability.</p>

</td>
        </tr></table>

### CapabilityRoutedError  {#CapabilityRoutedError data-text="CapabilityRoutedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=144)*

<p>Error payload for CapabilityRouted events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRoutedError.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name of the capability being requested.</p>

</td>
        </tr></table>

### CapabilityRoutedPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityRoutedPayload data-text="CapabilityRoutedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=226)*

<p>Payload for CapabilityRouted events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRoutedPayload.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name of capability being requested.</p>

</td>
        </tr></table>

### ChildDecl  {#ChildDecl data-text="ChildDecl"}


*Defined in [fuchsia.sys2/child_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/child_decl.fidl;l=10)*

<p>Statically declares a child component instance.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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


*Defined in [fuchsia.sys2/collection_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/collection_decl.fidl;l=9)*

<p>Statically declares a component instance collection.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CollectionDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The environment assigned to child instances in this collection.</p>
<p>Must be non-empty, reference an environment defined in the containing
<code>ComponentDecl</code>, and contain only the following characters:
[a-z0-9-_.].</p>

</td>
        </tr></table>

### Component [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Component data-text="Component"}


*Defined in [fuchsia.sys2/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/component.fidl;l=12)*

<p>A component is a unit of executable software.</p>
<p>This object provides the component's declaration, access to its package's
content, and relevant metadata.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Component.resolved_url">
            <td>1</td>
            <td><code>resolved_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The resolved URL of the component.
This is the canonical URL obtained by the component resolver after
following redirects and resolving relative paths.</p>

</td>
        </tr><tr id="Component.decl">
            <td>2</td>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Data'>Data</a></code>
            </td>
            <td><p>Binary representation of the component's declaration (<code>fuchsia.sys2.ComponentDecl</code>).
This information is typically obtained from the component's manifest
or generated by the component resolver.</p>

</td>
        </tr><tr id="Component.package">
            <td>3</td>
            <td><code>package</code></td>
            <td>
                <code><a class='link' href='#Package'>Package</a></code>
            </td>
            <td><p>The package that contains the component.
By convention, the component's package is mapped to &quot;/pkg&quot; in its
namespace at runtime.</p>
<p>This is null if the component is not represented as a package.
In that case, it is the runner's responsibility to load the component's
resource from the <code>resolved_url</code>.  This mechanism is used for web
applications.</p>
<p>Most runners, including but not limited to the builtin ELF runner,
require the package's directory connection to have OPEN_RIGHT_EXECUTABLE
rights in order to run the resolved component.</p>

</td>
        </tr></table>

### ComponentCrashInfo  {#ComponentCrashInfo data-text="ComponentCrashInfo"}


*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=12)*

<p>Information stored when a thread crashes.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentCrashInfo.url">
            <td>1</td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr><tr id="ComponentCrashInfo.moniker">
            <td>2</td>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr></table>

### ComponentDecl  {#ComponentDecl data-text="ComponentDecl"}


*Defined in [fuchsia.sys2/component_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/component_decl.fidl;l=11)*

<p>A component declaration.</p>
<p>This information is typically encoded in the component manifest (.cm file)
if it has one or may be generated at runtime by a component resolver for
those that don't.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentDecl.program">
            <td>1</td>
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='#ProgramDecl'>ProgramDecl</a></code>
            </td>
            <td><p>Information about the program to run when the component is executed.
Omitted for non-executable components.</p>

</td>
        </tr><tr id="ComponentDecl.uses">
            <td>2</td>
            <td><code>uses</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UseDecl'>UseDecl</a>&gt;</code>
            </td>
            <td><p>List of capabilities used by the component. These consist of
capabilities offered to the component that are installed in its incoming
namespace.</p>
<p>The used capabilities must be unique and non-overlapping.</p>

</td>
        </tr><tr id="ComponentDecl.exposes">
            <td>3</td>
            <td><code>exposes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ExposeDecl'>ExposeDecl</a>&gt;</code>
            </td>
            <td><p>List of capabilities exposed by the component. These consist of
capabilities that are made visible to the parent. The parent
may <code>offer</code> these capabilities to its children, but not <code>use</code> them.</p>
<p>The exposed capabilities must be unique and non-overlapping.</p>

</td>
        </tr><tr id="ComponentDecl.offers">
            <td>4</td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OfferDecl'>OfferDecl</a>&gt;</code>
            </td>
            <td><p>List of capabilities offered to the component's children. These consist
of capabilities that the given children may <code>use</code>, which may come from a
child, the parent, or the component's own outgoing namespace.</p>
<p>The offered capabilities must be unique and non-overlapping.</p>

</td>
        </tr><tr id="ComponentDecl.capabilities">
            <td>5</td>
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CapabilityDecl'>CapabilityDecl</a>&gt;</code>
            </td>
            <td><p>List of capabilities defined by the component.</p>

</td>
        </tr><tr id="ComponentDecl.children">
            <td>6</td>
            <td><code>children</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChildDecl'>ChildDecl</a>&gt;</code>
            </td>
            <td><p>The component's statically instantiated children. The children must have
unique names.</p>

</td>
        </tr><tr id="ComponentDecl.collections">
            <td>7</td>
            <td><code>collections</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CollectionDecl'>CollectionDecl</a>&gt;</code>
            </td>
            <td><p>The component's collections. The collections must have unique names.</p>

</td>
        </tr><tr id="ComponentDecl.environments">
            <td>8</td>
            <td><code>environments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EnvironmentDecl'>EnvironmentDecl</a>&gt;</code>
            </td>
            <td><p>List of environments created by this component.
Environments are assigned to children and control aspects of a child component's
runtime.</p>

</td>
        </tr><tr id="ComponentDecl.facets">
            <td>9</td>
            <td><code>facets</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
            <td><p>Additional metadata about the component.</p>

</td>
        </tr></table>

### CreateChildArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CreateChildArgs data-text="CreateChildArgs"}


*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=102)*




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

### DebugProtocolRegistration  {#DebugProtocolRegistration data-text="DebugProtocolRegistration"}


*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=91)*

<p>Registers a protocol in the environment as a debug capability. This makes
it available to any component in the environment that uses it with
<code>source == debug</code>.</p>
<p>To learn more about protocols, see:
https://fuchsia.dev/fuchsia-src/glossary#protocol</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DebugProtocolRegistration.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="DebugProtocolRegistration.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the protocol being offered.</p>

</td>
        </tr><tr id="DebugProtocolRegistration.target_name">
            <td>3</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being offered.</p>

</td>
        </tr></table>

### DestroyedError  {#DestroyedError data-text="DestroyedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=165)*

<p>Error payload for Destroyed events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### DestroyedPayload  {#DestroyedPayload data-text="DestroyedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=238)*

<p>Payload for Destroyed events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### DirectoryDecl  {#DirectoryDecl data-text="DirectoryDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=48)*

<p>Declares a directory capability backed by this component.</p>
<p>To learn more about directories, see:
https://fuchsia.dev/fuchsia-src/glossary#directory</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this directory.</p>

</td>
        </tr><tr id="DirectoryDecl.source_path">
            <td>2</td>
            <td><code>source_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path to the directory in the component's outgoing directory.</p>

</td>
        </tr><tr id="DirectoryDecl.rights">
            <td>3</td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td><p>The maximum rights that can be set by a component using this directory.</p>

</td>
        </tr></table>

### DirectoryReadyError  {#DirectoryReadyError data-text="DirectoryReadyError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=132)*

<p>Error payload for DirectoryReady events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryReadyError.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the capability.</p>

</td>
        </tr></table>

### DirectoryReadyPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryReadyPayload data-text="DirectoryReadyPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=207)*

<p>Payload for DirectoryReady events</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryReadyPayload.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the capability.</p>

</td>
        </tr><tr id="DirectoryReadyPayload.node">
            <td>2</td>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
            <td><p>Channel to the directory capability.</p>

</td>
        </tr></table>

### DiscoveredError  {#DiscoveredError data-text="DiscoveredError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=150)*

<p>Error payload for Discovered events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### DiscoveredPayload  {#DiscoveredPayload data-text="DiscoveredPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=235)*

<p>Payload for Discovered events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### EnvironmentDecl  {#EnvironmentDecl data-text="EnvironmentDecl"}


*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=9)*

<p>Declares an environment which configures a realm.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="EnvironmentDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this environment.</p>

</td>
        </tr><tr id="EnvironmentDecl.extends">
            <td>2</td>
            <td><code>extends</code></td>
            <td>
                <code><a class='link' href='#EnvironmentExtends'>EnvironmentExtends</a></code>
            </td>
            <td><p>Specifies how the initial state of this environment is constructed.</p>

</td>
        </tr><tr id="EnvironmentDecl.runners">
            <td>3</td>
            <td><code>runners</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RunnerRegistration'>RunnerRegistration</a>&gt;</code>
            </td>
            <td><p>List of runners available in this environment.</p>
<p>This list determines the total set of runners that are available for any
component in the environment to use.</p>

</td>
        </tr><tr id="EnvironmentDecl.resolvers">
            <td>4</td>
            <td><code>resolvers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResolverRegistration'>ResolverRegistration</a>&gt;</code>
            </td>
            <td><p>List of component resolvers and the URL schemes they are registered to resolve.
These registrations determine how components are resolved in the realm.
If the component URL scheme does not match any of these resolvers, URL resolution
is delegated to the parent environment, if this environment <code>extends</code> from <code>REALM</code>.</p>

</td>
        </tr><tr id="EnvironmentDecl.debug_capabilities">
            <td>5</td>
            <td><code>debug_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DebugRegistration'>DebugRegistration</a>&gt;</code>
            </td>
            <td><p>Expose capabilties to debug section when component manager allows it.</p>
<p>These capabilities are accessible to any component in the environment
with a <code>use</code> declaration with <code>source == debug</code>.  Only capabilities
intended to support development should be declared here, and they are
only allowed if explicitly included in the component manager allowlist.</p>

</td>
        </tr><tr id="EnvironmentDecl.stop_timeout_ms">
            <td>6</td>
            <td><code>stop_timeout_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The duration in milliseconds that the component will have to stop before
it is killed.</p>

</td>
        </tr></table>

### Event [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Event data-text="Event"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=277)*

<p>Contains all information about a single event</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Event.header">
            <td>1</td>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#EventHeader'>EventHeader</a></code>
            </td>
            <td><p>Information about the component for which this event was generated.</p>

</td>
        </tr><tr id="Event.event_result">
            <td>2</td>
            <td><code>event_result</code></td>
            <td>
                <code><a class='link' href='#EventResult'>EventResult</a></code>
            </td>
            <td><p>Optional payload for some event types</p>

</td>
        </tr><tr id="Event.handler">
            <td>3</td>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#Handler'>Handler</a></code>
            </td>
            <td><p>Handler for resuming from event
This will be absent if this is an async event.</p>

</td>
        </tr></table>

### EventDecl  {#EventDecl data-text="EventDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=118)*

<p>Declares an event capability which component instances may subscribe to.
This type cannot be used in <code>fuchsia.sys2.ComponentDecl</code>. It is only used for
the framework's built-in capabilities declared in <code>fuchsia.component.internal.Config</code>.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="EventDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this event.
Must be non-empty, unique among built-in capabilities.</p>

</td>
        </tr></table>

### EventError  {#EventError data-text="EventError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=88)*

<p>Corresponds to an error that occurred during a state transition.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="EventError.description">
            <td>1</td>
            <td><code>description</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>A string describing the error that occurred.
TODO(fxbug.dev/49792): We should be sending structured errors, and not simply strings.
This is a placeholder pending further internal component manager refactors.</p>

</td>
        </tr><tr id="EventError.error_payload">
            <td>2</td>
            <td><code>error_payload</code></td>
            <td>
                <code><a class='link' href='#EventErrorPayload'>EventErrorPayload</a></code>
            </td>
            <td><p>The error payload of the event if any.</p>

</td>
        </tr></table>

### EventHeader  {#EventHeader data-text="EventHeader"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=262)*

<p>A head providing metadata about a target component instance.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="EventHeader.event_type">
            <td>1</td>
            <td><code>event_type</code></td>
            <td>
                <code><a class='link' href='#EventType'>EventType</a></code>
            </td>
            <td><p>Event type corresponding to the event</p>

</td>
        </tr><tr id="EventHeader.moniker">
            <td>2</td>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>Relative moniker identifying the component instance. Relative to the scope of the event.</p>

</td>
        </tr><tr id="EventHeader.component_url">
            <td>3</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL used to resolve the component.</p>

</td>
        </tr><tr id="EventHeader.timestamp">
            <td>4</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Time when the event occurred.</p>

</td>
        </tr></table>

### EventSubscription  {#EventSubscription data-text="EventSubscription"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=290)*

<p>Indicates the event name to subscribe to with a given event mode.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="EventSubscription.event_name">
            <td>1</td>
            <td><code>event_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EventSubscription.mode">
            <td>2</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#EventMode'>EventMode</a></code>
            </td>
            <td><p>The event mode with which to subscribe to the event names above.</p>

</td>
        </tr></table>

### ExposeDirectoryDecl  {#ExposeDirectoryDecl data-text="ExposeDirectoryDecl"}


*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=65)*

<p>Declares a directory exposed to a component's containing realm, such as a
directory exposed by the component or one of its children at runtime.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExposeDirectoryDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must
be <code>self</code> or <code>child</code>.</p>

</td>
        </tr><tr id="ExposeDirectoryDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the directory, by which it was presented to this
component.</p>

</td>
        </tr><tr id="ExposeDirectoryDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The destination to which the directory is exposed: either the component's realm or the
framework.</p>

</td>
        </tr><tr id="ExposeDirectoryDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being exposed.</p>

</td>
        </tr><tr id="ExposeDirectoryDecl.rights">
            <td>5</td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td><p>The maximum rights that can be set by a component using this directory,
required iff <code>source == self</code>.</p>

</td>
        </tr><tr id="ExposeDirectoryDecl.subdir">
            <td>6</td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The subdirectory of this directory to expose instead of the root. Optional.</p>

</td>
        </tr></table>

### ExposeProtocolDecl  {#ExposeProtocolDecl data-text="ExposeProtocolDecl"}


*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=46)*

<p>Declares a protocol exposed to a component's containing realm, such as
a protocol exposed by the component or one of its children at runtime.</p>
<p>To learn more about protocols, see:
https://fuchsia.dev/fuchsia-src/glossary#protocol</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExposeProtocolDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must
be <code>self</code> or <code>child</code>.</p>

</td>
        </tr><tr id="ExposeProtocolDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the protocol, by which it was presented to this
component.</p>

</td>
        </tr><tr id="ExposeProtocolDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The destination to which the protocol is exposed: either the component's
realm or the framework.</p>

</td>
        </tr><tr id="ExposeProtocolDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being exposed.</p>

</td>
        </tr></table>

### ExposeResolverDecl  {#ExposeResolverDecl data-text="ExposeResolverDecl"}


*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=109)*

<p>Declares a resolver exposed to a component's containing realm, such as a
resolver exposed by the component or one of its children at runtime.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExposeResolverDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must
be <code>self</code> or <code>child</code>.</p>

</td>
        </tr><tr id="ExposeResolverDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the resolver, by which it was presented to this component.</p>

</td>
        </tr><tr id="ExposeResolverDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The destination to which the resolver is exposed: either the component's realm or the
framework.</p>

</td>
        </tr><tr id="ExposeResolverDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being exposed.</p>

</td>
        </tr></table>

### ExposeRunnerDecl  {#ExposeRunnerDecl data-text="ExposeRunnerDecl"}


*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=91)*

<p>Declares a runner exposed to a component's containing realm, such as a
runner exposed by the component or one of its children at runtime.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExposeRunnerDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must
be <code>self</code> or <code>child</code>.</p>

</td>
        </tr><tr id="ExposeRunnerDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the runner, by which it was presented to this component.</p>

</td>
        </tr><tr id="ExposeRunnerDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The destination to which the runner is exposed: either the component's realm or the
framework.</p>

</td>
        </tr><tr id="ExposeRunnerDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being exposed.</p>

</td>
        </tr></table>

### ExposeServiceDecl  {#ExposeServiceDecl data-text="ExposeServiceDecl"}


*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=24)*

<p>Declares a service exposed to a component's containing realm, such as a
service exposed by the component or one of its children at runtime.</p>
<p>To learn more about services, see:
https://fuchsia.dev/fuchsia-src/glossary#service</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExposeServiceDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must
be <code>self</code> or <code>child</code>.</p>

</td>
        </tr><tr id="ExposeServiceDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the service, by which it was presented to this
component.</p>

</td>
        </tr><tr id="ExposeServiceDecl.target">
            <td>3</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The destination to which the service is exposed: either the component's realm or the
framework.</p>

</td>
        </tr><tr id="ExposeServiceDecl.target_name">
            <td>4</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the capability is being exposed.</p>

</td>
        </tr></table>

### OfferDirectoryDecl  {#OfferDirectoryDecl data-text="OfferDirectoryDecl"}


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=86)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=171)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=63)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=154)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferRunnerDecl  {#OfferRunnerDecl data-text="OfferRunnerDecl"}


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=135)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferServiceDecl  {#OfferServiceDecl data-text="OfferServiceDecl"}


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=42)*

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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name under which the capability is being offered.</p>

</td>
        </tr></table>

### OfferStorageDecl  {#OfferStorageDecl data-text="OfferStorageDecl"}


*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=117)*

<p>Declares a storage capability offered by a component to one of its children,
such as meta storage offered by the component's containing realm or cache
storage offered by the component itself.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="OfferStorageDecl.source_name">
            <td>1</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name the storage capability is being offered as</p>

</td>
        </tr></table>

### Package [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Package data-text="Package"}


*Defined in [fuchsia.sys2/package.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/package.fidl;l=11)*

<p>A package is a signed collection of immutable files.</p>
<p>This object provides access to a package's content and relevant metadata.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Package.package_url">
            <td>1</td>
            <td><code>package_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The URL of the package itself.</p>

</td>
        </tr><tr id="Package.package_dir">
            <td>2</td>
            <td><code>package_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The package's content directory.</p>

</td>
        </tr></table>

### ProgramDecl  {#ProgramDecl data-text="ProgramDecl"}


*Defined in [fuchsia.sys2/program_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/program_decl.fidl;l=16)*

<p>A program declaration.</p>
<p>This declaration is set by executable components to designate the runner to
use and pass runner-specific program information to it.</p>
<p>To learn more about runners, see:
https://fuchsia.dev/fuchsia-src/glossary#runner</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProgramDecl.runner">
            <td>1</td>
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the runner to use to run the component. Must match a
<code>RunnerRegistration</code> in the component's environment.</p>
<p>This may be absent if a <code>UseRunnerDecl</code> is set instead.</p>

</td>
        </tr><tr id="ProgramDecl.info">
            <td>2</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>Information about the program to run when the component is executed. The
component manager provides the contents of this dictionary to the runner
when executing this program.</p>
<p>For instance, this might contain a path to the program's executable
image, or program arguments.</p>

</td>
        </tr></table>

### ProtocolDecl  {#ProtocolDecl data-text="ProtocolDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=36)*

<p>Declares a protocol capability backed by this component.</p>
<p>To learn more about protocols, see:
https://fuchsia.dev/fuchsia-src/glossary#protocol</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProtocolDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this protocol.</p>

</td>
        </tr><tr id="ProtocolDecl.source_path">
            <td>2</td>
            <td><code>source_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path to the protocol in the component's outgoing directory.</p>

</td>
        </tr></table>

### PurgedError  {#PurgedError data-text="PurgedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=153)*

<p>Error payload for Purged events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### PurgedPayload  {#PurgedPayload data-text="PurgedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=232)*

<p>Payload for Purged events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ResolvedError  {#ResolvedError data-text="ResolvedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=156)*

<p>Error payload for Resolved events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ResolvedPayload  {#ResolvedPayload data-text="ResolvedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=241)*

<p>Payload for Resolved events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ResolverDecl  {#ResolverDecl data-text="ResolverDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=106)*

<p>Declares a resolver which is responsible for resolving component URLs to actual components.
See <code>fuchsia.sys2.ComponentResolver</code> for the protocol resolvers are expected to implement.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ResolverDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this resolver.
Must be non-empty, unique among resolvers declared in the same <code>ComponentDecl</code>.</p>

</td>
        </tr><tr id="ResolverDecl.source_path">
            <td>2</td>
            <td><code>source_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path to the resolver protocol in the component's outgoing directory</p>

</td>
        </tr></table>

### ResolverRegistration  {#ResolverRegistration data-text="ResolverRegistration"}


*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=65)*

<p>A mapping of URL scheme to resolver name.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ResolverRegistration.resolver">
            <td>1</td>
            <td><code>resolver</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the resolver.</p>

</td>
        </tr><tr id="ResolverRegistration.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="ResolverRegistration.scheme">
            <td>3</td>
            <td><code>scheme</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#url_scheme'>url_scheme</a></code>
            </td>
            <td><p>The URL scheme the resolver is registered to handle.
Only one resolver may be registered to a particular URL scheme.
The URL scheme must start with a lowercase ASCII letter (a-z), and may contain
lowercase ASCII letters, digits, <code>+</code>, <code>-</code>, and <code>.</code>.</p>

</td>
        </tr></table>

### RunnerDecl  {#RunnerDecl data-text="RunnerDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=95)*

<p>Declares a runner capability backed by a service.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunnerDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this runner.
Must be non-empty, unique among runners declared in the same <code>ComponentDecl</code>.</p>

</td>
        </tr><tr id="RunnerDecl.source_path">
            <td>2</td>
            <td><code>source_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path to the runner protocol in the component's outgoing directory.</p>

</td>
        </tr></table>

### RunnerRegistration  {#RunnerRegistration data-text="RunnerRegistration"}


*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=51)*

<p>A repository of the runners available in an environment.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunnerRegistration.source_name">
            <td>1</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the runner capability as it's exposed to, offered, or
defined by this component.</p>

</td>
        </tr><tr id="RunnerRegistration.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the capability relative to the component itself. Must be
<code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="RunnerRegistration.target_name">
            <td>3</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name by which the runner is made available in this environment.</p>

</td>
        </tr></table>

### RunningError  {#RunningError data-text="RunningError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=159)*

<p>Error payload for Running events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunningError.started_timestamp">
            <td>1</td>
            <td><code>started_timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Time when the component started.</p>

</td>
        </tr></table>

### RunningPayload  {#RunningPayload data-text="RunningPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=244)*

<p>Payload for Running events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RunningPayload.started_timestamp">
            <td>1</td>
            <td><code>started_timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Time when the component started.</p>

</td>
        </tr></table>

### ServiceDecl  {#ServiceDecl data-text="ServiceDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=24)*

<p>Declares a service capability backed by this component.</p>
<p>To learn more about services, see:
https://fuchsia.dev/fuchsia-src/glossary#service</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ServiceDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this service.</p>

</td>
        </tr><tr id="ServiceDecl.source_path">
            <td>2</td>
            <td><code>source_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path to the service in the component's outgoing directory.</p>

</td>
        </tr></table>

### StartedError  {#StartedError data-text="StartedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=168)*

<p>Error payload for Started events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### StartedPayload  {#StartedPayload data-text="StartedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=250)*

<p>Payload for Started events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### StoppedError  {#StoppedError data-text="StoppedError"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=171)*

<p>Error payload for Stopped events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### StoppedPayload  {#StoppedPayload data-text="StoppedPayload"}


*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=253)*

<p>Payload for Stopped events.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="StoppedPayload.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>The epitaph set on the fuchsia.component.runner/ComponentController
protocol channel. This is the exit status of the component. The
possible status values and their meaning are described in the definition
of the ComponentController protocol.</p>

</td>
        </tr></table>

### StorageDecl  {#StorageDecl data-text="StorageDecl"}


*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=61)*

<p>Declares a storage capability backed by a directory from which data, cache,
or meta storage can be offered.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="StorageDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this storage</p>

</td>
        </tr><tr id="StorageDecl.source">
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the backing directory capability relative to the
component itself. Must be <code>parent</code>, <code>self</code>, or <code>child</code>.</p>

</td>
        </tr><tr id="StorageDecl.backing_dir">
            <td>3</td>
            <td><code>backing_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the directory capability from <code>source</code> that backs the
storage.</p>

</td>
        </tr><tr id="StorageDecl.subdir">
            <td>4</td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The subdirectory of the source directory that will back the storage</p>

</td>
        </tr><tr id="StorageDecl.storage_id">
            <td>5</td>
            <td><code>storage_id</code></td>
            <td>
                <code><a class='link' href='#StorageId'>StorageId</a></code>
            </td>
            <td><p>This enum determines how to key a component's isolated storage directory.
Each option corresponds to a different key'ing strategy.
This field is required.</p>

</td>
        </tr></table>

### UseDirectoryDecl  {#UseDirectoryDecl data-text="UseDirectoryDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=81)*

<p>Declares a directory used by a component, which was offered to it.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseDirectoryDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the directory relative to the component itself. Must
be <code>parent</code> or <code>framework</code>.</p>

</td>
        </tr><tr id="UseDirectoryDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the directory, by which it was presented to this
component.</p>

</td>
        </tr><tr id="UseDirectoryDecl.target_path">
            <td>3</td>
            <td><code>target_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path where the capability should be installed in the component's
namespace.</p>
<p>Must be an absolute path starting with /.</p>

</td>
        </tr><tr id="UseDirectoryDecl.rights">
            <td>4</td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td><p>The rights required by the component to use this directory.</p>

</td>
        </tr><tr id="UseDirectoryDecl.subdir">
            <td>5</td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The subdirectory of this directory to use instead of the root. Optional.</p>

</td>
        </tr><tr id="UseDirectoryDecl.dependency_type">
            <td>6</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this use represents.</p>
<p>A component which offers a capability to a child from itself and uses a
capability from the same child, must mark the dependency as <code>weak</code>.  A
<code>weak</code> dependency implies that the capability may become unavailable at
any point. Taking a strong dependency on a child's capability will
cause this the child to shut down before its parent. When using a weak
dependency, the parent shuts down before the child.</p>

</td>
        </tr></table>

### UseEventDecl  {#UseEventDecl data-text="UseEventDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=127)*

<p>Declares an event used by a component, which was offered to it.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseEventDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the event. Must be |realm| or |framework|.</p>

</td>
        </tr><tr id="UseEventDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the event which was presented to this component.</p>

</td>
        </tr><tr id="UseEventDecl.target_name">
            <td>3</td>
            <td><code>target_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name which the component will use to refer to this event.</p>

</td>
        </tr><tr id="UseEventDecl.filter">
            <td>4</td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>Filter for the event. The structure of the filter depends on the event type. May be absent
for some events.</p>

</td>
        </tr><tr id="UseEventDecl.mode">
            <td>5</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#EventMode'>EventMode</a></code>
            </td>
            <td><p>The mode that the event can use.</p>

</td>
        </tr><tr id="UseEventDecl.dependency_type">
            <td>6</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this use represents.</p>
<p>A component which offers a capability to a child from itself and uses a
capability from the same child, must mark the dependency as <code>weak</code>.  A
<code>weak</code> dependency implies that the capability may become unavailable at
any point. Taking a strong dependency on a child's capability will
cause this the child to shut down before its parent. When using a weak
dependency, the parent shuts down before the child.</p>

</td>
        </tr></table>

### UseEventStreamDecl  {#UseEventStreamDecl data-text="UseEventStreamDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=156)*

<p>Declares a static EventStream used by a component.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseEventStreamDecl.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the event stream.</p>

</td>
        </tr><tr id="UseEventStreamDecl.subscriptions">
            <td>2</td>
            <td><code>subscriptions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EventSubscription'>EventSubscription</a>&gt;[100]</code>
            </td>
            <td><p>The set of events to which this EventStream is subscribed.
Note: This vector must be non-empty.</p>

</td>
        </tr></table>

### UseProtocolDecl  {#UseProtocolDecl data-text="UseProtocolDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=54)*

<p>Declares a protocol used by a component, which was offered to it.</p>
<p>A protocol is a service with a single instance, provided by a single FIDL
protocol.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseProtocolDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the protocol relative to the component itself.
Must be <code>parent</code>, <code>framework</code>, <code>debug</code> or <code>capability</code>.</p>

</td>
        </tr><tr id="UseProtocolDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the protocol, by which it was presented to this
component.</p>

</td>
        </tr><tr id="UseProtocolDecl.target_path">
            <td>3</td>
            <td><code>target_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path where the capability should be installed in the component's
namespace.</p>
<p>Must be an absolute path starting with /.</p>

</td>
        </tr><tr id="UseProtocolDecl.dependency_type">
            <td>4</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this use represents.</p>
<p>A component which offers a capability to a child from itself and uses a
capability from the same child, must mark the dependency as <code>weak</code>.  A
<code>weak</code> dependency implies that the capability may become unavailable at
any point. Taking a strong dependency on a child's capability will
cause this the child to shut down before its parent. When using a weak
dependency, the parent shuts down before the child.</p>

</td>
        </tr></table>

### UseServiceDecl  {#UseServiceDecl data-text="UseServiceDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=24)*

<p>Declares a service used by a component, which was offered to it.</p>
<p>To learn more about services, see:
https://fuchsia.dev/fuchsia-src/glossary#service</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseServiceDecl.source">
            <td>1</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#Ref'>Ref</a></code>
            </td>
            <td><p>The provider of the service relative to the component itself. Must
be <code>parent</code> or <code>framework</code>.</p>

</td>
        </tr><tr id="UseServiceDecl.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the service, by which it was presented to this
component.</p>

</td>
        </tr><tr id="UseServiceDecl.target_path">
            <td>3</td>
            <td><code>target_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path where the capability should be installed in the component's
namespace.</p>
<p>Must be an absolute path starting with /.</p>

</td>
        </tr><tr id="UseServiceDecl.dependency_type">
            <td>4</td>
            <td><code>dependency_type</code></td>
            <td>
                <code><a class='link' href='#DependencyType'>DependencyType</a></code>
            </td>
            <td><p>The dependency type this use represents.</p>
<p>A component which offers a capability to a child from itself and uses a
capability from the same child, must mark the dependency as <code>weak</code>.  A
<code>weak</code> dependency implies that the capability may become unavailable at
any point. Taking a strong dependency on a child's capability will
cause this the child to shut down before its parent. When using a weak
dependency, the parent shuts down before the child.</p>

</td>
        </tr></table>

### UseStorageDecl  {#UseStorageDecl data-text="UseStorageDecl"}


*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=114)*

<p>Declares storage used by a component, which was offered to it.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UseStorageDecl.source_name">
            <td>1</td>
            <td><code>source_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name identifying the storage, by which it was presented to this
component.</p>

</td>
        </tr><tr id="UseStorageDecl.target_path">
            <td>2</td>
            <td><code>target_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path where the capability should be installed in the component's
namespace.</p>
<p>Must be an absolute path starting with /.</p>

</td>
        </tr></table>

### WorkRequest  {#WorkRequest data-text="WorkRequest"}


*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=22)*

<p>Parameters for a new piece of work to be scheduled.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="WorkRequest.start">
            <td>1</td>
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='#Start'>Start</a></code>
            </td>
            <td><p>Time when corresponding work item should be <em>first</em> scheduled.</p>

</td>
        </tr><tr id="WorkRequest.period">
            <td>2</td>
            <td><code>period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Delay between repeated schedulings of corresponding work item. This is left unspecified for
one-shot work that should not repeat. Repeating work items are rescheduled indefinitely
until it is canceled.</p>

</td>
        </tr></table>



## **UNIONS**

### CapabilityDecl [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#CapabilityDecl data-text="CapabilityDecl"}
*Defined in [fuchsia.sys2/capability_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/capability_decl.fidl;l=10)*

<p>Declares a capability defined by this component.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="CapabilityDecl.service">
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#ServiceDecl'>ServiceDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolDecl'>ProtocolDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.directory">
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#DirectoryDecl'>DirectoryDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.storage">
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#StorageDecl'>StorageDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.runner">
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='#RunnerDecl'>RunnerDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.resolver">
            <td><code>resolver</code></td>
            <td>
                <code><a class='link' href='#ResolverDecl'>ResolverDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CapabilityDecl.event">
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#EventDecl'>EventDecl</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ComponentResolver_Resolve_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentResolver_Resolve_Result data-text="ComponentResolver_Resolve_Result"}
*Defined in [fuchsia.sys2/component_resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/runtime/component_resolver.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ComponentResolver_Resolve_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ComponentResolver_Resolve_Response'>ComponentResolver_Resolve_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ComponentResolver_Resolve_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ResolverError'>ResolverError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### CrashIntrospect_FindComponentByThreadKoid_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#CrashIntrospect_FindComponentByThreadKoid_Result data-text="CrashIntrospect_FindComponentByThreadKoid_Result"}
*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CrashIntrospect_FindComponentByThreadKoid_Response'>CrashIntrospect_FindComponentByThreadKoid_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DebugRegistration [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DebugRegistration data-text="DebugRegistration"}
*Defined in [fuchsia.sys2/environment_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/environment_decl.fidl;l=81)*

<p>Declares a capability registered in the debug section of an environment.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DebugRegistration.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#DebugProtocolRegistration'>DebugProtocolRegistration</a></code>
            </td>
            <td>
</td>
        </tr></table>

### EventErrorPayload [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#EventErrorPayload data-text="EventErrorPayload"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=99)*

<p>Encapsulates additional data for some event errors.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EventErrorPayload.capability_requested">
            <td><code>capability_requested</code></td>
            <td>
                <code><a class='link' href='#CapabilityRequestedError'>CapabilityRequestedError</a></code>
            </td>
            <td><p>Payload for CapabilityRequested events</p>

</td>
        </tr><tr id="EventErrorPayload.capability_routed">
            <td><code>capability_routed</code></td>
            <td>
                <code><a class='link' href='#CapabilityRoutedError'>CapabilityRoutedError</a></code>
            </td>
            <td><p>Payload for CapabilityRouted events</p>

</td>
        </tr><tr id="EventErrorPayload.purged">
            <td><code>purged</code></td>
            <td>
                <code><a class='link' href='#PurgedError'>PurgedError</a></code>
            </td>
            <td><p>Payload for Purged events.</p>

</td>
        </tr><tr id="EventErrorPayload.directory_ready">
            <td><code>directory_ready</code></td>
            <td>
                <code><a class='link' href='#DirectoryReadyError'>DirectoryReadyError</a></code>
            </td>
            <td><p>Payload for DirectoryReady events</p>

</td>
        </tr><tr id="EventErrorPayload.discovered">
            <td><code>discovered</code></td>
            <td>
                <code><a class='link' href='#DiscoveredError'>DiscoveredError</a></code>
            </td>
            <td><p>Payload for Discovered events.</p>

</td>
        </tr><tr id="EventErrorPayload.destroyed">
            <td><code>destroyed</code></td>
            <td>
                <code><a class='link' href='#DestroyedError'>DestroyedError</a></code>
            </td>
            <td><p>Payload for Destroyed events.</p>

</td>
        </tr><tr id="EventErrorPayload.resolved">
            <td><code>resolved</code></td>
            <td>
                <code><a class='link' href='#ResolvedError'>ResolvedError</a></code>
            </td>
            <td><p>Payload for Resolved events</p>

</td>
        </tr><tr id="EventErrorPayload.running">
            <td><code>running</code></td>
            <td>
                <code><a class='link' href='#RunningError'>RunningError</a></code>
            </td>
            <td><p>Payload for Running events</p>

</td>
        </tr><tr id="EventErrorPayload.started">
            <td><code>started</code></td>
            <td>
                <code><a class='link' href='#StartedError'>StartedError</a></code>
            </td>
            <td><p>Payload for Started events</p>

</td>
        </tr><tr id="EventErrorPayload.stopped">
            <td><code>stopped</code></td>
            <td>
                <code><a class='link' href='#StoppedError'>StoppedError</a></code>
            </td>
            <td><p>Payload for Stopped events</p>

</td>
        </tr></table>

### EventPayload [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventPayload data-text="EventPayload"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=174)*

<p>Encapsulates additional data/protocols for some event types.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EventPayload.capability_requested">
            <td><code>capability_requested</code></td>
            <td>
                <code><a class='link' href='#CapabilityRequestedPayload'>CapabilityRequestedPayload</a></code>
            </td>
            <td><p>Payload for CapabilityRequested events</p>

</td>
        </tr><tr id="EventPayload.capability_routed">
            <td><code>capability_routed</code></td>
            <td>
                <code><a class='link' href='#CapabilityRoutedPayload'>CapabilityRoutedPayload</a></code>
            </td>
            <td><p>Payload for CapabilityRouted events</p>

</td>
        </tr><tr id="EventPayload.purged">
            <td><code>purged</code></td>
            <td>
                <code><a class='link' href='#PurgedPayload'>PurgedPayload</a></code>
            </td>
            <td><p>Payload for Purged events.</p>

</td>
        </tr><tr id="EventPayload.directory_ready">
            <td><code>directory_ready</code></td>
            <td>
                <code><a class='link' href='#DirectoryReadyPayload'>DirectoryReadyPayload</a></code>
            </td>
            <td><p>Payload for DirectoryReady events</p>

</td>
        </tr><tr id="EventPayload.discovered">
            <td><code>discovered</code></td>
            <td>
                <code><a class='link' href='#DiscoveredPayload'>DiscoveredPayload</a></code>
            </td>
            <td><p>Payload for Discovered events.</p>

</td>
        </tr><tr id="EventPayload.destroyed">
            <td><code>destroyed</code></td>
            <td>
                <code><a class='link' href='#DestroyedPayload'>DestroyedPayload</a></code>
            </td>
            <td><p>Payload for Destroyed events.</p>

</td>
        </tr><tr id="EventPayload.resolved">
            <td><code>resolved</code></td>
            <td>
                <code><a class='link' href='#ResolvedPayload'>ResolvedPayload</a></code>
            </td>
            <td><p>Payload for Resolved events</p>

</td>
        </tr><tr id="EventPayload.running">
            <td><code>running</code></td>
            <td>
                <code><a class='link' href='#RunningPayload'>RunningPayload</a></code>
            </td>
            <td><p>Payload for Running events</p>

</td>
        </tr><tr id="EventPayload.started">
            <td><code>started</code></td>
            <td>
                <code><a class='link' href='#StartedPayload'>StartedPayload</a></code>
            </td>
            <td><p>Payload for Started events</p>

</td>
        </tr><tr id="EventPayload.stopped">
            <td><code>stopped</code></td>
            <td>
                <code><a class='link' href='#StoppedPayload'>StoppedPayload</a></code>
            </td>
            <td><p>Payload for Stopped events</p>

</td>
        </tr></table>

### EventResult [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventResult data-text="EventResult"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=77)*

<p>Describes the result of a state transition.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EventResult.payload">
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPayload'>EventPayload</a></code>
            </td>
            <td><p>The payload of the event if the state transition described by the event
succeeds.</p>

</td>
        </tr><tr id="EventResult.error">
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#EventError'>EventError</a></code>
            </td>
            <td><p>The error that caused the state transition described by the event to
fail.</p>

</td>
        </tr></table>

### EventSource_Subscribe_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#EventSource_Subscribe_Result data-text="EventSource_Subscribe_Result"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=311)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EventSource_Subscribe_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EventSource_Subscribe_Response'>EventSource_Subscribe_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EventSource_Subscribe_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### EventSource_TakeStaticEventStream_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventSource_TakeStaticEventStream_Result data-text="EventSource_TakeStaticEventStream_Result"}
*Defined in [fuchsia.sys2/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=321)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EventSource_TakeStaticEventStream_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EventSource_TakeStaticEventStream_Response'>EventSource_TakeStaticEventStream_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EventSource_TakeStaticEventStream_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ExposeDecl [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExposeDecl data-text="ExposeDecl"}
*Defined in [fuchsia.sys2/expose_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/expose_decl.fidl;l=11)*

<p>Declares a capability exposed to either a component's containing realm or to the framework.
For example, a legacy service exposed by the component at runtime.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExposeDecl.service">
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#ExposeServiceDecl'>ExposeServiceDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExposeDecl.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ExposeProtocolDecl'>ExposeProtocolDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExposeDecl.directory">
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#ExposeDirectoryDecl'>ExposeDirectoryDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExposeDecl.runner">
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='#ExposeRunnerDecl'>ExposeRunnerDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExposeDecl.resolver">
            <td><code>resolver</code></td>
            <td>
                <code><a class='link' href='#ExposeResolverDecl'>ExposeResolverDecl</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LifecycleController_Bind_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_Bind_Result data-text="LifecycleController_Bind_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifecycleController_Bind_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Bind_Response'>LifecycleController_Bind_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LifecycleController_Bind_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LifecycleController_CreateChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_CreateChild_Result data-text="LifecycleController_CreateChild_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifecycleController_CreateChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_CreateChild_Response'>LifecycleController_CreateChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LifecycleController_CreateChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LifecycleController_DestroyChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_DestroyChild_Result data-text="LifecycleController_DestroyChild_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifecycleController_DestroyChild_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_DestroyChild_Response'>LifecycleController_DestroyChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LifecycleController_DestroyChild_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LifecycleController_Resolve_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_Resolve_Result data-text="LifecycleController_Resolve_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifecycleController_Resolve_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Resolve_Response'>LifecycleController_Resolve_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LifecycleController_Resolve_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LifecycleController_Stop_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_Stop_Result data-text="LifecycleController_Stop_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LifecycleController_Stop_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_Stop_Response'>LifecycleController_Stop_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LifecycleController_Stop_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OfferDecl [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OfferDecl data-text="OfferDecl"}
*Defined in [fuchsia.sys2/offer_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/offer_decl.fidl;l=13)*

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
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=66)*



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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_DestroyChild_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_DestroyChild_Result data-text="Realm_DestroyChild_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=81)*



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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_ListChildren_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_ListChildren_Result data-text="Realm_ListChildren_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=99)*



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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_OpenExposedDir_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Realm_OpenExposedDir_Result data-text="Realm_OpenExposedDir_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=45)*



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
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Ref [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Ref data-text="Ref"}
*Defined in [fuchsia.sys2/relative_refs.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/relative_refs.fidl;l=10)*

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

### Start [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Start data-text="Start"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=13)*

<p>Different ways to specify when to schedule a work item for the first time.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Start.delay">
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>A non-negative delay to wait before scheduling work.</p>

</td>
        </tr><tr id="Start.monotonic_time">
            <td><code>monotonic_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>A fixed point in time to start scheduling work, interpreted like <code>ZX_CLOCK_MONOTONIC</code>:
number of nanoseconds since the system was powered on.</p>

</td>
        </tr></table>

### StorageAdmin_DeleteComponentStorage_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_DeleteComponentStorage_Result data-text="StorageAdmin_DeleteComponentStorage_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StorageAdmin_DeleteComponentStorage_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteComponentStorage_Response'>StorageAdmin_DeleteComponentStorage_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StorageAdmin_DeleteComponentStorage_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StorageAdmin_ListStorageInRealm_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_ListStorageInRealm_Result data-text="StorageAdmin_ListStorageInRealm_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StorageAdmin_ListStorageInRealm_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_ListStorageInRealm_Response'>StorageAdmin_ListStorageInRealm_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StorageAdmin_ListStorageInRealm_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StorageAdmin_OpenComponentStorageById_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_OpenComponentStorageById_Result data-text="StorageAdmin_OpenComponentStorageById_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StorageAdmin_OpenComponentStorageById_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenComponentStorageById_Response'>StorageAdmin_OpenComponentStorageById_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StorageAdmin_OpenComponentStorageById_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### UseDecl [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UseDecl data-text="UseDecl"}
*Defined in [fuchsia.sys2/use_decl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/use_decl.fidl;l=11)*

<p>Declares a capability used by a component, which was offered to it.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UseDecl.service">
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#UseServiceDecl'>UseServiceDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UseDecl.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#UseProtocolDecl'>UseProtocolDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UseDecl.directory">
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#UseDirectoryDecl'>UseDirectoryDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UseDecl.storage">
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#UseStorageDecl'>UseStorageDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UseDecl.event">
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#UseEventDecl'>UseEventDecl</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UseDecl.event_stream">
            <td><code>event_stream</code></td>
            <td>
                <code><a class='link' href='#UseEventStreamDecl'>UseEventStreamDecl</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Value [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Value data-text="Value"}
*Defined in [fuchsia.sys2/object.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/decls/object.fidl;l=7)*

<p>A value is a boolean, integer, float, string, vector, or object.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Value.bit">
            <td><code>bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.inum">
            <td><code>inum</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.fnum">
            <td><code>fnum</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.str">
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.vec">
            <td><code>vec</code></td>
            <td>
                <code><a class='link' href='#Vector'>Vector</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.obj">
            <td><code>obj</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WorkSchedulerControl_GetBatchPeriod_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WorkSchedulerControl_GetBatchPeriod_Result data-text="WorkSchedulerControl_GetBatchPeriod_Result"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="WorkSchedulerControl_GetBatchPeriod_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WorkSchedulerControl_GetBatchPeriod_Response'>WorkSchedulerControl_GetBatchPeriod_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="WorkSchedulerControl_GetBatchPeriod_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WorkSchedulerControl_SetBatchPeriod_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WorkSchedulerControl_SetBatchPeriod_Result data-text="WorkSchedulerControl_SetBatchPeriod_Result"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=88)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="WorkSchedulerControl_SetBatchPeriod_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WorkSchedulerControl_SetBatchPeriod_Response'>WorkSchedulerControl_SetBatchPeriod_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="WorkSchedulerControl_SetBatchPeriod_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WorkScheduler_CancelWork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WorkScheduler_CancelWork_Result data-text="WorkScheduler_CancelWork_Result"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="WorkScheduler_CancelWork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WorkScheduler_CancelWork_Response'>WorkScheduler_CancelWork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="WorkScheduler_CancelWork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WorkScheduler_ScheduleWork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WorkScheduler_ScheduleWork_Result data-text="WorkScheduler_ScheduleWork_Result"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="WorkScheduler_ScheduleWork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#WorkScheduler_ScheduleWork_Response'>WorkScheduler_ScheduleWork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="WorkScheduler_ScheduleWork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Worker_DoWork_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Worker_DoWork_Result data-text="Worker_DoWork_Result"}
*Defined in [fuchsia.sys2/work_scheduler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Worker_DoWork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Worker_DoWork_Response'>Worker_DoWork_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Worker_DoWork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_CAPABILITY_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=13">MAX_CAPABILITY_ID_LENGTH</a></td>
            <td>
                    <code>50</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum string length of a capability ID.
This value is currently set arbitrarily.</p>

</td>
        </tr>
    <tr id="MAX_DYNAMIC_OFFER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=14">MAX_DYNAMIC_OFFER_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of dynamic offers that can target a created component.</p>

</td>
        </tr>
    <tr id="MAX_ERROR_DESCRIPTION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/events.fidl;l=16">MAX_ERROR_DESCRIPTION_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum string length of an error description.</p>

</td>
        </tr>
    <tr id="MAX_HANDLE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=11">MAX_HANDLE_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of handles that can be passed to a created component.</p>

</td>
        </tr>
    <tr id="MAX_STORAGE_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=12">MAX_STORAGE_ID_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a storage instance ID.
A storage instance ID is a 128-bit UUID, which when encoded
in hex notation is 32 characters long.</p>

</td>
        </tr>
    <tr id="MAX_WORK_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=9">MAX_WORK_ID_LENGTH</a></td>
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
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="WorkId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/work_scheduler.fidl;l=10">WorkId</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_WORK_ID_LENGTH'>MAX_WORK_ID_LENGTH</a></code>]</td>
            <td>
</td>
        </tr></table>

