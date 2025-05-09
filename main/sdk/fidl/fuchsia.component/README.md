<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.component

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Binder {#Binder}
*Defined in [fuchsia.component/binder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/binder.fidl;l=17)*
<p>A framework-provided protocol that allows components that use it to bind to
the component that exposes it. The act of connecting to this protocol will
trigger the bind. Thus, this protocol contains no methods. For more details
on binding, see
https://fuchsia.dev/fuchsia-src/concepts/components/v2/lifecycle#binding.</p>
<p>When a component connects to protocol, the component exposing this capability
will be started if it's not already running. Upon a failure to start, the
component framework will close the server end of the channel with a
zx.Status epitaph.</p>


## ChildIterator {#ChildIterator}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=185)*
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
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a>&gt;:128</code>
            </td>
        </tr>
</table>

## Controller {#Controller}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=19)*
<p>A protocol used to operate on a component.</p>
<p>One may get access to a <code>Controller</code> when creating a component with the
<code>Realm.CreateChild</code> method. You may also obtain a <code>Controller</code> for an
existing child component with the <code>Realm.OpenController</code> method.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>


### Destroy {#Controller.Destroy}

<p>Destroys this component. When this method returns, either:</p>
<ul>
<li>Ok was returned, indicating destruction has begun.</li>
<li>An error was returned, and destruction will not be attempted.</li>
</ul>
<p>If Ok was returned, destruction will proceed in the background, but it
hasn't necessarily completed yet. When it completes, the framework will
close this [Controller] channel.</p>
<p>Errors:</p>
<ul>
<li><code>ACCESS_DENIED</code>: Destruction of this component is not allowed.
Currently, this can happen if the component is a static child of its
parent.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.Destroy_Request}

&lt;EMPTY&gt;


#### Response {#Controller.Destroy_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_Destroy_Result'>Controller_Destroy_Result</a></code>
            </td>
        </tr>
</table>

### GetExposedDictionary {#Controller.GetExposedDictionary}

<p>Returns the dictionary containing the component's exposed capabilities.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Controller.GetExposedDictionary_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetExposedDictionary_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_GetExposedDictionary_Result'>Controller_GetExposedDictionary_Result</a></code>
            </td>
        </tr>
</table>

### IsStarted {#Controller.IsStarted}

<p>Returns true if this instance is currently running.</p>



#### Request {#Controller.IsStarted_Request}

&lt;EMPTY&gt;


#### Response {#Controller.IsStarted_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_IsStarted_Result'>Controller_IsStarted_Result</a></code>
            </td>
        </tr>
</table>

### Start {#Controller.Start}

<p>Start the component, optionally providing additional handles to be given
to the component. Returns INSTANCE_ALREADY_RUNNING if the instance is
currently running.</p>



#### Request {#Controller.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#StartChildArgs'>StartChildArgs</a></code>
            </td>
        </tr>
        <tr>
            <td><code>execution_controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#ExecutionController'>ExecutionController</a></code>
            </td>
        </tr>
</table>


#### Response {#Controller.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controller_Start_Result'>Controller_Start_Result</a></code>
            </td>
        </tr>
</table>

## EventStream {#EventStream}
*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=211)*
<p>Listener for events on the component hierarchy.
Can't be used outside of the platform.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


### GetNext {#EventStream.GetNext}




#### Request {#EventStream.GetNext_Request}

&lt;EMPTY&gt;


#### Response {#EventStream.GetNext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Event'>Event</a>&gt;</code>
            </td>
        </tr>
</table>

### WaitForReady {#EventStream.WaitForReady}

<p>Returns immediately. Used to indicate that the FIDL connection
completed. This is needed for non-static streams to verify
that subscribe has completed before components are started.</p>



#### Request {#EventStream.WaitForReady_Request}

&lt;EMPTY&gt;


#### Response {#EventStream.WaitForReady_Response}

&lt;EMPTY&gt;

## ExecutionController {#ExecutionController}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=82)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>


### OnStop {#ExecutionController.OnStop}

<p>When the child is stopped due to <code>Stop</code> being called, the child exiting
on its own, or for any other reason, <code>OnStop</code> is called and then this
channel is closed.</p>




#### Response {#ExecutionController.OnStop_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stopped_payload</code></td>
            <td>
                <code><a class='link' href='#StoppedPayload'>StoppedPayload</a></code>
            </td>
        </tr>
</table>

### Stop {#ExecutionController.Stop}

<p>Initiates a stop action on this component. Once complete, OnStop will be
called with the stopped payload and this channel is closed.</p>
<p>Note that a component may stop running on its own at any time, so it is
possible for <code>OnStop</code> to be received before <code>Stop</code> is called.</p>



#### Request {#ExecutionController.Stop_Request}

&lt;EMPTY&gt;


