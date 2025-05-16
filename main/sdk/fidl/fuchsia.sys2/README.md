<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.sys2

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## ConfigOverride {#ConfigOverride}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=339)*
<p>Manages structured configuration override values for components.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### SetStructuredConfig {#ConfigOverride.SetStructuredConfig}

<p>Sets structured configuration fields with override values for the
component instance identified by moniker.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ConfigOverride.SetStructuredConfig_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>fields</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ConfigOverride'>ConfigOverride</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ConfigOverride.SetStructuredConfig_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConfigOverride_SetStructuredConfig_Result'>ConfigOverride_SetStructuredConfig_Result</a></code>
            </td>
        </tr>
</table>

### UnsetStructuredConfig {#ConfigOverride.UnsetStructuredConfig}

<p>Unsets structured configuration overrides for the component instance
identified by moniker.  If an empty moniker is supplied, then all
structured configuration overrides will be cleared.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#ConfigOverride.UnsetStructuredConfig_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#ConfigOverride.UnsetStructuredConfig_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConfigOverride_UnsetStructuredConfig_Result'>ConfigOverride_UnsetStructuredConfig_Result</a></code>
            </td>
        </tr>
</table>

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
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
        </tr>
</table>


#### Response {#CrashIntrospect.FindComponentByThreadKoid_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CrashIntrospect_FindComponentByThreadKoid_Result'>CrashIntrospect_FindComponentByThreadKoid_Result</a></code>
            </td>
        </tr>
</table>

## InstanceIterator {#InstanceIterator}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=365)*
<p>An iterator over all instances in the realm</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


### Next {#InstanceIterator.Next}




#### Request {#InstanceIterator.Next_Request}

&lt;EMPTY&gt;


#### Response {#InstanceIterator.Next_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>infos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Instance'>Instance</a>&gt;</code>
            </td>
        </tr>
</table>

## LifecycleController {#LifecycleController}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=116)*
<p>Mutates the component instance state in a realm.</p>


### CreateInstance {#LifecycleController.CreateInstance}

<p>Creates a new child instance identified by the given moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The function returns once the child instance has been added to the topology.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.CreateInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#CollectionRef'>CollectionRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Child'>Child</a></code>
            </td>
        </tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#CreateChildArgs'>CreateChildArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.CreateInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_CreateInstance_Result'>LifecycleController_CreateInstance_Result</a></code>
            </td>
        </tr>
</table>

### DestroyInstance {#LifecycleController.DestroyInstance}

<p>Destroys the instance identified by the given moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The function returns once the child instance no longer exists in the topology.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.DestroyInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a></code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.DestroyInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_DestroyInstance_Result'>LifecycleController_DestroyInstance_Result</a></code>
            </td>
        </tr>
</table>

### ResolveInstance {#LifecycleController.ResolveInstance}

<p>Resolves the instance identified by the given moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The function returns once the instance has been resolved.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.ResolveInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.ResolveInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_ResolveInstance_Result'>LifecycleController_ResolveInstance_Result</a></code>
            </td>
        </tr>
</table>

### StartInstance {#LifecycleController.StartInstance}

<p>Starts the instance identified by the given moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The client can pass in the server end of a channel
for the fuchsia.component.Binder protocol. This protocol
will notify the client when the instance has stopped.</p>
<p>The function returns once the instance has been started. Calling
StartInstance() when the instance is already running is a no-op, but
it will connect the Binder channel if a valid handle is provided.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.StartInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>binder</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Binder'>Binder</a></code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.StartInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StartInstance_Result'>LifecycleController_StartInstance_Result</a></code>
            </td>
        </tr>
</table>

### StartInstanceWithArgs {#LifecycleController.StartInstanceWithArgs}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>



#### Request {#LifecycleController.StartInstanceWithArgs_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>binder</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Binder'>Binder</a></code>
            </td>
        </tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#StartChildArgs'>StartChildArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.StartInstanceWithArgs_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StartInstanceWithArgs_Result'>LifecycleController_StartInstanceWithArgs_Result</a></code>
            </td>
        </tr>
</table>

### StopInstance {#LifecycleController.StopInstance}

<p>Stops the instance identified by the given moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The function returns once the instance has been stopped.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.StopInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.StopInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StopInstance_Result'>LifecycleController_StopInstance_Result</a></code>
            </td>
        </tr>
</table>

### UnresolveInstance {#LifecycleController.UnresolveInstance}

<p>Unresolves the component designated by the provided moniker. Relative
monikers must start with &quot;./&quot;.</p>
<p>The function returns once the instance has been unresolved.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#LifecycleController.UnresolveInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#LifecycleController.UnresolveInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_UnresolveInstance_Result'>LifecycleController_UnresolveInstance_Result</a></code>
            </td>
        </tr>
</table>

## ManifestBytesIterator {#ManifestBytesIterator}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=373)*
<p>An iterator over the bytes of an instance's manifest</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


### Next {#ManifestBytesIterator.Next}




#### Request {#ManifestBytesIterator.Next_Request}

&lt;EMPTY&gt;


#### Response {#ManifestBytesIterator.Next_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>infos</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>

## RealmExplorer {#RealmExplorer}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=391)*
<p>Offers basic introspection into component instances under a realm.</p>


## RealmQuery {#RealmQuery}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=231)*
<p>Offers detailed introspection into component instances under a realm.</p>


### ConnectToStorageAdmin {#RealmQuery.ConnectToStorageAdmin}

<p>Connects to the StorageAdmin protocol of a storage declared by an instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.ConnectToStorageAdmin_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>storage_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#name'>name</a></code>
            </td>
        </tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#StorageAdmin'>StorageAdmin</a></code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.ConnectToStorageAdmin_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ConnectToStorageAdmin_Result'>RealmQuery_ConnectToStorageAdmin_Result</a></code>
            </td>
        </tr>
</table>

### ConstructNamespace {#RealmQuery.ConstructNamespace}

<p>Constructs the namespace of an instance as determined by its use declarations.
This is usually identical to what would be given to the component's runner on
component start time, unless extended by
<code>fuchsia.component/StartChildArgs.namespace_entries</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.ConstructNamespace_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.ConstructNamespace_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ConstructNamespace_Result'>RealmQuery_ConstructNamespace_Result</a></code>
            </td>
        </tr>
</table>

### GetAllInstances {#RealmQuery.GetAllInstances}

<p>Returns an iterator over all component instances in this realm and instances within resolved
children, recursively. Unresolved child components will be included in this list, but
children of unresolved children will not be.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.GetAllInstances_Request}

&lt;EMPTY&gt;


#### Response {#RealmQuery.GetAllInstances_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetAllInstances_Result'>RealmQuery_GetAllInstances_Result</a></code>
            </td>
        </tr>
</table>

### GetInstance {#RealmQuery.GetInstance}

<p>Gets an instance identified by its moniker.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.GetInstance_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.GetInstance_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetInstance_Result'>RealmQuery_GetInstance_Result</a></code>
            </td>
        </tr>
</table>

### GetManifest {#RealmQuery.GetManifest}

<p>Prefer <code>GetResolvedDeclaration</code> if available for your target API level.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 22</span> <span class="fidl-attribute fidl-version">Deprecated: 12</span> <span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.GetManifest_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.GetManifest_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetManifest_Result'>RealmQuery_GetManifest_Result</a></code>
            </td>
        </tr>
</table>

### GetResolvedDeclaration {#RealmQuery.GetResolvedDeclaration}

<p>Gets the manifest of an instance identified by its moniker.</p>
<p>The manifest is encoded in its standalone persistable format per RFC-0120 and
is sent across using an iterator. Some manifests are too large to send over a
Zircon channel and we can't use a VMO because we need an approach that is
compatible with overnet.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 13</span></div>



#### Request {#RealmQuery.GetResolvedDeclaration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.GetResolvedDeclaration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetResolvedDeclaration_Result'>RealmQuery_GetResolvedDeclaration_Result</a></code>
            </td>
        </tr>
</table>

### GetStructuredConfig {#RealmQuery.GetStructuredConfig}

