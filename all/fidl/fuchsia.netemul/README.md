<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.netemul



## **PROTOCOLS**

## ManagedRealm {#ManagedRealm}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=153)*

<p><code>ManagedRealm</code> is a netemul-managed realm.</p>
<p>A <code>ManagedRealm</code> is hermetic with respect to capabilities except for</p>
<ul>
<li>netemul-provided capabilities to allow networking and synchronization</li>
<li>logging</li>
</ul>
<p><code>ManagedRealm</code> also provides a <code>devfs</code> instance: a directory standing for a
virtual device filesystem that can be controlled through the <a class='link' href='#AddDevice'>AddDevice</a>
and <a class='link' href='#RemoveDevice'>RemoveDevice</a> methods.</p>
<p>The lifetime of a <code>ManagedRealm</code> and all its children are tied to its
channel. Upon closure, all children of the realm will be destroyed.</p>


### AddDevice {#ManagedRealm.AddDevice}

<p>Mounts new virtual device <code>device</code> on netemul's <code>devfs</code> instance within
this realm.</p>
<p>This <code>devfs</code> instance is available to components that have the
<a class='link' href='#Capability.netemul_devfs'>Capability.netemul_devfs</a> capability.</p>
<ul>
<li>request <code>path</code> relative path from <code>devfs</code> root to the virtual device
to be added to the realm.</li>
<li>request <code>device</code> virtual device server.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_ALREADY_EXISTS</code> if <code>device.path</code> is already in use.</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if an element of <code>path</code> exceeds <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_FILENAME'>MAX_FILENAME</a></li>
</ul>


#### Request {#ManagedRealm.AddDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.netemul.network/'>fuchsia.netemul.network</a>/<a class='link' href='../fuchsia.netemul.network/#DeviceProxy'>DeviceProxy</a></code>
            </td>
        </tr></table>


#### Response {#ManagedRealm.AddDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_AddDevice_Result'>ManagedRealm_AddDevice_Result</a></code>
            </td>
        </tr></table>

### ConnectToProtocol {#ManagedRealm.ConnectToProtocol}

<p>Connects to a protocol named <code>protocol_name</code> provided by a child in this
realm.</p>
<p>If <code>child_name</code> is not provided, connects to the first child offering
<code>protocol_name</code>.</p>
<ul>
<li>request <code>protocol_name</code> the name of the protocol to connect to.</li>
<li>request <code>child_name</code> the name of the child component that is exposing
the requested protocol.</li>
<li>request <code>req</code> a channel to be bound to an implementation of the
protocol.</li>
</ul>


#### Request {#ManagedRealm.ConnectToProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>protocol_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>child_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetDevfs {#ManagedRealm.GetDevfs}

<p>Connects to netemul's <code>devfs</code> instance for this realm.</p>
<ul>
<li>request <code>devfs</code> request handle to the <code>devfs</code> directory.</li>
</ul>


#### Request {#ManagedRealm.GetDevfs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>devfs</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### GetMoniker {#ManagedRealm.GetMoniker}

<p>Returns the relative moniker of the root of the managed realm.</p>
<ul>
<li>response <code>moniker</code> the relative moniker of the root of the generated
topology that contains this realm's child components.</li>
</ul>


#### Request {#ManagedRealm.GetMoniker_Request}
&lt;EMPTY&gt;


#### Response {#ManagedRealm.GetMoniker_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>

### OnShutdown {#ManagedRealm.OnShutdown}

<p>Signals that shutdown is complete and the channel will be closed.</p>




#### Response {#ManagedRealm.OnShutdown_Response}
&lt;EMPTY&gt;

### RemoveDevice {#ManagedRealm.RemoveDevice}

<p>Removes virtual device mounted at <code>path</code>.</p>
<ul>
<li>request <code>path</code> the path to virtual device to be removed from the
realm, relative to <code>devfs</code> root.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>path</code> is not currently bound to a device.</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if an element of <code>path</code> exceeds <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_FILENAME'>MAX_FILENAME</a></li>
</ul>


#### Request {#ManagedRealm.RemoveDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#ManagedRealm.RemoveDevice_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_RemoveDevice_Result'>ManagedRealm_RemoveDevice_Result</a></code>
            </td>
        </tr></table>

