<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.sys.internal



## **PROTOCOLS**

## ComponentEventListener {#ComponentEventListener}
*Defined in [fuchsia.sys.internal/component_event_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/component_event_provider.fidl;l=25)*

<p>Listener for events about the lifecycle of components.</p>
<p>When the listener is created it will receive <code>OnStart</code> calls for all
components that were already in the Realm tree. If some sub-realm has a
listener attached, events for components under that realm's subtree won't be
synthesized.</p>


### OnDiagnosticsDirReady {#ComponentEventListener.OnDiagnosticsDirReady}

<p>Notifies the client that the out/diagnostics directory of a component is ready
and provides a handle to it.</p>


#### Request {#ComponentEventListener.OnDiagnosticsDirReady_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#SourceIdentity'>SourceIdentity</a></code>
            </td>
        </tr><tr>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr></table>



### OnStart {#ComponentEventListener.OnStart}

<p>Notifies the client that a component has started in the realm.</p>


#### Request {#ComponentEventListener.OnStart_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#SourceIdentity'>SourceIdentity</a></code>
            </td>
        </tr></table>



### OnStop {#ComponentEventListener.OnStop}

<p>Notifies the client that a component has stopped.</p>


#### Request {#ComponentEventListener.OnStop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#SourceIdentity'>SourceIdentity</a></code>
            </td>
        </tr></table>



## ComponentEventProvider {#ComponentEventProvider}
*Defined in [fuchsia.sys.internal/component_event_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/component_event_provider.fidl;l=11)*

<p>Service exposed by appmgr that enables a component (such as archivist) to listen for
lifecycle events of components in the realm tree.</p>


### SetListener {#ComponentEventProvider.SetListener}

<p>Requests a hook to get lifecycle events for the realm from where this service
was connected to.</p>


#### Request {#ComponentEventProvider.SetListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#ComponentEventListener'>ComponentEventListener</a></code>
            </td>
        </tr></table>



## CrashIntrospect {#CrashIntrospect}
*Defined in [fuchsia.sys.internal/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/crash_introspect.fidl;l=10)*



### FindComponentByThreadKoid {#CrashIntrospect.FindComponentByThreadKoid}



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

## LogConnectionListener {#LogConnectionListener}
*Defined in [fuchsia.sys.internal/log_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/log_connector.fidl;l=41)*

<p><code>LogConnectorListener</code> receives attributed log connections from a consumer such as the Archivist.
This protocol is meant to be used with a <code>LogConnector</code>.</p>


### OnNewConnection {#LogConnectionListener.OnNewConnection}

<p>Adds a new connection.</p>


#### Request {#LogConnectionListener.OnNewConnection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>connection</code></td>
            <td>
                <code><a class='link' href='#LogConnection'>LogConnection</a></code>
            </td>
        </tr></table>



## LogConnector {#LogConnector}
*Defined in [fuchsia.sys.internal/log_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/log_connector.fidl;l=28)*

<p><code>LogConnector</code> is implemented once per-realm by appmgr. Clients of this protocol call <code>TakeLogConnectionListener</code> to
receive logs within the client's realm.</p>
<p>When a component starts with this protocol in its sandbox, appmgr creates a matching
<code>LogConnectionListener</code> for that component's realm, and will forward any <code>LogConnection</code>s in the realm to the
LogConnectionListener.</p>
<p>As a result, if a <code>LogConnectionListener</code> wishes to consume logs for another component in its realm, the
consumer must be started before other components in the realm. The consumer does not need to
begin executing, just have its namespace constructed.</p>


### TakeLogConnectionListener {#LogConnector.TakeLogConnectionListener}

<p>Removes the <code>LogConnectionListener</code> from this realm, returning the request-side if it had not already been taken.
Clients should bind an implementation to the <code>LogConnectionListener</code> protocol in order to receive LogSinks.</p>
<p>This method returns a <code>request&lt;LogConnectionListener&gt;</code> instead of accepting a <code>LogConnectionListener</code> directly
in order to allow appmgr to construct and buffer <code>LogConnectionListener</code> with <code>LogConnection</code>s.</p>