<p>Gets the structured config of an instance identified by its moniker.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.GetStructuredConfig_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.GetStructuredConfig_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetStructuredConfig_Result'>RealmQuery_GetStructuredConfig_Result</a></code>
            </td>
        </tr>
</table>

### Open {#RealmQuery.Open}

<p>[DEPRECATED - Use OpenDirectory instead.]</p>
<p>Makes an fuchsia.io.Directory/Open call on a directory in an instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 25</span>  <span class="fidl-attribute fidl-version">Added: 11</span></div>



#### Request {#RealmQuery.Open_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>dir_type</code></td>
            <td>
                <code><a class='link' href='#OpenDirType'>OpenDirType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OpenFlags'>OpenFlags</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ModeType'>ModeType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>path</code></td>
            <td>
                <code>string:4095</code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.Open_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_Open_Result'>RealmQuery_Open_Result</a></code>
            </td>
        </tr>
</table>

### OpenDirectory {#RealmQuery.OpenDirectory}

<p>Opens the specified directory in an instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>



#### Request {#RealmQuery.OpenDirectory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>dir_type</code></td>
            <td>
                <code><a class='link' href='#OpenDirType'>OpenDirType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.OpenDirectory_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_OpenDirectory_Result'>RealmQuery_OpenDirectory_Result</a></code>
            </td>
        </tr>
</table>

### ResolveDeclaration {#RealmQuery.ResolveDeclaration}

<p>Gets the manifest of a component URL as if it were a child of the specified parent
without actually creating or starting that component.</p>
<p>The manifest is encoded in its standalone persistable format per RFC-0120 and
is sent across using an iterator. Some manifests are too large to send over a
Zircon channel and we can't use a VMO because we need an approach that is
compatible with overnet.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>



#### Request {#RealmQuery.ResolveDeclaration_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>child_location</code></td>
            <td>
                <code><a class='link' href='#ChildLocation'>ChildLocation</a></code>
            </td>
        </tr>
        <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr>
</table>


#### Response {#RealmQuery.ResolveDeclaration_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ResolveDeclaration_Result'>RealmQuery_ResolveDeclaration_Result</a></code>
            </td>
        </tr>
</table>

## RouteValidator {#RouteValidator}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=125)*


### Route {#RouteValidator.Route}

<p>Routes a component's used or exposed capabilities, and returns
information about them.</p>
<p>If <code>targets</code> is empty, returns results for all the component's used and
exposed capabilities. Otherwise, returns only results for capabilities
specified in <code>targets</code>.</p>
<p>This method only supports routing namespace capabilities (protocols,
directories, services, and storage).</p>
<p>Errors:</p>
<ul>
<li>INVALID_ARGUMENTS: The given moniker or name is not valid, or <code>name</code>
is not a namespace capability.</li>
<li>INSTANCE_NOT_FOUND: No instance was found matching the given moniker.</li>
<li>RESOURCE_NOT_FOUND: No capability was found matching one of the given names.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>



#### Request {#RouteValidator.Route_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteTarget'>RouteTarget</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#RouteValidator.Route_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteValidator_Route_Result'>RouteValidator_Route_Result</a></code>
            </td>
        </tr>
</table>

### Validate {#RouteValidator.Validate}

<p>Routes all incoming and exposed capabilities of a component identified by the given
moniker. If the routing failed, an error is returned in the response.
This function may cause components to be resolved.</p>
<p>Errors:</p>
<ul>
<li>INVALID_ARGUMENTS: The given moniker is not valid.</li>
<li>INSTANCE_NOT_FOUND: No instance was found matching the given moniker.</li>
</ul>



#### Request {#RouteValidator.Validate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#RouteValidator.Validate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RouteValidator_Validate_Result'>RouteValidator_Validate_Result</a></code>
            </td>
        </tr>
</table>

## StorageAdmin {#StorageAdmin}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=46)*


### DeleteAllStorageContents {#StorageAdmin.DeleteAllStorageContents}

<p>Deletes the contents of all the storage. Storage directories are retained so any components
using storage will be able to continue using it to create new files and directories.
Returns fuchsia.component.Error::INTERNAL only if no storage at all could be cleared.
Returns successfully even if some errors happen during the deletion progress.</p>



#### Request {#StorageAdmin.DeleteAllStorageContents_Request}

&lt;EMPTY&gt;


#### Response {#StorageAdmin.DeleteAllStorageContents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteAllStorageContents_Result'>StorageAdmin_DeleteAllStorageContents_Result</a></code>
            </td>
        </tr>
</table>

### DeleteComponentStorage {#StorageAdmin.DeleteComponentStorage}

<p>Deletes the contents of the storage for this component. The moniker can be a regular
moniker (ie, &quot;foo/bar&quot;) or a moniker with internal instance IDs (unusual, ie, &quot;foo:0/bar:0&quot;).
Preserves the component's subdirectory itself within the storage backing directory.</p>



#### Request {#StorageAdmin.DeleteComponentStorage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
</table>


#### Response {#StorageAdmin.DeleteComponentStorage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteComponentStorage_Result'>StorageAdmin_DeleteComponentStorage_Result</a></code>
            </td>
        </tr>
</table>

### GetStatus {#StorageAdmin.GetStatus}

<p>Get the current status of the storage.</p>



#### Request {#StorageAdmin.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#StorageAdmin.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_GetStatus_Result'>StorageAdmin_GetStatus_Result</a></code>
            </td>
        </tr>
</table>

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
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>iterator</code></td>
            <td>
                <code>server_end:<a class='link' href='#StorageIterator'>StorageIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#StorageAdmin.ListStorageInRealm_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_ListStorageInRealm_Result'>StorageAdmin_ListStorageInRealm_Result</a></code>
            </td>
        </tr>
</table>

### OpenComponentStorage {#StorageAdmin.OpenComponentStorage}

<p>[DEPRECATED - Use OpenStorage instead.]</p>
<p>Opens the isolated directory for the given component. The open request will provision
the storage if it hasn't been already.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 25</span></div>



#### Request {#StorageAdmin.OpenComponentStorage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OpenFlags'>OpenFlags</a></code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#ModeType'>ModeType</a></code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
        </tr>
</table>


### OpenComponentStorageById {#StorageAdmin.OpenComponentStorageById}

<p>Opens the isolated directory for the given storage ID. The open request will provision
the storage if it hasn't been already.</p>



#### Request {#StorageAdmin.OpenComponentStorageById_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
        </tr>
</table>


#### Response {#StorageAdmin.OpenComponentStorageById_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenComponentStorageById_Result'>StorageAdmin_OpenComponentStorageById_Result</a></code>
            </td>
        </tr>
</table>

### OpenStorage {#StorageAdmin.OpenStorage}

<p>Opens the isolated directory for the given component. The open request will provision
the storage if it hasn't been already.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>



#### Request {#StorageAdmin.OpenStorage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>relative_moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
        </tr>
        <tr>
            <td><code>object</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
        </tr>
</table>


#### Response {#StorageAdmin.OpenStorage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenStorage_Result'>StorageAdmin_OpenStorage_Result</a></code>
            </td>
        </tr>
</table>

## StorageIterator {#StorageIterator}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=102)*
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
                <code>vector&lt;string:4096&gt;</code>
            </td>
        </tr>
</table>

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


## **STRUCTS**

### ConfigOverride_SetStructuredConfig_Response  {#ConfigOverride_SetStructuredConfig_Response data-text="ConfigOverride_SetStructuredConfig_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=349)*

&lt;EMPTY&gt;

### ConfigOverride_UnsetStructuredConfig_Response  {#ConfigOverride_UnsetStructuredConfig_Response data-text="ConfigOverride_UnsetStructuredConfig_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=360)*

&lt;EMPTY&gt;

### CrashIntrospect_FindComponentByThreadKoid_Response  {#CrashIntrospect_FindComponentByThreadKoid_Response data-text="CrashIntrospect_FindComponentByThreadKoid_Response"}
*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CrashIntrospect_FindComponentByThreadKoid_Response.info">
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ComponentCrashInfo'>ComponentCrashInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LifecycleController_CreateInstance_Response  {#LifecycleController_CreateInstance_Response data-text="LifecycleController_CreateInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=177)*

&lt;EMPTY&gt;