## Introspector {#Introspector}
*Defined in [fuchsia.component/introspector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/introspector.fidl;l=18)*
<p>A protocol used by a component instance to obtain information about
components in its own realm.</p>
<p>This protocol only supports getting the moniker at the moment but could
expand to other privileged information such as the URL of a component.</p>
<p>The component framework provides this capability to components that use
<code>fuchsia.component.Introspector</code> from framework.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetMoniker {#Introspector.GetMoniker}

<p>Obtains the moniker relative to this realm of the component
corresponding to the provided token. Runners may obtain the token via
<code>fuchsia.component.runner/ComponentStartInfo.component_instance</code>.</p>
<p>Returns <code>Error.INSTANCE_NOT_FOUND</code> if the token is invalid, or
does not correspond to a component under this realm.</p>



#### Request {#Introspector.GetMoniker_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>component_instance</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Introspector.GetMoniker_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Introspector_GetMoniker_Result'>Introspector_GetMoniker_Result</a></code>
            </td>
        </tr>
</table>

## Namespace {#Namespace}
*Defined in [fuchsia.component/namespace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/namespace.fidl;l=35)*
<p>Protocol for performing namespace operations.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


### Create {#Namespace.Create}




#### Request {#Namespace.Create_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NamespaceInputEntry'>NamespaceInputEntry</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Namespace.Create_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Namespace_Create_Result'>Namespace_Create_Result</a></code>
            </td>
        </tr>
</table>

## Realm {#Realm}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=35)*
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
<p>If <code>decl.startup == EAGER</code>, or <code>collection.durability == SINGLE_RUN</code>,
[CreateChild] will start the component and return once the component is
started. Otherwise, [CreateChild] will return immediately after creating
the component and will not start or resolve it.</p>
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
                <code><a class='link' href='#CreateChildArgs'>CreateChildArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.CreateChild_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_CreateChild_Result'>Realm_CreateChild_Result</a></code>
            </td>
        </tr>
</table>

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
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.DestroyChild_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_DestroyChild_Result'>Realm_DestroyChild_Result</a></code>
            </td>
        </tr>
</table>

### GetChildOutputDictionary {#Realm.GetChildOutputDictionary}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Realm.GetChildOutputDictionary_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.GetChildOutputDictionary_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_GetChildOutputDictionary_Result'>Realm_GetChildOutputDictionary_Result</a></code>
            </td>
        </tr>
</table>

### GetResolvedInfo {#Realm.GetResolvedInfo}

<p>Returns the set of information that was given to the component framework
by this component's resolver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Realm.GetResolvedInfo_Request}

&lt;EMPTY&gt;


#### Response {#Realm.GetResolvedInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_GetResolvedInfo_Result'>Realm_GetResolvedInfo_Result</a></code>
            </td>
        </tr>
</table>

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
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#CollectionRef'>CollectionRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>iter</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChildIterator'>ChildIterator</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.ListChildren_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_ListChildren_Result'>Realm_ListChildren_Result</a></code>
            </td>
        </tr>
</table>

### OpenController {#Realm.OpenController}

<p>Operate on a child component. See documentation for <a class='link' href='#Controller'>Controller</a>.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_ARGUMENTS</code>: <code>child</code> is not a valid child reference.</li>
<li><code>INSTANCE_NOT_FOUND</code>: <code>child</code> does not exist.</li>
<li><code>INSTANCE_DIED</code>: This realm no longer exists.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Realm.OpenController_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>child</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#Controller'>Controller</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.OpenController_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenController_Result'>Realm_OpenController_Result</a></code>
            </td>
        </tr>
</table>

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
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#ChildRef'>ChildRef</a></code>
            </td>
        </tr>
        <tr>
            <td><code>exposed_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.OpenExposedDir_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenExposedDir_Result'>Realm_OpenExposedDir_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Controller_Destroy_Response  {#Controller_Destroy_Response data-text="Controller_Destroy_Response"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=54)*

&lt;EMPTY&gt;

### Controller_GetExposedDictionary_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_GetExposedDictionary_Response data-text="Controller_GetExposedDictionary_Response"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=35)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_GetExposedDictionary_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_IsStarted_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_IsStarted_Response data-text="Controller_IsStarted_Response"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=29)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controller_IsStarted_Response.is_started">
            <td><code>is_started</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controller_Start_Response  {#Controller_Start_Response data-text="Controller_Start_Response"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=26)*

&lt;EMPTY&gt;

### Introspector_GetMoniker_Response  {#Introspector_GetMoniker_Response data-text="Introspector_GetMoniker_Response"}
*Defined in [fuchsia.component/introspector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/introspector.fidl;l=27)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Introspector_GetMoniker_Response.moniker">
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NamespaceInputEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NamespaceInputEntry data-text="NamespaceInputEntry"}
*Defined in [fuchsia.component/namespace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/namespace.fidl;l=8)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NamespaceInputEntry.path">
            <td><code>path</code></td>
            <td>
                <code>string:4095</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="NamespaceInputEntry.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#Dictionary'>Dictionary</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Namespace_Create_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Namespace_Create_Response data-text="Namespace_Create_Response"}
*Defined in [fuchsia.component/namespace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/namespace.fidl;l=38)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Namespace_Create_Response.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NamespaceEntry'>NamespaceEntry</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Realm_CreateChild_Response  {#Realm_CreateChild_Response data-text="Realm_CreateChild_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=92)*

&lt;EMPTY&gt;

### Realm_DestroyChild_Response  {#Realm_DestroyChild_Response data-text="Realm_DestroyChild_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=107)*

&lt;EMPTY&gt;

### Realm_GetChildOutputDictionary_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Realm_GetChildOutputDictionary_Response data-text="Realm_GetChildOutputDictionary_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=137)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Realm_GetChildOutputDictionary_Response.dictionary">
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Realm_GetResolvedInfo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Realm_GetResolvedInfo_Response data-text="Realm_GetResolvedInfo_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=130)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Realm_GetResolvedInfo_Response.resolved_info">
            <td><code>resolved_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.resolution/'>fuchsia.component.resolution</a>/<a class='link' href='../fuchsia.component.resolution/#Component'>Component</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Realm_ListChildren_Response  {#Realm_ListChildren_Response data-text="Realm_ListChildren_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=125)*

&lt;EMPTY&gt;

### Realm_OpenController_Response  {#Realm_OpenController_Response data-text="Realm_OpenController_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=46)*

&lt;EMPTY&gt;

### Realm_OpenExposedDir_Response  {#Realm_OpenExposedDir_Response data-text="Realm_OpenExposedDir_Response"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=66)*

&lt;EMPTY&gt;


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.component/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/error.fidl;l=7)*
<p>Standard error codes for component framework protocols.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INTERNAL">
<td><h3 id="Error.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>Component manager encountered an otherwise unspecified error while
performing the operation.</p>
</td>
        </tr>
        <tr id="Error.INVALID_ARGUMENTS">