### Shutdown {#ManagedRealm.Shutdown}

<p>Request that the managed realm shut down.</p>
<p>The realm will send an <code>OnShutdown</code> event when shutdown is complete and
before closing the channel.</p>


#### Request {#ManagedRealm.Shutdown_Request}
&lt;EMPTY&gt;



### StopChildComponent {#ManagedRealm.StopChildComponent}

<p>Stops the specified child component in this realm. Stopping an already
stopped child component is a no-op and returns success.</p>
<ul>
<li>request <code>child_name</code> the name of the child component to be stopped.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>child_name</code> is not a child component in
this realm.</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>child_name</code> cannot be composed into a
well-formed moniker.</li>
<li>error <code>ZX_ERR_INTERNAL</code> if the call to the service dependency fails.</li>
</ul>


#### Request {#ManagedRealm.StopChildComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#ManagedRealm.StopChildComponent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_StopChildComponent_Result'>ManagedRealm_StopChildComponent_Result</a></code>
            </td>
        </tr></table>

## Sandbox {#Sandbox}
*Defined in [fuchsia.netemul/sandbox.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/sandbox.fidl;l=21)*

<p><code>Sandbox</code> is a hermetic container for network emulation testing.</p>
<p>Every connection to <code>Sandbox</code> represents a self-contained context where
<a class='link' href='../fuchsia.netemul/'>fuchsia.netemul</a>/<a class='link' href='../fuchsia.netemul/#ManagedRealm'>ManagedRealm</a>s can be created. The
<a class='link' href='../fuchsia.netemul.network/'>fuchsia.netemul.network</a>/<a class='link' href='../fuchsia.netemul.network/#NetworkContext'>NetworkContext</a> and
<a class='link' href='../fuchsia.netemul.sync/'>fuchsia.netemul.sync</a>/<a class='link' href='../fuchsia.netemul.sync/#SyncManager'>SyncManager</a> instances offered by it are the same
that are exposed to any <code>ManagedRealm</code>s created by the <code>Sandbox</code>.</p>
<p>The lifetime of the created realms (and the context services) is bound to
the connection to the <code>Sandbox</code> protocol. If the channel is closed, all the
realms and the components created within them will be terminated.</p>


### CreateRealm {#Sandbox.CreateRealm}

<p>Creates a new realm configured by <code>options</code>.</p>
<ul>
<li>request <code>realm</code> request handle to the newly created managed realm.</li>
<li>request <code>options</code> configures the setup and child components of
<code>realm</code>. If <code>options</code> is invalid, <code>realm</code> will be closed.</li>
</ul>
<p>Errors are presented as an epitaph on the <code>realm</code> channel.</p>
<ul>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>options</code> was invalid.</li>
<li>error <code>ZX_ERR_INTERNAL</code> for internal errors, including failures to
build the requested component topology.</li>
</ul>


#### Request {#Sandbox.CreateRealm_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>realm</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ManagedRealm'>ManagedRealm</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#RealmOptions'>RealmOptions</a></code>
            </td>
        </tr></table>



### GetNetworkContext {#Sandbox.GetNetworkContext}

<p>Gets this sandbox's network context.</p>
<ul>
<li>request <code>network_context</code> request handle to the network context.</li>
</ul>


#### Request {#Sandbox.GetNetworkContext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network_context</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.netemul.network/'>fuchsia.netemul.network</a>/<a class='link' href='../fuchsia.netemul.network/#NetworkContext'>NetworkContext</a>&gt;</code>
            </td>
        </tr></table>



### GetSyncManager {#Sandbox.GetSyncManager}

<p>Gets this sandbox's synchronization manager.</p>
<ul>
<li>request <code>sync_manager</code> request handle to the synchronization manager.</li>
</ul>


#### Request {#Sandbox.GetSyncManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sync_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.netemul.sync/'>fuchsia.netemul.sync</a>/<a class='link' href='../fuchsia.netemul.sync/#SyncManager'>SyncManager</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### Empty  {#Empty data-text="Empty"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=12)*




&lt;EMPTY&gt;

### ManagedRealm_AddDevice_Response  {#ManagedRealm_AddDevice_Response data-text="ManagedRealm_AddDevice_Response"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=192)*