### LifecycleController_DestroyInstance_Response  {#LifecycleController_DestroyInstance_Response data-text="LifecycleController_DestroyInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=187)*

&lt;EMPTY&gt;

### LifecycleController_ResolveInstance_Response  {#LifecycleController_ResolveInstance_Response data-text="LifecycleController_ResolveInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=156)*

&lt;EMPTY&gt;

### LifecycleController_StartInstanceWithArgs_Response  {#LifecycleController_StartInstanceWithArgs_Response data-text="LifecycleController_StartInstanceWithArgs_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=138)*

&lt;EMPTY&gt;

### LifecycleController_StartInstance_Response  {#LifecycleController_StartInstance_Response data-text="LifecycleController_StartInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=131)*

&lt;EMPTY&gt;

### LifecycleController_StopInstance_Response  {#LifecycleController_StopInstance_Response data-text="LifecycleController_StopInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=147)*

&lt;EMPTY&gt;

### LifecycleController_UnresolveInstance_Response  {#LifecycleController_UnresolveInstance_Response data-text="LifecycleController_UnresolveInstance_Response"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=165)*

&lt;EMPTY&gt;

### RealmQuery_ConnectToStorageAdmin_Response  {#RealmQuery_ConnectToStorageAdmin_Response data-text="RealmQuery_ConnectToStorageAdmin_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=320)*

&lt;EMPTY&gt;