<td><h3 id="Error.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>2</code></td>
            <td><p>At least one argument had an invalid format.</p>
</td>
        </tr>
        <tr id="Error.UNSUPPORTED">
<td><h3 id="Error.UNSUPPORTED" class="add-link hide-from-toc">UNSUPPORTED</h3></td>
            <td><code>3</code></td>
            <td><p>The feature is not yet supported.</p>
</td>
        </tr>
        <tr id="Error.ACCESS_DENIED">
<td><h3 id="Error.ACCESS_DENIED" class="add-link hide-from-toc">ACCESS_DENIED</h3></td>
            <td><code>4</code></td>
            <td><p>The caller did not have permission to perform the specified operation,
or one of the handles provided to the call had insufficient rights.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_NOT_FOUND">
<td><h3 id="Error.INSTANCE_NOT_FOUND" class="add-link hide-from-toc">INSTANCE_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td><p>The component instance was not found.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_ALREADY_EXISTS">
<td><h3 id="Error.INSTANCE_ALREADY_EXISTS" class="add-link hide-from-toc">INSTANCE_ALREADY_EXISTS</h3></td>
            <td><code>6</code></td>
            <td><p>The component instance already exists.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_CANNOT_START">
<td><h3 id="Error.INSTANCE_CANNOT_START" class="add-link hide-from-toc">INSTANCE_CANNOT_START</h3></td>
            <td><code>7</code></td>
            <td><p>The component instance could not be started.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_CANNOT_RESOLVE">
<td><h3 id="Error.INSTANCE_CANNOT_RESOLVE" class="add-link hide-from-toc">INSTANCE_CANNOT_RESOLVE</h3></td>
            <td><code>8</code></td>
            <td><p>Failed to resolve the component's declaration.</p>
</td>
        </tr>
        <tr id="Error.COLLECTION_NOT_FOUND">
<td><h3 id="Error.COLLECTION_NOT_FOUND" class="add-link hide-from-toc">COLLECTION_NOT_FOUND</h3></td>
            <td><code>9</code></td>
            <td><p>The component collection was not found.</p>
</td>
        </tr>
        <tr id="Error.RESOURCE_UNAVAILABLE">
<td><h3 id="Error.RESOURCE_UNAVAILABLE" class="add-link hide-from-toc">RESOURCE_UNAVAILABLE</h3></td>
            <td><code>10</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_DIED">
<td><h3 id="Error.INSTANCE_DIED" class="add-link hide-from-toc">INSTANCE_DIED</h3></td>
            <td><code>11</code></td>
            <td><p>The component instance died unexpectedly.</p>
</td>
        </tr>
        <tr id="Error.RESOURCE_NOT_FOUND">
<td><h3 id="Error.RESOURCE_NOT_FOUND" class="add-link hide-from-toc">RESOURCE_NOT_FOUND</h3></td>
            <td><code>12</code></td>
            <td><p>The requested resource does not exist.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_CANNOT_UNRESOLVE">
<td><h3 id="Error.INSTANCE_CANNOT_UNRESOLVE" class="add-link hide-from-toc">INSTANCE_CANNOT_UNRESOLVE</h3></td>
            <td><code>13</code></td>
            <td><p>Failed to unresolve the component.</p>
</td>
        </tr>
        <tr id="Error.INSTANCE_ALREADY_STARTED">
<td><h3 id="Error.INSTANCE_ALREADY_STARTED" class="add-link hide-from-toc">INSTANCE_ALREADY_STARTED</h3></td>
            <td><code>14</code></td>
            <td><p>The component instance has already been started.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
</table>

### EventType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#EventType data-text="EventType"}
Type: <code>uint32</code>