&lt;EMPTY&gt;

### ManagedRealm_RemoveDevice_Response  {#ManagedRealm_RemoveDevice_Response data-text="ManagedRealm_RemoveDevice_Response"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=202)*




&lt;EMPTY&gt;

### ManagedRealm_StopChildComponent_Response  {#ManagedRealm_StopChildComponent_Response data-text="ManagedRealm_StopChildComponent_Response"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=220)*




&lt;EMPTY&gt;



## **ENUMS**

### StorageVariant [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#StorageVariant}
Type: <code>uint8</code>

*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=47)*

<p>A storage capability variant specifying the type of storage the component
has access to.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StorageVariant.DATA">
            <td><code>DATA</code></td>
            <td><code>0</code></td>
            <td><p>The <code>data</code> storage capability variant.</p>

</td>
        </tr></table>



## **TABLES**

### ChildDef  {#ChildDef data-text="ChildDef"}


*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=97)*

<p>The definition of a child component to be added to a <a class='link' href='#ManagedRealm'>ManagedRealm</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildDef.url">
            <td>1</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The component URL of this child.</p>
<p>Required.</p>

</td>
        </tr><tr id="ChildDef.name">
            <td>2</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of this child local to its containing realm.</p>
<p>Required.</p>

</td>
        </tr><tr id="ChildDef.exposes">
            <td>3</td>
            <td><code>exposes</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Protocols that this child exposes to the realm.</p>
<p>If not set, interpreted as an empty vector.</p>

</td>
        </tr><tr id="ChildDef.uses">
            <td>4</td>
            <td><code>uses</code></td>
            <td>
                <code><a class='link' href='#ChildUses'>ChildUses</a></code>
            </td>
            <td><p>Capabilities that this child uses.</p>
<p>If not set, no capabilities will be routed to the component.</p>

</td>
        </tr><tr id="ChildDef.program_args">
            <td>5</td>
            <td><code>program_args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Arguments to be passed to the child at runtime. If specified, overrides
any arguments specified in the manifest.</p>
<p>If not set, the original arguments from the manifest are used.</p>

</td>
        </tr><tr id="ChildDef.eager">
            <td>6</td>
            <td><code>eager</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the component should be started eagerly once the realm is
created.</p>
<p>If not set, interpreted as false.</p>

</td>
        </tr></table>

### ChildDep  {#ChildDep data-text="ChildDep"}


*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=34)*

<p>A dependency of one child component on a capability exposed by another in
the same realm.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildDep.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the child exposing the needed capability.</p>
<p>Required.</p>

</td>
        </tr><tr id="ChildDep.capability">
            <td>2</td>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#ExposedCapability'>ExposedCapability</a></code>
            </td>
            <td><p>The exposed capability.</p>
<p>Required.</p>

</td>
        </tr></table>

### DevfsDep  {#DevfsDep data-text="DevfsDep"}


*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=21)*

<p>A dependency on the <code>devfs</code> instance offered by netemul.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DevfsDep.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the capability being offered.</p>
<p>Required.</p>

</td>
        </tr><tr id="DevfsDep.subdir">
            <td>2</td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The subdirectory of <code>/dev</code> visible to the component.</p>
<p>If not set, the entire contents of <code>/dev</code> will be visible to the component.</p>

</td>
        </tr></table>

### RealmOptions [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmOptions data-text="RealmOptions"}


*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=127)*

<p>Options used to create a <a class='link' href='#ManagedRealm'>ManagedRealm</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RealmOptions.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Realm name.</p>
<p>The realm name is used for attribution and debugging purposes. It is
used to decorate logs that come from its constituent child components.</p>
<p>If not set, an automatically-generated name will be used.</p>

</td>
        </tr><tr id="RealmOptions.children">
            <td>2</td>
            <td><code>children</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ChildDef'>ChildDef</a>&gt;</code>
            </td>
            <td><p>Child components to dynamically create in this realm.</p>
<p>If not set, interpreted as an empty vector.</p>

</td>
        </tr></table>

### StorageDep  {#StorageDep data-text="StorageDep"}


*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=54)*