### RealmQuery_ConstructNamespace_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_ConstructNamespace_Response data-text="RealmQuery_ConstructNamespace_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=301)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_ConstructNamespace_Response.namespace">
            <td><code>namespace</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;</code>
            </td>
            <td><p>The directory handles + paths that constitute the component's namespace.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_GetAllInstances_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetAllInstances_Response data-text="RealmQuery_GetAllInstances_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=290)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_GetAllInstances_Response.iterator">
            <td><code>iterator</code></td>
            <td>
                <code>client_end:<a class='link' href='#InstanceIterator'>InstanceIterator</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_GetInstance_Response  {#RealmQuery_GetInstance_Response data-text="RealmQuery_GetInstance_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=236)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_GetInstance_Response.instance">
            <td><code>instance</code></td>
            <td>
                <code><a class='link' href='#Instance'>Instance</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_GetManifest_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetManifest_Response data-text="RealmQuery_GetManifest_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=258)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_GetManifest_Response.iterator">
            <td><code>iterator</code></td>
            <td>
                <code>client_end:<a class='link' href='#ManifestBytesIterator'>ManifestBytesIterator</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_GetResolvedDeclaration_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetResolvedDeclaration_Response data-text="RealmQuery_GetResolvedDeclaration_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=249)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_GetResolvedDeclaration_Response.iterator">
            <td><code>iterator</code></td>
            <td>
                <code>client_end:<a class='link' href='#ManifestBytesIterator'>ManifestBytesIterator</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_GetStructuredConfig_Response  {#RealmQuery_GetStructuredConfig_Response data-text="RealmQuery_GetStructuredConfig_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=282)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_GetStructuredConfig_Response.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ResolvedConfig'>ResolvedConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RealmQuery_OpenDirectory_Response  {#RealmQuery_OpenDirectory_Response data-text="RealmQuery_OpenDirectory_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=312)*

&lt;EMPTY&gt;

### RealmQuery_Open_Response  {#RealmQuery_Open_Response data-text="RealmQuery_Open_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=333)*

&lt;EMPTY&gt;

### RealmQuery_ResolveDeclaration_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_ResolveDeclaration_Response data-text="RealmQuery_ResolveDeclaration_Response"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=274)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RealmQuery_ResolveDeclaration_Response.iterator">
            <td><code>iterator</code></td>
            <td>
                <code>client_end:<a class='link' href='#ManifestBytesIterator'>ManifestBytesIterator</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RouteTarget  {#RouteTarget data-text="RouteTarget"}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=102)*
<p>A capability in a target component to route to the source.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteTarget.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The capability name to match (this is not the path). Supports fuzzy
matching by substring.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RouteTarget.decl_type">
            <td><code>decl_type</code></td>
            <td>
                <code><a class='link' href='#DeclType'>DeclType</a></code>
            </td>
            <td><p>Whether the capability is a <code>use</code>d by the component or <code>expose</code>d
from it.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RouteValidator_Route_Response  {#RouteValidator_Route_Response data-text="RouteValidator_Route_Response"}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=160)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteValidator_Route_Response.reports">
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteReport'>RouteReport</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RouteValidator_Validate_Response  {#RouteValidator_Validate_Response data-text="RouteValidator_Validate_Response"}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=135)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RouteValidator_Validate_Response.reports">
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteReport'>RouteReport</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StorageAdmin_DeleteAllStorageContents_Response  {#StorageAdmin_DeleteAllStorageContents_Response data-text="StorageAdmin_DeleteAllStorageContents_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=85)*

&lt;EMPTY&gt;

### StorageAdmin_DeleteComponentStorage_Response  {#StorageAdmin_DeleteComponentStorage_Response data-text="StorageAdmin_DeleteComponentStorage_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=76)*

&lt;EMPTY&gt;

### StorageAdmin_ListStorageInRealm_Response  {#StorageAdmin_ListStorageInRealm_Response data-text="StorageAdmin_ListStorageInRealm_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=62)*

&lt;EMPTY&gt;

### StorageAdmin_OpenComponentStorageById_Response  {#StorageAdmin_OpenComponentStorageById_Response data-text="StorageAdmin_OpenComponentStorageById_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=69)*

&lt;EMPTY&gt;

### StorageAdmin_OpenStorage_Response  {#StorageAdmin_OpenStorage_Response data-text="StorageAdmin_OpenStorage_Response"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=53)*

&lt;EMPTY&gt;


## **ENUMS**

### ConfigOverrideError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConfigOverrideError data-text="ConfigOverrideError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=71)*
<p>Errors that can be returned by the ConfigOverride protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConfigOverrideError.INSTANCE_NOT_FOUND">
<td><h3 id="ConfigOverrideError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="ConfigOverrideError.BAD_MONIKER">
<td><h3 id="ConfigOverrideError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="ConfigOverrideError.INSTANCE_NOT_RESOLVED">
<td><h3 id="ConfigOverrideError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>3</code></td>
            <td><p>The given moniker matches an instance, but the instance is not resolved.</p>
</td>
        </tr>
        <tr id="ConfigOverrideError.NO_CONFIG">
<td><h3 id="ConfigOverrideError.NO_CONFIG" class="add-link hide-from-toc">NO_CONFIG</h3></td>
            <td><code>4</code></td>
            <td><p>There is no structured configuration associated with this instance.</p>
</td>
        </tr>
        <tr id="ConfigOverrideError.KEY_NOT_FOUND">
<td><h3 id="ConfigOverrideError.KEY_NOT_FOUND" class="add-link hide-from-toc">KEY_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td><p>Could not find a structured configuration field with the given key.</p>
</td>
        </tr>
</table>

### ConnectToStorageAdminError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConnectToStorageAdminError data-text="ConnectToStorageAdminError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=148)*
<p>Errors that can be returned by the ConnectToStorageAdmin call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConnectToStorageAdminError.INSTANCE_NOT_FOUND">
<td><h3 id="ConnectToStorageAdminError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="ConnectToStorageAdminError.BAD_MONIKER">
<td><h3 id="ConnectToStorageAdminError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="ConnectToStorageAdminError.STORAGE_NOT_FOUND">
<td><h3 id="ConnectToStorageAdminError.STORAGE_NOT_FOUND" class="add-link hide-from-toc">STORAGE_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>The instance does not define a storage capability with the given name.</p>
</td>
        </tr>
        <tr id="ConnectToStorageAdminError.INSTANCE_NOT_RESOLVED">
<td><h3 id="ConnectToStorageAdminError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>4</code></td>
            <td><p>This operation requires the instance to be resolved.</p>
</td>
        </tr>
        <tr id="ConnectToStorageAdminError.BAD_CAPABILITY">
<td><h3 id="ConnectToStorageAdminError.BAD_CAPABILITY" class="add-link hide-from-toc">BAD_CAPABILITY</h3></td>
            <td><code>5</code></td>
            <td><p>The given storage capability could not be parsed.</p>
</td>
        </tr>
</table>

### ConstructNamespaceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConstructNamespaceError data-text="ConstructNamespaceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=136)*
<p>Errors that can be returned by the ConstructNamespace call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConstructNamespaceError.INSTANCE_NOT_FOUND">
<td><h3 id="ConstructNamespaceError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="ConstructNamespaceError.BAD_MONIKER">
<td><h3 id="ConstructNamespaceError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="ConstructNamespaceError.INSTANCE_NOT_RESOLVED">
<td><h3 id="ConstructNamespaceError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>3</code></td>
            <td><p>Namespace construction requires the instance to be resolved.</p>
</td>
        </tr>
</table>

### CreateError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CreateError data-text="CreateError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=90)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CreateError.INTERNAL">
<td><h3 id="CreateError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.INSTANCE_NOT_FOUND">
<td><h3 id="CreateError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.INSTANCE_ALREADY_EXISTS">
<td><h3 id="CreateError.INSTANCE_ALREADY_EXISTS" class="add-link hide-from-toc">INSTANCE_ALREADY_EXISTS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.BAD_MONIKER">
<td><h3 id="CreateError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.BAD_CHILD_DECL">
<td><h3 id="CreateError.BAD_CHILD_DECL" class="add-link hide-from-toc">BAD_CHILD_DECL</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.COLLECTION_NOT_FOUND">
<td><h3 id="CreateError.COLLECTION_NOT_FOUND" class="add-link hide-from-toc">COLLECTION_NOT_FOUND</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.BAD_DYNAMIC_OFFER">
<td><h3 id="CreateError.BAD_DYNAMIC_OFFER" class="add-link hide-from-toc">BAD_DYNAMIC_OFFER</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.DYNAMIC_OFFERS_FORBIDDEN">
<td><h3 id="CreateError.DYNAMIC_OFFERS_FORBIDDEN" class="add-link hide-from-toc">DYNAMIC_OFFERS_FORBIDDEN</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="CreateError.EAGER_STARTUP_FORBIDDEN">
<td><h3 id="CreateError.EAGER_STARTUP_FORBIDDEN" class="add-link hide-from-toc">EAGER_STARTUP_FORBIDDEN</h3></td>
            <td><code>9</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 19</span></div>
</td>
        </tr>
        <tr id="CreateError.NUMBERED_HANDLES_FORBIDDEN">
<td><h3 id="CreateError.NUMBERED_HANDLES_FORBIDDEN" class="add-link hide-from-toc">NUMBERED_HANDLES_FORBIDDEN</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
</table>

### DeclType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeclType data-text="DeclType"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=15)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeclType.USE">
<td><h3 id="DeclType.USE" class="add-link hide-from-toc">USE</h3></td>
            <td><code>1</code></td>
            <td><p>The capability comes from a <code>use</code> declaration in the component's manifest.
It will be available in the namespace of the component instance.</p>
</td>
        </tr>
        <tr id="DeclType.EXPOSE">
<td><h3 id="DeclType.EXPOSE" class="add-link hide-from-toc">EXPOSE</h3></td>
            <td><code>2</code></td>
            <td><p>The capability comes from an <code>expose</code> declaration in the component's manifest.</p>
</td>
        </tr>
        <tr id="DeclType.ANY">
<td><h3 id="DeclType.ANY" class="add-link hide-from-toc">ANY</h3></td>
            <td><code>3</code></td>
            <td><p>A capability that could be either a <code>use</code> or <code>expose</code> declaration. Used
in inputs only, for fuzzy matching.</p>
</td>
        </tr>
</table>

### DeletionError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeletionError data-text="DeletionError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=30)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeletionError.CONNECTION">
<td><h3 id="DeletionError.CONNECTION" class="add-link hide-from-toc">CONNECTION</h3></td>
            <td><code>1</code></td>
            <td><p>There was an error sending a request to the storage provider.</p>
</td>
        </tr>
        <tr id="DeletionError.PROTOCOL">
<td><h3 id="DeletionError.PROTOCOL" class="add-link hide-from-toc">PROTOCOL</h3></td>
            <td><code>2</code></td>
            <td><p>The storage provider returned an error in response to a protocol
request.</p>
</td>
        </tr>
        <tr id="DeletionError.NONE_AVAILABLE">
<td><h3 id="DeletionError.NONE_AVAILABLE" class="add-link hide-from-toc">NONE_AVAILABLE</h3></td>
            <td><code>3</code></td>
            <td><p>There was no storage available for deletion.</p>
</td>
        </tr>
        <tr id="DeletionError.UNSUPPORTED">
<td><h3 id="DeletionError.UNSUPPORTED" class="add-link hide-from-toc">UNSUPPORTED</h3></td>
            <td><code>4</code></td>
            <td><p>This call is not supported.</p>
</td>
        </tr>
</table>

### DestroyError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DestroyError data-text="DestroyError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=62)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DestroyError.INTERNAL">
<td><h3 id="DestroyError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DestroyError.INSTANCE_NOT_FOUND">
<td><h3 id="DestroyError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DestroyError.BAD_MONIKER">
<td><h3 id="DestroyError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="DestroyError.BAD_CHILD_REF">
<td><h3 id="DestroyError.BAD_CHILD_REF" class="add-link hide-from-toc">BAD_CHILD_REF</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="DestroyError.INSTANCE_NOT_RESOLVED">
<td><h3 id="DestroyError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>5</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>
</td>
        </tr>
</table>

### GetAllInstancesError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetAllInstancesError data-text="GetAllInstancesError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=89)*
<p>Errors that can be returned by the GetAllInstances call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetAllInstancesError.INSTANCE_NOT_FOUND">
<td><h3 id="GetAllInstancesError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find the scope root instance.</p>
</td>
        </tr>
</table>

### GetDeclarationError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetDeclarationError data-text="GetDeclarationError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=32)*
<p>Errors that can be returned by the GetManifest call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetDeclarationError.INSTANCE_NOT_FOUND">
<td><h3 id="GetDeclarationError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="GetDeclarationError.BAD_MONIKER">
<td><h3 id="GetDeclarationError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="GetDeclarationError.INSTANCE_NOT_RESOLVED">
<td><h3 id="GetDeclarationError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>3</code></td>
            <td><p>The component manifest is only available when the instance is resolved.</p>
</td>
        </tr>
        <tr id="GetDeclarationError.ENCODE_FAILED">
<td><h3 id="GetDeclarationError.ENCODE_FAILED" class="add-link hide-from-toc">ENCODE_FAILED</h3></td>
            <td><code>4</code></td>
            <td><p>The component manifest could not be encoded into its persistable format.</p>
</td>
        </tr>
        <tr id="GetDeclarationError.BAD_CHILD_LOCATION">
<td><h3 id="GetDeclarationError.BAD_CHILD_LOCATION" class="add-link hide-from-toc">BAD_CHILD_LOCATION</h3></td>
            <td><code>5</code></td>
            <td><p>The specified collection was not found in the specified component.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="GetDeclarationError.BAD_URL">
<td><h3 id="GetDeclarationError.BAD_URL" class="add-link hide-from-toc">BAD_URL</h3></td>
            <td><code>6</code></td>
            <td><p>The specified URL could not be parsed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
</table>

### GetInstanceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetInstanceError data-text="GetInstanceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=23)*
<p>Errors that can be returned by the GetInstance call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetInstanceError.INSTANCE_NOT_FOUND">
<td><h3 id="GetInstanceError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="GetInstanceError.BAD_MONIKER">
<td><h3 id="GetInstanceError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
</table>

### GetStructuredConfigError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GetStructuredConfigError data-text="GetStructuredConfigError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=55)*
<p>Errors that can be returned by the GetStructuredConfig call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GetStructuredConfigError.INSTANCE_NOT_FOUND">
<td><h3 id="GetStructuredConfigError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="GetStructuredConfigError.BAD_MONIKER">
<td><h3 id="GetStructuredConfigError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="GetStructuredConfigError.INSTANCE_NOT_RESOLVED">
<td><h3 id="GetStructuredConfigError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>3</code></td>
            <td><p>The component manifest is only available when the instance is resolved.</p>
</td>
        </tr>
        <tr id="GetStructuredConfigError.NO_CONFIG">
<td><h3 id="GetStructuredConfigError.NO_CONFIG" class="add-link hide-from-toc">NO_CONFIG</h3></td>
            <td><code>4</code></td>
            <td><p>There is no structured configuration associated with this instance.</p>
</td>
        </tr>
</table>

### OpenDirType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OpenDirType data-text="OpenDirType"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=209)*
<p>The directories of an instance that can be opened by component manager.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OpenDirType.OUTGOING_DIR">
<td><h3 id="OpenDirType.OUTGOING_DIR" class="add-link hide-from-toc">OUTGOING_DIR</h3></td>
            <td><code>1</code></td>
            <td><p>Served by the component's program. Rights unknown.</p>
</td>
        </tr>
        <tr id="OpenDirType.RUNTIME_DIR">
<td><h3 id="OpenDirType.RUNTIME_DIR" class="add-link hide-from-toc">RUNTIME_DIR</h3></td>
            <td><code>2</code></td>
            <td><p>Served by the component's runner. Rights unknown.</p>
</td>
        </tr>
        <tr id="OpenDirType.PACKAGE_DIR">
<td><h3 id="OpenDirType.PACKAGE_DIR" class="add-link hide-from-toc">PACKAGE_DIR</h3></td>
            <td><code>3</code></td>
            <td><p>Served by the component's resolver. Rights unknown.</p>
</td>
        </tr>
        <tr id="OpenDirType.EXPOSED_DIR">
<td><h3 id="OpenDirType.EXPOSED_DIR" class="add-link hide-from-toc">EXPOSED_DIR</h3></td>
            <td><code>4</code></td>
            <td><p>Served by component manager. Directory has RW rights.</p>
</td>
        </tr>
        <tr id="OpenDirType.NAMESPACE_DIR">
<td><h3 id="OpenDirType.NAMESPACE_DIR" class="add-link hide-from-toc">NAMESPACE_DIR</h3></td>
            <td><code>5</code></td>
            <td><p>Served by component manager. Directory has RW rights.</p>
</td>
        </tr>
</table>

### OpenError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OpenError data-text="OpenError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=95)*
<p>Errors that can be returned by the OpenDirectory call.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OpenError.INSTANCE_NOT_FOUND">
<td><h3 id="OpenError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="OpenError.BAD_MONIKER">
<td><h3 id="OpenError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
        <tr id="OpenError.INSTANCE_NOT_RESOLVED">
<td><h3 id="OpenError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>3</code></td>
            <td><p>The requested directory is available when the instance is resolved.</p>
</td>
        </tr>
        <tr id="OpenError.INSTANCE_NOT_RUNNING">
<td><h3 id="OpenError.INSTANCE_NOT_RUNNING" class="add-link hide-from-toc">INSTANCE_NOT_RUNNING</h3></td>
            <td><code>4</code></td>
            <td><p>The requested directory is available when the instance is running.</p>
<p>Deprecation: the platform will stop emitting this error from version 19.
The component will always be started if not already.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 19</span></div>
</td>
        </tr>
        <tr id="OpenError.FIDL_ERROR">
<td><h3 id="OpenError.FIDL_ERROR" class="add-link hide-from-toc">FIDL_ERROR</h3></td>
            <td><code>5</code></td>
            <td><p>Component manager's open request on the directory returned a FIDL error.</p>
</td>
        </tr>
        <tr id="OpenError.NO_SUCH_DIR">
<td><h3 id="OpenError.NO_SUCH_DIR" class="add-link hide-from-toc">NO_SUCH_DIR</h3></td>
            <td><code>6</code></td>
            <td><p>The instance does not have a directory of this type.</p>
</td>
        </tr>
        <tr id="OpenError.BAD_DIR_TYPE">
<td><h3 id="OpenError.BAD_DIR_TYPE" class="add-link hide-from-toc">BAD_DIR_TYPE</h3></td>
            <td><code>7</code></td>
            <td><p>The given directory type could not be parsed.</p>
</td>
        </tr>
        <tr id="OpenError.BAD_PATH">
<td><h3 id="OpenError.BAD_PATH" class="add-link hide-from-toc">BAD_PATH</h3></td>
            <td><code>8</code></td>
            <td><p>The given path could not be parsed by component manager.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 25</span></div>
</td>
        </tr>
        <tr id="OpenError.INSTANCE_FAILED_TO_START">
<td><h3 id="OpenError.INSTANCE_FAILED_TO_START" class="add-link hide-from-toc">INSTANCE_FAILED_TO_START</h3></td>
            <td><code>9</code></td>
            <td><p>Serving the requested directory requires starting the instance, but the
instance failed to start.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 25</span>  <span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="OpenError.INSTANCE_DESTROYED">
<td><h3 id="OpenError.INSTANCE_DESTROYED" class="add-link hide-from-toc">INSTANCE_DESTROYED</h3></td>
            <td><code>10</code></td>
            <td><p>Instance matching moniker was destroyed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>
</td>
        </tr>
</table>

### RealmQueryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RealmQueryError data-text="RealmQueryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=381)*
<p>Errors that can be returned by the RealmQuery API.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RealmQueryError.INSTANCE_NOT_FOUND">
<td><h3 id="RealmQueryError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>1</code></td>
            <td><p>Could not find an instance matching the given moniker.</p>
</td>
        </tr>
        <tr id="RealmQueryError.BAD_MONIKER">
<td><h3 id="RealmQueryError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>2</code></td>
            <td><p>The given moniker could not be parsed.</p>
</td>
        </tr>
</table>

### ResolveError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResolveError data-text="ResolveError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=12)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ResolveError.INTERNAL">
<td><h3 id="ResolveError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ResolveError.INSTANCE_NOT_FOUND">
<td><h3 id="ResolveError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ResolveError.BAD_MONIKER">
<td><h3 id="ResolveError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ResolveError.PACKAGE_NOT_FOUND">
<td><h3 id="ResolveError.PACKAGE_NOT_FOUND" class="add-link hide-from-toc">PACKAGE_NOT_FOUND</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ResolveError.MANIFEST_NOT_FOUND">
<td><h3 id="ResolveError.MANIFEST_NOT_FOUND" class="add-link hide-from-toc">MANIFEST_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ResolveError.POLICY_ERROR">
<td><h3 id="ResolveError.POLICY_ERROR" class="add-link hide-from-toc">POLICY_ERROR</h3></td>
            <td><code>6</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
</table>

### RouteOutcome [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouteOutcome data-text="RouteOutcome"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=62)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RouteOutcome.SUCCESS">
<td><h3 id="RouteOutcome.SUCCESS" class="add-link hide-from-toc">SUCCESS</h3></td>
            <td><code>1</code></td>
            <td><p>Routing succeeded and returned a capability.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="RouteOutcome.VOID">
<td><h3 id="RouteOutcome.VOID" class="add-link hide-from-toc">VOID</h3></td>
            <td><code>2</code></td>
            <td><p>Routing terminated in a <code>void</code> source. This is a form of success but it's exposed as
its own state so tooling can report it.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="RouteOutcome.FAILED">
<td><h3 id="RouteOutcome.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>3</code></td>
            <td><p>Routing failed. This will be the state iff <code>RouteReport.error</code> is set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
</table>

### RouteValidatorError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RouteValidatorError data-text="RouteValidatorError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=113)*
<p>Errors for RouteValidator</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RouteValidatorError.INTERNAL">
<td><h3 id="RouteValidatorError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>An unexpected error occurred.</p>
</td>
        </tr>
        <tr id="RouteValidatorError.INVALID_ARGUMENTS">
<td><h3 id="RouteValidatorError.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>2</code></td>
            <td><p>At least one argument had an invalid format.</p>
</td>
        </tr>
        <tr id="RouteValidatorError.INSTANCE_NOT_FOUND">
<td><h3 id="RouteValidatorError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>The component instance was not found.</p>
</td>
        </tr>
        <tr id="RouteValidatorError.INSTANCE_NOT_RESOLVED">
<td><h3 id="RouteValidatorError.INSTANCE_NOT_RESOLVED" class="add-link hide-from-toc">INSTANCE_NOT_RESOLVED</h3></td>
            <td><code>4</code></td>
            <td><p>The component instance was not resolved.</p>
</td>
        </tr>
</table>

### StartError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StartError data-text="StartError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=30)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StartError.INTERNAL">
<td><h3 id="StartError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StartError.INSTANCE_NOT_FOUND">
<td><h3 id="StartError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="StartError.BAD_MONIKER">
<td><h3 id="StartError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="StartError.PACKAGE_NOT_FOUND">
<td><h3 id="StartError.PACKAGE_NOT_FOUND" class="add-link hide-from-toc">PACKAGE_NOT_FOUND</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="StartError.MANIFEST_NOT_FOUND">
<td><h3 id="StartError.MANIFEST_NOT_FOUND" class="add-link hide-from-toc">MANIFEST_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="StartError.POLICY_ERROR">
<td><h3 id="StartError.POLICY_ERROR" class="add-link hide-from-toc">POLICY_ERROR</h3></td>
            <td><code>6</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="StartError.INVALID_ARGUMENTS">
<td><h3 id="StartError.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>7</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### StatusError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StatusError data-text="StatusError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=14)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StatusError.PROVIDER">
<td><h3 id="StatusError.PROVIDER" class="add-link hide-from-toc">PROVIDER</h3></td>
            <td><code>1</code></td>
            <td><p>The storage provider returned an error to a request or the connection
to the provider unexpectedly closed.</p>
</td>
        </tr>
        <tr id="StatusError.RESPONSE_INVALID">
<td><h3 id="StatusError.RESPONSE_INVALID" class="add-link hide-from-toc">RESPONSE_INVALID</h3></td>
            <td><code>2</code></td>
            <td><p>Information returned by the storage provider appears to be invalid.</p>
</td>
        </tr>
        <tr id="StatusError.STATUS_UNKNOWN">
<td><h3 id="StatusError.STATUS_UNKNOWN" class="add-link hide-from-toc">STATUS_UNKNOWN</h3></td>
            <td><code>3</code></td>
            <td><p>A call to the storage provider succeeded, but it returned unexpectedly
empty data.</p>
</td>
        </tr>
        <tr id="StatusError.UNSUPPORTED">
<td><h3 id="StatusError.UNSUPPORTED" class="add-link hide-from-toc">UNSUPPORTED</h3></td>
            <td><code>4</code></td>
            <td><p>This call is not supported.</p>
</td>
        </tr>
</table>

### StopError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StopError data-text="StopError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=51)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StopError.INTERNAL">
<td><h3 id="StopError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StopError.INSTANCE_NOT_FOUND">
<td><h3 id="StopError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="StopError.BAD_MONIKER">
<td><h3 id="StopError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### UnresolveError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UnresolveError data-text="UnresolveError"}
Type: <code>uint32</code>

*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=79)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UnresolveError.INTERNAL">
<td><h3 id="UnresolveError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="UnresolveError.INSTANCE_NOT_FOUND">
<td><h3 id="UnresolveError.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="UnresolveError.BAD_MONIKER">
<td><h3 id="UnresolveError.BAD_MONIKER" class="add-link hide-from-toc">BAD_MONIKER</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ComponentCrashInfo  {#ComponentCrashInfo data-text="ComponentCrashInfo"}


*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=12)*
<p>Information stored when a thread crashes.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentCrashInfo.url">
<td><h3 id="ComponentCrashInfo.url" class="add-link hide-from-toc">1</h3></td>
            <td><code>url</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td></td>
        </tr>
        <tr id="ComponentCrashInfo.moniker">
<td><h3 id="ComponentCrashInfo.moniker" class="add-link hide-from-toc">2</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td></td>
        </tr>
</table>

### DictionaryEntry  {#DictionaryEntry data-text="DictionaryEntry"}


*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=93)*
<p>Metadata about a dictionary entry.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryEntry.name">
<td><h3 id="DictionaryEntry.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name (key) of the capability in this dictionary.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### ExecutionInfo  {#ExecutionInfo data-text="ExecutionInfo"}


*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=202)*
<p>Information about the execution state of a component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ExecutionInfo.start_reason">
<td><h3 id="ExecutionInfo.start_reason" class="add-link hide-from-toc">1</h3></td>
            <td><code>start_reason</code></td>
            <td>
                <code>string:5000</code>
            </td>
            <td><p>The human-readable explanation for why this instance was started.</p>