*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=23)*
<p>These EventTypes are used for the EventStream protocol.
They are FIDL versions of the EventType enum in hooks.rs and have
the same meaning.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EventType.CAPABILITY_REQUESTED">
<td><h3 id="EventType.CAPABILITY_REQUESTED" class="add-link hide-from-toc">CAPABILITY_REQUESTED</h3></td>
            <td><code>1</code></td>
            <td><p>A capability provided by this component has been requested. The event
payload carries the request channel.</p>
</td>
        </tr>
        <tr id="EventType.DIRECTORY_READY">
<td><h3 id="EventType.DIRECTORY_READY" class="add-link hide-from-toc">DIRECTORY_READY</h3></td>
            <td><code>2</code></td>
            <td><p>A directory exposed to the framework by a component is available.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span></div>
</td>
        </tr>
        <tr id="EventType.DISCOVERED">
<td><h3 id="EventType.DISCOVERED" class="add-link hide-from-toc">DISCOVERED</h3></td>
            <td><code>3</code></td>
            <td><p>A component instance was discovered. This is the first stage in the lifecycle
of components. Dispatched for dynamic children when they're created, for static
children when their parent is resolved, and for the root when the component manager
starts.</p>
</td>
        </tr>
        <tr id="EventType.DESTROYED">
<td><h3 id="EventType.DESTROYED" class="add-link hide-from-toc">DESTROYED</h3></td>
            <td><code>4</code></td>
            <td><p>The instance is destroyed and no longer exists.</p>
</td>
        </tr>
        <tr id="EventType.RESOLVED">
<td><h3 id="EventType.RESOLVED" class="add-link hide-from-toc">RESOLVED</h3></td>
            <td><code>5</code></td>
            <td><p>An instance's declaration was resolved successfully for the first time.</p>
</td>
        </tr>
        <tr id="EventType.STARTED">
<td><h3 id="EventType.STARTED" class="add-link hide-from-toc">STARTED</h3></td>
            <td><code>6</code></td>
            <td><p>This instance has started, according to component manager. However, if this is an
executable component, the runner has further work to do to launch the component.</p>
</td>
        </tr>
        <tr id="EventType.STOPPED">
<td><h3 id="EventType.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>7</code></td>
            <td><p>An instance was stopped successfully.</p>
</td>
        </tr>
        <tr id="EventType.DEBUG_STARTED">
<td><h3 id="EventType.DEBUG_STARTED" class="add-link hide-from-toc">DEBUG_STARTED</h3></td>
            <td><code>8</code></td>
            <td><p>Similar to STARTED, except the payload will carry an eventpair that the subscriber
could use to defer the launch of the component. This allows, e.g., a debugger to
perform some setup before any processes are created.</p>
</td>
        </tr>
        <tr id="EventType.UNRESOLVED">
<td><h3 id="EventType.UNRESOLVED" class="add-link hide-from-toc">UNRESOLVED</h3></td>
            <td><code>9</code></td>
            <td><p>An instance was unresolved successfully.</p>
</td>
        </tr>
</table>

### NamespaceError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#NamespaceError data-text="NamespaceError"}
Type: <code>uint32</code>

*Defined in [fuchsia.component/namespace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/namespace.fidl;l=15)*
<p>Error returned from methods in <a class='link' href='#Namespace'>Namespace</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="NamespaceError.SHADOW">
<td><h3 id="NamespaceError.SHADOW" class="add-link hide-from-toc">SHADOW</h3></td>
            <td><code>1</code></td>
            <td><p>The parent of a parent shares a prefix with another namespace entry</p>
</td>
        </tr>
        <tr id="NamespaceError.DUPLICATE">
<td><h3 id="NamespaceError.DUPLICATE" class="add-link hide-from-toc">DUPLICATE</h3></td>
            <td><code>2</code></td>
            <td><p>Two entries have the same namespace path.</p>
</td>
        </tr>
        <tr id="NamespaceError.CONVERSION">
<td><h3 id="NamespaceError.CONVERSION" class="add-link hide-from-toc">CONVERSION</h3></td>
            <td><code>3</code></td>
            <td><p>Failed to convert a namespace dictionary to a directory.</p>
</td>
        </tr>
        <tr id="NamespaceError.BAD_ENTRY">
<td><h3 id="NamespaceError.BAD_ENTRY" class="add-link hide-from-toc">BAD_ENTRY</h3></td>
            <td><code>4</code></td>
            <td><p>A namespace entry was invalid.</p>
</td>
        </tr>
        <tr id="NamespaceError.DICTIONARY_READ">
<td><h3 id="NamespaceError.DICTIONARY_READ" class="add-link hide-from-toc">DICTIONARY_READ</h3></td>
            <td><code>5</code></td>
            <td><p>There was an error reading from one of the dictionaries.</p>
</td>
        </tr>
</table>


## **TABLES**

### CapabilityRequestedPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CapabilityRequestedPayload data-text="CapabilityRequestedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=108)*
<p>Payload for CapabilityRequested events</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CapabilityRequestedPayload.name">
<td><h3 id="CapabilityRequestedPayload.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name of the capability.</p>
</td>
        </tr>
        <tr id="CapabilityRequestedPayload.capability">