#### Request {#LogConnector.TakeLogConnectionListener_Request}
&lt;EMPTY&gt;


#### Response {#LogConnector.TakeLogConnectionListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>consumer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#LogConnectionListener'>LogConnectionListener</a>&gt;?</code>
            </td>
        </tr></table>



## **STRUCTS**

### CrashIntrospect_FindComponentByThreadKoid_Response  {#CrashIntrospect_FindComponentByThreadKoid_Response data-text="CrashIntrospect_FindComponentByThreadKoid_Response"}
*Defined in [fuchsia.sys.internal/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/crash_introspect.fidl;l=19)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Response.component_info">
            <td><code>component_info</code></td>
            <td>
                <code><a class='link' href='#SourceIdentity'>SourceIdentity</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### LogConnection [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LogConnection data-text="LogConnection"}
*Defined in [fuchsia.sys.internal/log_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/log_connector.fidl;l=9)*

<p>An incoming connection for logging from a component, attributed by appmgr.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LogConnection.log_request">
            <td><code>log_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.logger/'>fuchsia.logger</a>/<a class='link' href='../fuchsia.logger/#LogSink'>LogSink</a>&gt;</code>
            </td>
            <td><p>The incoming request for the LogSink.</p>

</td>
            <td>No default</td>
        </tr><tr id="LogConnection.source_identity">
            <td><code>source_identity</code></td>
            <td>
                <code><a class='link' href='#SourceIdentity'>SourceIdentity</a></code>
            </td>
            <td><p>What we know about the identity of the requester.</p>

</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### SourceIdentity  {#SourceIdentity data-text="SourceIdentity"}


*Defined in [fuchsia.sys.internal/source_identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/source_identity.fidl;l=12)*

<p>Identifies a component uniquely within the observing realm.
Example: hub/r/sys/4566/c/http.cmx/19226
realm_path: [root, sys]
component_url: &quot;fuchsia-pkg://fuchsia.com/http#meta/http.cmx&quot;
component_name: &quot;http.cmx&quot;
instance_id: 19226</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SourceIdentity.realm_path">
            <td>1</td>
            <td><code>realm_path</code></td>
            <td>
                <code><a class='link' href='#realm_segments'>realm_segments</a></code>
            </td>
            <td><p>The path to the component from the observing realm.</p>

</td>
        </tr><tr id="SourceIdentity.component_url">
            <td>2</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='#component_url'>component_url</a></code>
            </td>
            <td><p>The URL from which the component was loaded.</p>

</td>
        </tr><tr id="SourceIdentity.component_name">
            <td>3</td>
            <td><code>component_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>The name of the component.</p>

</td>
        </tr><tr id="SourceIdentity.instance_id">
            <td>4</td>
            <td><code>instance_id</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The ID of the component.</p>

</td>
        </tr></table>



## **UNIONS**

### CrashIntrospect_FindComponentByThreadKoid_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#CrashIntrospect_FindComponentByThreadKoid_Result data-text="CrashIntrospect_FindComponentByThreadKoid_Result"}
*Defined in [fuchsia.sys.internal/crash_introspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/crash_introspect.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CrashIntrospect_FindComponentByThreadKoid_Response'>CrashIntrospect_FindComponentByThreadKoid_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CrashIntrospect_FindComponentByThreadKoid_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="COMPONENT_NAME_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/types.fidl;l=9">COMPONENT_NAME_MAX_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="LABEL_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/types.fidl;l=12">LABEL_MAX_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length for an environment label.</p>

</td>
        </tr>
    <tr id="MAXIMUM_REALM_PATH_SEGMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/types.fidl;l=8">MAXIMUM_REALM_PATH_SEGMENTS</a></td>
            <td>
                    <code>50</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="component_url">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/types.fidl;l=14">component_url</a></td>
            <td>
                <code>string</code></td>
            <td>
</td>
        </tr><tr id="realm_segments">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.internal/types.fidl;l=15">realm_segments</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAXIMUM_REALM_PATH_SEGMENTS'>MAXIMUM_REALM_PATH_SEGMENTS</a></code>]</td>
            <td>
</td>
        </tr></table>