</td>
        </tr>
</table>

### Instance  {#Instance data-text="Instance"}


*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=171)*
<p>Describes a component instance under a realm.</p>
<p>Note: This structure is expected to fit in a single Zircon channel message.
Do not add fields that have the potential to violate that constraint.
Prefer to create dedicated methods and iterators instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Instance.moniker">
<td><h3 id="Instance.moniker" class="add-link hide-from-toc">1</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>The path to this instance relative to the scope root.</p>
</td>
        </tr>
        <tr id="Instance.url">
<td><h3 id="Instance.url" class="add-link hide-from-toc">2</h3></td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The URL of the component manifest for this instance.</p>
</td>
        </tr>
        <tr id="Instance.instance_id">
<td><h3 id="Instance.instance_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>instance_id</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>The stable identifier for this instance, if one exists.</p>
</td>
        </tr>
        <tr id="Instance.resolved_info">
<td><h3 id="Instance.resolved_info" class="add-link hide-from-toc">4</h3></td>
            <td><code>resolved_info</code></td>
            <td>
                <code><a class='link' href='#ResolvedInfo'>ResolvedInfo</a></code>
            </td>
            <td><p>Information about the resolved state of a component instance.
If the component is not resolved, this field is not set.</p>
</td>
        </tr>
        <tr id="Instance.environment">