<td><h3 id="CapabilityRequestedPayload.capability" class="add-link hide-from-toc">2</h3></td>
            <td><code>capability</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>A handle to the server end of the channel to host
capability.</p>
</td>
        </tr>
</table>

### CreateChildArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#CreateChildArgs data-text="CreateChildArgs"}


*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=142)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CreateChildArgs.numbered_handles">
<td><h3 id="CreateChildArgs.numbered_handles" class="add-link hide-from-toc">1</h3></td>
            <td><code>numbered_handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.process/'>fuchsia.process</a>/<a class='link' href='../fuchsia.process/#HandleInfo'>HandleInfo</a>&gt;:128</code>
            </td>
            <td><p>The numbered handles to pass to the component instance.</p>
<p>If the runner for the component does not support the numbered handles it is
expected to close the handles.</p>
</td>
        </tr>
        <tr id="CreateChildArgs.dynamic_offers">
<td><h3 id="CreateChildArgs.dynamic_offers" class="add-link hide-from-toc">2</h3></td>
            <td><code>dynamic_offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Offer'>Offer</a>&gt;:128</code>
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
</td>
        </tr>
        <tr id="CreateChildArgs.controller">
<td><h3 id="CreateChildArgs.controller" class="add-link hide-from-toc">3</h3></td>
            <td><code>controller</code></td>
            <td>
                <code>server_end:<a class='link' href='#Controller'>Controller</a></code>
            </td>
            <td><p>The controller for this component, which may be used to influence the
component's lifecycle.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
        <tr id="CreateChildArgs.dictionary">
<td><h3 id="CreateChildArgs.dictionary" class="add-link hide-from-toc">4</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>A dictionary that contains extra capabilities for the component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### DebugStartedPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DebugStartedPayload data-text="DebugStartedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=162)*
<p>Payload for DebugStarted events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DebugStartedPayload.runtime_dir">
<td><h3 id="DebugStartedPayload.runtime_dir" class="add-link hide-from-toc">1</h3></td>
            <td><code>runtime_dir</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The directory served by the runner to present runtime and runner-specific information
about the component. The other side is sent to the runner in ComponentStartInfo.
For example, it can be queried to know whether the component is an ELF component and
supports the break_on_start protocol below.</p>
</td>
        </tr>
        <tr id="DebugStartedPayload.break_on_start">
<td><h3 id="DebugStartedPayload.break_on_start" class="add-link hide-from-toc">2</h3></td>
            <td><code>break_on_start</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An eventpair that can be used by debuggers to defer the launch of the component,
e.g., ELF debuggers can setup the exception channel on the job while holding
the eventpair, then drop the eventpair to notify the runner that processes could
be created. The other side is sent to the runner in ComponentStartInfo.</p>
</td>
        </tr>
</table>

### DestroyedPayload  {#DestroyedPayload data-text="DestroyedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=127)*
<p>Payload for Destroyed events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### DirectoryReadyPayload [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryReadyPayload data-text="DirectoryReadyPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=98)*
<p>Payload for DirectoryReady events</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 19</span> <span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DirectoryReadyPayload.name">
<td><h3 id="DirectoryReadyPayload.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#name'>name</a></code>
            </td>
            <td><p>The name of the capability.</p>
</td>
        </tr>
        <tr id="DirectoryReadyPayload.node">
<td><h3 id="DirectoryReadyPayload.node" class="add-link hide-from-toc">2</h3></td>
            <td><code>node</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a></code>
            </td>
            <td><p>Channel to the directory capability.</p>
</td>
        </tr>
</table>

### DiscoveredPayload  {#DiscoveredPayload data-text="DiscoveredPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=123)*
<p>Payload for Discovered events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### Event [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Event data-text="Event"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=199)*
<p>Contains all information about a single event</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Event.header">
<td><h3 id="Event.header" class="add-link hide-from-toc">1</h3></td>
            <td><code>header</code></td>
            <td>
                <code><a class='link' href='#EventHeader'>EventHeader</a></code>
            </td>
            <td><p>Information about the component for which this event was generated.</p>
</td>
        </tr>
        <tr id="Event.payload">
<td><h3 id="Event.payload" class="add-link hide-from-toc">2</h3></td>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPayload'>EventPayload</a></code>
            </td>
            <td><p>Optional payload for some event types</p>
</td>
        </tr>
</table>

### EventHeader  {#EventHeader data-text="EventHeader"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=178)*
<p>A head providing metadata about a target component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="EventHeader.event_type">
<td><h3 id="EventHeader.event_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>event_type</code></td>
            <td>
                <code><a class='link' href='#EventType'>EventType</a></code>
            </td>
            <td><p>Event type corresponding to the event</p>
</td>
        </tr>
        <tr id="EventHeader.moniker">
<td><h3 id="EventHeader.moniker" class="add-link hide-from-toc">2</h3></td>
            <td><code>moniker</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td><p>Relative moniker identifying the component instance. Relative to the scope of the event.</p>
</td>
        </tr>
        <tr id="EventHeader.component_url">