<p>A dependency of one child component on a storage capability offered by
netemul.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StorageDep.variant">
            <td>1</td>
            <td><code>variant</code></td>
            <td>
                <code><a class='link' href='#StorageVariant'>StorageVariant</a></code>
            </td>
            <td><p>The variant of the storage capability.</p>
<p>Required.</p>

</td>
        </tr><tr id="StorageDep.path">
            <td>2</td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The path at which the storage capability will be offered.</p>
<p>Required.</p>

</td>
        </tr></table>



## **UNIONS**

### Capability [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Capability data-text="Capability"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=66)*

<p>A capability to be offered to a child component in a <a class='link' href='#ManagedRealm'>ManagedRealm</a>.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Capability.netemul_devfs">
            <td>1</td>
            <td><code>netemul_devfs</code></td>
            <td>
                <code><a class='link' href='#DevfsDep'>DevfsDep</a></code>
            </td>
            <td><p>The <code>devfs</code> instance offered by netemul, where virtual devices are
mounted.</p>

</td>
        </tr><tr id="Capability.netemul_sync_manager">
            <td>2</td>
            <td><code>netemul_sync_manager</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The synchronization manager offered by netemul, shared between all the
managed realms in a given sandbox.</p>

</td>
        </tr><tr id="Capability.netemul_network_context">
            <td>3</td>
            <td><code>netemul_network_context</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The network context offered by netemul, shared between all the managed
realms in a given sandbox.</p>

</td>
        </tr><tr id="Capability.log_sink">
            <td>4</td>
            <td><code>log_sink</code></td>
            <td>
                <code><a class='link' href='#Empty'>Empty</a></code>
            </td>
            <td><p>The <a class='link' href='../fuchsia.logger/'>fuchsia.logger</a>/<a class='link' href='../fuchsia.logger/#LogSink'>LogSink</a> offered by netemul.</p>
<p>Decorates logs produced by components in the managed realm and forwards
them to syslog.</p>

</td>
        </tr><tr id="Capability.child_dep">
            <td>5</td>
            <td><code>child_dep</code></td>
            <td>
                <code><a class='link' href='#ChildDep'>ChildDep</a></code>
            </td>
            <td><p>A dependency on a capability exposed by another child component in the
same test realm.</p>

</td>
        </tr><tr id="Capability.storage_dep">
            <td>6</td>
            <td><code>storage_dep</code></td>
            <td>
                <code><a class='link' href='#StorageDep'>StorageDep</a></code>
            </td>
            <td><p>A dependency on a storage capability offered by netemul.</p>

</td>
        </tr></table>

### ChildUses [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ChildUses data-text="ChildUses"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=89)*

<p>The capabilities used by a child component in a <a class='link' href='#ManagedRealm'>ManagedRealm</a>.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ChildUses.capabilities">
            <td>1</td>
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability'>Capability</a>&gt;</code>
            </td>
            <td><p>The child will be offered each of the specified capabilities.</p>
<p><code>capabilities</code> must be unique.</p>

</td>
        </tr></table>

### ExposedCapability [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExposedCapability data-text="ExposedCapability"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=15)*

<p>A capability exposed by a component in a <a class='link' href='#ManagedRealm'>ManagedRealm</a>.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExposedCapability.protocol">
            <td>1</td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The name of the exposed protocol.</p>

</td>
        </tr></table>

### ManagedRealm_AddDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ManagedRealm_AddDevice_Result data-text="ManagedRealm_AddDevice_Result"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=192)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ManagedRealm_AddDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_AddDevice_Response'>ManagedRealm_AddDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ManagedRealm_AddDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ManagedRealm_RemoveDevice_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ManagedRealm_RemoveDevice_Result data-text="ManagedRealm_RemoveDevice_Result"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=202)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ManagedRealm_RemoveDevice_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_RemoveDevice_Response'>ManagedRealm_RemoveDevice_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ManagedRealm_RemoveDevice_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ManagedRealm_StopChildComponent_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ManagedRealm_StopChildComponent_Result data-text="ManagedRealm_StopChildComponent_Result"}
*Defined in [fuchsia.netemul/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/network/testing/netemul-v2/fidl/realm.fidl;l=220)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ManagedRealm_StopChildComponent_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ManagedRealm_StopChildComponent_Response'>ManagedRealm_StopChildComponent_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ManagedRealm_StopChildComponent_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