<td><h3 id="Instance.environment" class="add-link hide-from-toc">5</h3></td>
            <td><code>environment</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>The component's environment name as defined by its parent.</p>
</td>
        </tr>
</table>

### ResolvedInfo  {#ResolvedInfo data-text="ResolvedInfo"}


*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=191)*
<p>Information about the resolved state of a component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ResolvedInfo.resolved_url">
<td><h3 id="ResolvedInfo.resolved_url" class="add-link hide-from-toc">1</h3></td>
            <td><code>resolved_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The resolved URL of this instance.</p>
</td>
        </tr>
        <tr id="ResolvedInfo.execution_info">
<td><h3 id="ResolvedInfo.execution_info" class="add-link hide-from-toc">2</h3></td>
            <td><code>execution_info</code></td>
            <td>
                <code><a class='link' href='#ExecutionInfo'>ExecutionInfo</a></code>
            </td>
            <td><p>Information about the execution state of a component instance.
If the component is not running, this field is not set.</p>
</td>
        </tr>
</table>

### RouteError  {#RouteError data-text="RouteError"}


*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=10)*
<p>Routing error for a particular capability.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteError.summary">
<td><h3 id="RouteError.summary" class="add-link hide-from-toc">1</h3></td>
            <td><code>summary</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A human-readable explanation of the routing error.</p>
</td>
        </tr>
</table>

### RouteReport  {#RouteReport data-text="RouteReport"}


*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=29)*
<p>Routing result for a particular capability.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteReport.capability">
<td><h3 id="RouteReport.capability" class="add-link hide-from-toc">1</h3></td>
            <td><code>capability</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The capability whose routing was attempted.</p>
</td>
        </tr>
        <tr id="RouteReport.decl_type">
<td><h3 id="RouteReport.decl_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>decl_type</code></td>
            <td>
                <code><a class='link' href='#DeclType'>DeclType</a></code>
            </td>
            <td><p>Type of capability declaration</p>
</td>
        </tr>
        <tr id="RouteReport.error">
<td><h3 id="RouteReport.error" class="add-link hide-from-toc">3</h3></td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#RouteError'>RouteError</a></code>
            </td>
            <td><p>Describes the error that occurred from routing this capability.
This field is not present if routing succeeded.</p>
</td>
        </tr>
        <tr id="RouteReport.source_moniker">
<td><h3 id="RouteReport.source_moniker" class="add-link hide-from-toc">4</h3></td>
            <td><code>source_moniker</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The moniker of the source component.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="RouteReport.service_instances">