<td><h3 id="EventHeader.component_url" class="add-link hide-from-toc">3</h3></td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>URL used to resolve the component.</p>
</td>
        </tr>
        <tr id="EventHeader.timestamp">
<td><h3 id="EventHeader.timestamp" class="add-link hide-from-toc">4</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantBoot'>InstantBoot</a></code>
            </td>
            <td><p>Boot time when the event occurred.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>
</td>
        </tr>
</table>

### NamespaceEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NamespaceEntry data-text="NamespaceEntry"}


*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=102)*
<p>A single component namespace entry, which describes a namespace mount point
(<code>path</code>) and the directory backing it (<code>directory</code>). This type is usually
composed inside a vector.  See <code>ComponentStartInfo.ns</code> for more details.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NamespaceEntry.path">
<td><h3 id="NamespaceEntry.path" class="add-link hide-from-toc">1</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string:4095</code>
            </td>
            <td><p>The mount point for the directory, including a
leading slash. For example: &quot;/pkg&quot;, &quot;/svc&quot;, or &quot;/config/data&quot;.</p>
</td>
        </tr>
        <tr id="NamespaceEntry.directory">
<td><h3 id="NamespaceEntry.directory" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The directory mounted at the above <code>path</code>.</p>
</td>
        </tr>
</table>

### PurgedPayload  {#PurgedPayload data-text="PurgedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=119)*
<p>Payload for Purged events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### ResolvedPayload  {#ResolvedPayload data-text="ResolvedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=131)*
<p>Payload for Resolved events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### StartChildArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StartChildArgs data-text="StartChildArgs"}


*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=58)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StartChildArgs.numbered_handles">
<td><h3 id="StartChildArgs.numbered_handles" class="add-link hide-from-toc">1</h3></td>
            <td><code>numbered_handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.process/'>fuchsia.process</a>/<a class='link' href='../fuchsia.process/#HandleInfo'>HandleInfo</a>&gt;:128</code>
            </td>
            <td><p>The numbered handles to pass to the component instance.</p>
<p>If the runner for the component does not support the numbered handles it
is expected to close the handles.</p>
<p>If set, the values given here will override the handles given in
CreateChildArgs.</p>
</td>
        </tr>
        <tr id="StartChildArgs.namespace_entries">
<td><h3 id="StartChildArgs.namespace_entries" class="add-link hide-from-toc">2</h3></td>
            <td><code>namespace_entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NamespaceEntry'>NamespaceEntry</a>&gt;:32</code>
            </td>
            <td><p>The namespace generated by component manager will be extended to include
any namespace entries listed here before being given to the component's
runner.</p>
<p>If there are any conflicting entries, an error will occur when starting
the component.</p>
</td>
        </tr>
        <tr id="StartChildArgs.dictionary">
<td><h3 id="StartChildArgs.dictionary" class="add-link hide-from-toc">3</h3></td>
            <td><code>dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>A dictionary that contains extra capabilities for the component instance.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### StartedPayload  {#StartedPayload data-text="StartedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=139)*
<p>Payload for Started events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### StoppedPayload  {#StoppedPayload data-text="StoppedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=143)*
<p>Payload for Stopped events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StoppedPayload.status">
<td><h3 id="StoppedPayload.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td><p>The epitaph set on the fuchsia.component.runner/ComponentController
protocol channel. This is the exit status of the component. The
possible status values and their meaning are described in the definition
of the ComponentController protocol.</p>
</td>
        </tr>
        <tr id="StoppedPayload.exit_code">
<td><h3 id="StoppedPayload.exit_code" class="add-link hide-from-toc">2</h3></td>
            <td><code>exit_code</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The exit code of the component instance. Note that not all components
will stop with an exit code.</p>
<p>Many program runtimes have the concept of an exit code. Runners may map
that value to this field when applicable. For example, the ELF runner
will publish the Zircon process return code here.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>
</td>
        </tr>
</table>

### UnresolvedPayload  {#UnresolvedPayload data-text="UnresolvedPayload"}