<td><h3 id="RouteReport.service_instances" class="add-link hide-from-toc">5</h3></td>
            <td><code>service_instances</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ServiceInstance'>ServiceInstance</a>&gt;</code>
            </td>
            <td><p>Metadata about the instances in a service. Populated only for aggregated services.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="RouteReport.availability">
<td><h3 id="RouteReport.availability" class="add-link hide-from-toc">6</h3></td>
            <td><code>availability</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Availability'>Availability</a></code>
            </td>
            <td><p>The requested level of availability of the capability.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RouteReport.outcome">
<td><h3 id="RouteReport.outcome" class="add-link hide-from-toc">7</h3></td>
            <td><code>outcome</code></td>
            <td>
                <code><a class='link' href='#RouteOutcome'>RouteOutcome</a></code>
            </td>
            <td><p>The overall outcome of routing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="RouteReport.dictionary_entries">
<td><h3 id="RouteReport.dictionary_entries" class="add-link hide-from-toc">8</h3></td>
            <td><code>dictionary_entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryEntry'>DictionaryEntry</a>&gt;</code>
            </td>
            <td><p>Metadata about the entries in a dictionary. Populated only for dictionaries.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### ServiceInstance  {#ServiceInstance data-text="ServiceInstance"}


*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=79)*
<p>Metadata about a service instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ServiceInstance.instance_name">
<td><h3 id="ServiceInstance.instance_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>instance_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the service instance in this service directory.</p>
</td>
        </tr>
        <tr id="ServiceInstance.child_name">
<td><h3 id="ServiceInstance.child_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>child_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the component that serves the service instance,
including the collection name if the component is a child.</p>
</td>
        </tr>
        <tr id="ServiceInstance.child_instance_name">
<td><h3 id="ServiceInstance.child_instance_name" class="add-link hide-from-toc">3</h3></td>
            <td><code>child_instance_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the service instance as exposed by the child.</p>
</td>
        </tr>
</table>

### StorageStatus  {#StorageStatus data-text="StorageStatus"}


*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=112)*
<p>Metadata about status of the storage</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageStatus.total_size">
<td><h3 id="StorageStatus.total_size" class="add-link hide-from-toc">1</h3></td>
            <td><code>total_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageStatus.used_size">
<td><h3 id="StorageStatus.used_size" class="add-link hide-from-toc">2</h3></td>
            <td><code>used_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ChildLocation [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ChildLocation data-text="ChildLocation"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=223)*
<p>Locations from which a child could be resolved under a given parent.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ChildLocation.collection">
<td><h3 id="ChildLocation.collection" class="add-link hide-from-toc">1</h3></td>
            <td><code>collection</code></td>
            <td>
                <code>string:255</code>
            </td>
            <td></td>
        </tr>
</table>

### ConfigOverride_SetStructuredConfig_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConfigOverride_SetStructuredConfig_Result data-text="ConfigOverride_SetStructuredConfig_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=349)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConfigOverride_SetStructuredConfig_Result.response">
<td><h3 id="ConfigOverride_SetStructuredConfig_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConfigOverride_SetStructuredConfig_Response'>ConfigOverride_SetStructuredConfig_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConfigOverride_SetStructuredConfig_Result.err">
<td><h3 id="ConfigOverride_SetStructuredConfig_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConfigOverrideError'>ConfigOverrideError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConfigOverride_SetStructuredConfig_Result.framework_err">
<td><h3 id="ConfigOverride_SetStructuredConfig_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ConfigOverride_UnsetStructuredConfig_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConfigOverride_UnsetStructuredConfig_Result data-text="ConfigOverride_UnsetStructuredConfig_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=360)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConfigOverride_UnsetStructuredConfig_Result.response">
<td><h3 id="ConfigOverride_UnsetStructuredConfig_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConfigOverride_UnsetStructuredConfig_Response'>ConfigOverride_UnsetStructuredConfig_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConfigOverride_UnsetStructuredConfig_Result.err">
<td><h3 id="ConfigOverride_UnsetStructuredConfig_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConfigOverrideError'>ConfigOverrideError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConfigOverride_UnsetStructuredConfig_Result.framework_err">
<td><h3 id="ConfigOverride_UnsetStructuredConfig_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### CrashIntrospect_FindComponentByThreadKoid_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#CrashIntrospect_FindComponentByThreadKoid_Result data-text="CrashIntrospect_FindComponentByThreadKoid_Result"}
*Defined in [fuchsia.sys2/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/crash_introspect.fidl;l=32)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="CrashIntrospect_FindComponentByThreadKoid_Result.response">
<td><h3 id="CrashIntrospect_FindComponentByThreadKoid_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CrashIntrospect_FindComponentByThreadKoid_Response'>CrashIntrospect_FindComponentByThreadKoid_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="CrashIntrospect_FindComponentByThreadKoid_Result.err">
<td><h3 id="CrashIntrospect_FindComponentByThreadKoid_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_CreateInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_CreateInstance_Result data-text="LifecycleController_CreateInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=177)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_CreateInstance_Result.response">
<td><h3 id="LifecycleController_CreateInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_CreateInstance_Response'>LifecycleController_CreateInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_CreateInstance_Result.err">
<td><h3 id="LifecycleController_CreateInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CreateError'>CreateError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_DestroyInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_DestroyInstance_Result data-text="LifecycleController_DestroyInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=187)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_DestroyInstance_Result.response">
<td><h3 id="LifecycleController_DestroyInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_DestroyInstance_Response'>LifecycleController_DestroyInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_DestroyInstance_Result.err">
<td><h3 id="LifecycleController_DestroyInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DestroyError'>DestroyError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_ResolveInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_ResolveInstance_Result data-text="LifecycleController_ResolveInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=156)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_ResolveInstance_Result.response">
<td><h3 id="LifecycleController_ResolveInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_ResolveInstance_Response'>LifecycleController_ResolveInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_ResolveInstance_Result.err">
<td><h3 id="LifecycleController_ResolveInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ResolveError'>ResolveError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_StartInstanceWithArgs_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_StartInstanceWithArgs_Result data-text="LifecycleController_StartInstanceWithArgs_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=138)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_StartInstanceWithArgs_Result.response">
<td><h3 id="LifecycleController_StartInstanceWithArgs_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StartInstanceWithArgs_Response'>LifecycleController_StartInstanceWithArgs_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_StartInstanceWithArgs_Result.err">
<td><h3 id="LifecycleController_StartInstanceWithArgs_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StartError'>StartError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_StartInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_StartInstance_Result data-text="LifecycleController_StartInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=131)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_StartInstance_Result.response">
<td><h3 id="LifecycleController_StartInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StartInstance_Response'>LifecycleController_StartInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_StartInstance_Result.err">
<td><h3 id="LifecycleController_StartInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StartError'>StartError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_StopInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_StopInstance_Result data-text="LifecycleController_StopInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=147)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_StopInstance_Result.response">
<td><h3 id="LifecycleController_StopInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_StopInstance_Response'>LifecycleController_StopInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_StopInstance_Result.err">
<td><h3 id="LifecycleController_StopInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StopError'>StopError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### LifecycleController_UnresolveInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#LifecycleController_UnresolveInstance_Result data-text="LifecycleController_UnresolveInstance_Result"}
*Defined in [fuchsia.sys2/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/lifecycle_controller.fidl;l=165)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleController_UnresolveInstance_Result.response">
<td><h3 id="LifecycleController_UnresolveInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LifecycleController_UnresolveInstance_Response'>LifecycleController_UnresolveInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="LifecycleController_UnresolveInstance_Result.err">
<td><h3 id="LifecycleController_UnresolveInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#UnresolveError'>UnresolveError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_ConnectToStorageAdmin_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmQuery_ConnectToStorageAdmin_Result data-text="RealmQuery_ConnectToStorageAdmin_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=320)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_ConnectToStorageAdmin_Result.response">
<td><h3 id="RealmQuery_ConnectToStorageAdmin_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ConnectToStorageAdmin_Response'>RealmQuery_ConnectToStorageAdmin_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_ConnectToStorageAdmin_Result.err">
<td><h3 id="RealmQuery_ConnectToStorageAdmin_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConnectToStorageAdminError'>ConnectToStorageAdminError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_ConstructNamespace_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_ConstructNamespace_Result data-text="RealmQuery_ConstructNamespace_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=301)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_ConstructNamespace_Result.response">
<td><h3 id="RealmQuery_ConstructNamespace_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ConstructNamespace_Response'>RealmQuery_ConstructNamespace_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_ConstructNamespace_Result.err">
<td><h3 id="RealmQuery_ConstructNamespace_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ConstructNamespaceError'>ConstructNamespaceError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_GetAllInstances_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetAllInstances_Result data-text="RealmQuery_GetAllInstances_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=290)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_GetAllInstances_Result.response">
<td><h3 id="RealmQuery_GetAllInstances_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetAllInstances_Response'>RealmQuery_GetAllInstances_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_GetAllInstances_Result.err">
<td><h3 id="RealmQuery_GetAllInstances_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetAllInstancesError'>GetAllInstancesError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_GetInstance_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmQuery_GetInstance_Result data-text="RealmQuery_GetInstance_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=236)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_GetInstance_Result.response">
<td><h3 id="RealmQuery_GetInstance_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetInstance_Response'>RealmQuery_GetInstance_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_GetInstance_Result.err">
<td><h3 id="RealmQuery_GetInstance_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetInstanceError'>GetInstanceError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_GetManifest_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetManifest_Result data-text="RealmQuery_GetManifest_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=258)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_GetManifest_Result.response">
<td><h3 id="RealmQuery_GetManifest_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetManifest_Response'>RealmQuery_GetManifest_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_GetManifest_Result.err">
<td><h3 id="RealmQuery_GetManifest_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetDeclarationError'>GetDeclarationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_GetResolvedDeclaration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_GetResolvedDeclaration_Result data-text="RealmQuery_GetResolvedDeclaration_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=249)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_GetResolvedDeclaration_Result.response">
<td><h3 id="RealmQuery_GetResolvedDeclaration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetResolvedDeclaration_Response'>RealmQuery_GetResolvedDeclaration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_GetResolvedDeclaration_Result.err">
<td><h3 id="RealmQuery_GetResolvedDeclaration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetDeclarationError'>GetDeclarationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_GetStructuredConfig_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmQuery_GetStructuredConfig_Result data-text="RealmQuery_GetStructuredConfig_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=282)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_GetStructuredConfig_Result.response">
<td><h3 id="RealmQuery_GetStructuredConfig_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_GetStructuredConfig_Response'>RealmQuery_GetStructuredConfig_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_GetStructuredConfig_Result.err">
<td><h3 id="RealmQuery_GetStructuredConfig_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetStructuredConfigError'>GetStructuredConfigError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_OpenDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmQuery_OpenDirectory_Result data-text="RealmQuery_OpenDirectory_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=312)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_OpenDirectory_Result.response">
<td><h3 id="RealmQuery_OpenDirectory_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_OpenDirectory_Response'>RealmQuery_OpenDirectory_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_OpenDirectory_Result.err">
<td><h3 id="RealmQuery_OpenDirectory_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OpenError'>OpenError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_Open_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmQuery_Open_Result data-text="RealmQuery_Open_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=333)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_Open_Result.response">
<td><h3 id="RealmQuery_Open_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_Open_Response'>RealmQuery_Open_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_Open_Result.err">
<td><h3 id="RealmQuery_Open_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#OpenError'>OpenError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RealmQuery_ResolveDeclaration_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmQuery_ResolveDeclaration_Result data-text="RealmQuery_ResolveDeclaration_Result"}
*Defined in [fuchsia.sys2/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=274)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmQuery_ResolveDeclaration_Result.response">
<td><h3 id="RealmQuery_ResolveDeclaration_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmQuery_ResolveDeclaration_Response'>RealmQuery_ResolveDeclaration_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RealmQuery_ResolveDeclaration_Result.err">
<td><h3 id="RealmQuery_ResolveDeclaration_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetDeclarationError'>GetDeclarationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RouteValidator_Route_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RouteValidator_Route_Result data-text="RouteValidator_Route_Result"}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=160)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteValidator_Route_Result.response">
<td><h3 id="RouteValidator_Route_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouteValidator_Route_Response'>RouteValidator_Route_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RouteValidator_Route_Result.err">
<td><h3 id="RouteValidator_Route_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RouteValidatorError'>RouteValidatorError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### RouteValidator_Validate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RouteValidator_Validate_Result data-text="RouteValidator_Validate_Result"}
*Defined in [fuchsia.sys2/route_validator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/route_validator.fidl;l=135)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RouteValidator_Validate_Result.response">
<td><h3 id="RouteValidator_Validate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RouteValidator_Validate_Response'>RouteValidator_Validate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RouteValidator_Validate_Result.err">
<td><h3 id="RouteValidator_Validate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_DeleteAllStorageContents_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_DeleteAllStorageContents_Result data-text="StorageAdmin_DeleteAllStorageContents_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_DeleteAllStorageContents_Result.response">
<td><h3 id="StorageAdmin_DeleteAllStorageContents_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteAllStorageContents_Response'>StorageAdmin_DeleteAllStorageContents_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_DeleteAllStorageContents_Result.err">
<td><h3 id="StorageAdmin_DeleteAllStorageContents_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DeletionError'>DeletionError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_DeleteComponentStorage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_DeleteComponentStorage_Result data-text="StorageAdmin_DeleteComponentStorage_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=76)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_DeleteComponentStorage_Result.response">
<td><h3 id="StorageAdmin_DeleteComponentStorage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_DeleteComponentStorage_Response'>StorageAdmin_DeleteComponentStorage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_DeleteComponentStorage_Result.err">
<td><h3 id="StorageAdmin_DeleteComponentStorage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_GetStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_GetStatus_Result data-text="StorageAdmin_GetStatus_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_GetStatus_Result.response">
<td><h3 id="StorageAdmin_GetStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageStatus'>StorageStatus</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_GetStatus_Result.err">
<td><h3 id="StorageAdmin_GetStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#StatusError'>StatusError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_ListStorageInRealm_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_ListStorageInRealm_Result data-text="StorageAdmin_ListStorageInRealm_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_ListStorageInRealm_Result.response">
<td><h3 id="StorageAdmin_ListStorageInRealm_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_ListStorageInRealm_Response'>StorageAdmin_ListStorageInRealm_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_ListStorageInRealm_Result.err">
<td><h3 id="StorageAdmin_ListStorageInRealm_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_OpenComponentStorageById_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_OpenComponentStorageById_Result data-text="StorageAdmin_OpenComponentStorageById_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_OpenComponentStorageById_Result.response">
<td><h3 id="StorageAdmin_OpenComponentStorageById_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenComponentStorageById_Response'>StorageAdmin_OpenComponentStorageById_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_OpenComponentStorageById_Result.err">
<td><h3 id="StorageAdmin_OpenComponentStorageById_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StorageAdmin_OpenStorage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StorageAdmin_OpenStorage_Result data-text="StorageAdmin_OpenStorage_Result"}
*Defined in [fuchsia.sys2/storage_admin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=53)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StorageAdmin_OpenStorage_Result.response">
<td><h3 id="StorageAdmin_OpenStorage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StorageAdmin_OpenStorage_Response'>StorageAdmin_OpenStorage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StorageAdmin_OpenStorage_Result.err">
<td><h3 id="StorageAdmin_OpenStorage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_INSTANCE_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=15">MAX_INSTANCE_ID_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of an instance ID.
An instance ID is a 256-bit identifier, which when encoded
in hex notation is 64 characters long.</p>
</td>
        </tr>
        <tr id="MAX_START_REASON">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/realm.fidl;l=20">MAX_START_REASON</a></td>
                <td>
                    <code>5000</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of the human-readable start reason.
This accounts for StartReason::AccessCapability which can have a length of
MAX_MONIKER_LENGTH + MAX_NAME_LENGTH + 26 (4222 characters).</p>
</td>
        </tr>
        <tr id="MAX_STORAGE_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys2/storage_admin.fidl;l=12">MAX_STORAGE_ID_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a storage instance ID.
A storage instance ID is a 256-bit UUID, which when encoded
in hex notation is 64 characters long.</p>
</td>
        </tr>
</table>