*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=135)*
<p>Payload for Unresolved events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### Controller_Destroy_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Destroy_Result data-text="Controller_Destroy_Result"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_Destroy_Result.response">
<td><h3 id="Controller_Destroy_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Destroy_Response'>Controller_Destroy_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Destroy_Result.err">
<td><h3 id="Controller_Destroy_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Destroy_Result.framework_err">
<td><h3 id="Controller_Destroy_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_GetExposedDictionary_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_GetExposedDictionary_Result data-text="Controller_GetExposedDictionary_Result"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=35)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_GetExposedDictionary_Result.response">
<td><h3 id="Controller_GetExposedDictionary_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetExposedDictionary_Response'>Controller_GetExposedDictionary_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_GetExposedDictionary_Result.err">
<td><h3 id="Controller_GetExposedDictionary_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_GetExposedDictionary_Result.framework_err">
<td><h3 id="Controller_GetExposedDictionary_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_IsStarted_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Controller_IsStarted_Result data-text="Controller_IsStarted_Result"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=29)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_IsStarted_Result.response">
<td><h3 id="Controller_IsStarted_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_IsStarted_Response'>Controller_IsStarted_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_IsStarted_Result.err">
<td><h3 id="Controller_IsStarted_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_IsStarted_Result.framework_err">
<td><h3 id="Controller_IsStarted_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controller_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controller_Start_Result data-text="Controller_Start_Result"}
*Defined in [fuchsia.component/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controller_Start_Result.response">
<td><h3 id="Controller_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_Start_Response'>Controller_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Start_Result.err">
<td><h3 id="Controller_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controller_Start_Result.framework_err">
<td><h3 id="Controller_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### EventPayload [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EventPayload data-text="EventPayload"}
*Defined in [fuchsia.component/events.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=62)*
<p>Encapsulates additional data/protocols for some event types.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventPayload.capability_requested">
<td><h3 id="EventPayload.capability_requested" class="add-link hide-from-toc">1</h3></td>
            <td><code>capability_requested</code></td>
            <td>
                <code><a class='link' href='#CapabilityRequestedPayload'>CapabilityRequestedPayload</a></code>
            </td>
            <td><p>Payload for CapabilityRequested events</p>
</td>
        </tr>
        <tr id="EventPayload.purged">
<td><h3 id="EventPayload.purged" class="add-link hide-from-toc">2</h3></td>
            <td><code>purged</code></td>
            <td>
                <code><a class='link' href='#PurgedPayload'>PurgedPayload</a></code>
            </td>
            <td><p>Payload for Purged events.</p>
</td>
        </tr>
        <tr id="EventPayload.directory_ready">
<td><h3 id="EventPayload.directory_ready" class="add-link hide-from-toc">3</h3></td>
            <td><code>directory_ready</code></td>
            <td>
                <code><a class='link' href='#DirectoryReadyPayload'>DirectoryReadyPayload</a></code>
            </td>
            <td><p>Payload for DirectoryReady events</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 20</span> <span class="fidl-attribute fidl-version">Deprecated: 19</span></div>
</td>
        </tr>
        <tr id="EventPayload.discovered">
<td><h3 id="EventPayload.discovered" class="add-link hide-from-toc">4</h3></td>
            <td><code>discovered</code></td>
            <td>
                <code><a class='link' href='#DiscoveredPayload'>DiscoveredPayload</a></code>
            </td>
            <td><p>Payload for Discovered events.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 22</span></div>
</td>
        </tr>
        <tr id="EventPayload.destroyed">
<td><h3 id="EventPayload.destroyed" class="add-link hide-from-toc">5</h3></td>
            <td><code>destroyed</code></td>
            <td>
                <code><a class='link' href='#DestroyedPayload'>DestroyedPayload</a></code>
            </td>
            <td><p>Payload for Destroyed events.</p>
</td>
        </tr>
        <tr id="EventPayload.resolved">
<td><h3 id="EventPayload.resolved" class="add-link hide-from-toc">6</h3></td>
            <td><code>resolved</code></td>
            <td>
                <code><a class='link' href='#ResolvedPayload'>ResolvedPayload</a></code>
            </td>
            <td><p>Payload for Resolved events</p>
</td>
        </tr>
        <tr id="EventPayload.started">
<td><h3 id="EventPayload.started" class="add-link hide-from-toc">7</h3></td>
            <td><code>started</code></td>
            <td>
                <code><a class='link' href='#StartedPayload'>StartedPayload</a></code>
            </td>
            <td><p>Payload for Started events</p>
</td>
        </tr>
        <tr id="EventPayload.stopped">
<td><h3 id="EventPayload.stopped" class="add-link hide-from-toc">8</h3></td>
            <td><code>stopped</code></td>
            <td>
                <code><a class='link' href='#StoppedPayload'>StoppedPayload</a></code>
            </td>
            <td><p>Payload for Stopped events</p>
</td>
        </tr>
        <tr id="EventPayload.debug_started">
<td><h3 id="EventPayload.debug_started" class="add-link hide-from-toc">9</h3></td>
            <td><code>debug_started</code></td>
            <td>
                <code><a class='link' href='#DebugStartedPayload'>DebugStartedPayload</a></code>
            </td>
            <td><p>Payload for DebugStarted events</p>
</td>
        </tr>
        <tr id="EventPayload.unresolved">
<td><h3 id="EventPayload.unresolved" class="add-link hide-from-toc">10</h3></td>
            <td><code>unresolved</code></td>
            <td>
                <code><a class='link' href='#UnresolvedPayload'>UnresolvedPayload</a></code>
            </td>
            <td><p>Payload for Unresolved events</p>
</td>
        </tr>
</table>

### Introspector_GetMoniker_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Introspector_GetMoniker_Result data-text="Introspector_GetMoniker_Result"}
*Defined in [fuchsia.component/introspector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/introspector.fidl;l=27)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Introspector_GetMoniker_Result.response">
<td><h3 id="Introspector_GetMoniker_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Introspector_GetMoniker_Response'>Introspector_GetMoniker_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Introspector_GetMoniker_Result.err">
<td><h3 id="Introspector_GetMoniker_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Introspector_GetMoniker_Result.framework_err">
<td><h3 id="Introspector_GetMoniker_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Namespace_Create_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Namespace_Create_Result data-text="Namespace_Create_Result"}
*Defined in [fuchsia.component/namespace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/namespace.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Namespace_Create_Result.response">
<td><h3 id="Namespace_Create_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Namespace_Create_Response'>Namespace_Create_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Namespace_Create_Result.err">
<td><h3 id="Namespace_Create_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#NamespaceError'>NamespaceError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Namespace_Create_Result.framework_err">
<td><h3 id="Namespace_Create_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_CreateChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_CreateChild_Result data-text="Realm_CreateChild_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=92)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_CreateChild_Result.response">
<td><h3 id="Realm_CreateChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_CreateChild_Response'>Realm_CreateChild_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_CreateChild_Result.err">
<td><h3 id="Realm_CreateChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_DestroyChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_DestroyChild_Result data-text="Realm_DestroyChild_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=107)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_DestroyChild_Result.response">
<td><h3 id="Realm_DestroyChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_DestroyChild_Response'>Realm_DestroyChild_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_DestroyChild_Result.err">
<td><h3 id="Realm_DestroyChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_GetChildOutputDictionary_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Realm_GetChildOutputDictionary_Result data-text="Realm_GetChildOutputDictionary_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=137)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_GetChildOutputDictionary_Result.response">
<td><h3 id="Realm_GetChildOutputDictionary_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_GetChildOutputDictionary_Response'>Realm_GetChildOutputDictionary_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_GetChildOutputDictionary_Result.err">
<td><h3 id="Realm_GetChildOutputDictionary_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_GetResolvedInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Realm_GetResolvedInfo_Result data-text="Realm_GetResolvedInfo_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=130)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_GetResolvedInfo_Result.response">
<td><h3 id="Realm_GetResolvedInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_GetResolvedInfo_Response'>Realm_GetResolvedInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_GetResolvedInfo_Result.err">
<td><h3 id="Realm_GetResolvedInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_ListChildren_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_ListChildren_Result data-text="Realm_ListChildren_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=125)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_ListChildren_Result.response">
<td><h3 id="Realm_ListChildren_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_ListChildren_Response'>Realm_ListChildren_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_ListChildren_Result.err">
<td><h3 id="Realm_ListChildren_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_OpenController_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_OpenController_Result data-text="Realm_OpenController_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_OpenController_Result.response">
<td><h3 id="Realm_OpenController_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenController_Response'>Realm_OpenController_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_OpenController_Result.err">
<td><h3 id="Realm_OpenController_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_OpenExposedDir_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_OpenExposedDir_Result data-text="Realm_OpenExposedDir_Result"}
*Defined in [fuchsia.component/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_OpenExposedDir_Result.response">
<td><h3 id="Realm_OpenExposedDir_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_OpenExposedDir_Response'>Realm_OpenExposedDir_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_OpenExposedDir_Result.err">
<td><h3 id="Realm_OpenExposedDir_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CAPABILITY_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=13">MAX_CAPABILITY_ID_LENGTH</a></td>
                <td>
                    <code>50</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum string length of a capability ID.
This value is currently set arbitrarily.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
        </tr>
        <tr id="MAX_CHILD_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=23">MAX_CHILD_COUNT</a></td>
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
        <tr id="MAX_CHILD_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=13">MAX_CHILD_NAME_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DYNAMIC_OFFER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=16">MAX_DYNAMIC_OFFER_COUNT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of dynamic offers that can target a created component.</p>
</td>
        </tr>
        <tr id="MAX_ERROR_DESCRIPTION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/events.fidl;l=17">MAX_ERROR_DESCRIPTION_LENGTH</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum string length of an error description.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>
</td>
        </tr>
        <tr id="MAX_HANDLE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/realm.fidl;l=13">MAX_HANDLE_COUNT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of handles that can be passed to a created component.</p>
</td>
        </tr>
        <tr id="MAX_MONIKER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=20">MAX_MONIKER_LENGTH</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAMESPACE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/controller.fidl;l=11">MAX_NAMESPACE_COUNT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 14</span></div>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=11">MAX_NAME_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_NUM_EVENTS_RECEIVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=31">MAX_NUM_EVENTS_RECEIVED</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of events that a receiver can listen to.</p>
</td>
        </tr>
        <tr id="MAX_PATH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=18">MAX_PATH_LENGTH</a></td>
                <td>
                    <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#MAX_PATH_LENGTH'>MAX_PATH_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>
</td>
        </tr>
        <tr id="MAX_SUBSCRIPTION_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=28">MAX_SUBSCRIPTION_REQUESTS</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of requests per event subscription.</p>
</td>
        </tr>
        <tr id="MAX_URL_SCHEME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=25">MAX_URL_SCHEME_LENGTH</a></td>
                <td>
                    <code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="child_name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=6">child_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_CHILD_NAME_LENGTH'>MAX_CHILD_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
        <tr id="name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=7">name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
        <tr id="url_scheme">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=8">url_scheme</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_URL_SCHEME_LENGTH'>MAX_URL_SCHEME_LENGTH</a></code>]</td>
            <td></td>
        </tr>
</table>
