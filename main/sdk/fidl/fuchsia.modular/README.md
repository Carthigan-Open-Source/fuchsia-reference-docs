<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.modular

<h1>Deprecation</h1>
<p>The Modular framework, which serves and uses these protocols, has been
removed from the Fuchsia platform in https://fxrev.dev/871560.</p>
<p>The fuchsia.session.* and fuchsia.element.* APIs are a replacement
for Modular's session and module functionality, respectively.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 13</span>  <span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Agent {#Agent}
*Defined in [fuchsia.modular/agent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/agent.fidl;l=36)*
<p>An agent is a component whose lifecycle is not tied to any Story.</p>
<ul>
<li>An agent is a singleton instance.</li>
<li>Components can connect to an Agent using the
fuchsia.modular.ComponentContext capability.</li>
<li>An agent vends services to components that connect to it over a
ServiceProvider.</li>
<li>An agent is started when someone wants to connect to it, or when a task it
has scheduled has triggered.</li>
</ul>
<p>This FIDL interface should be implemented by a component that is meant to be
run as an Agent.</p>
<p>When an agent application implements the <code>Lifecycle</code> interface, it can
receive a signal for when it should stop. An agent may be stopped for the
following reasons:</p>
<p>(1) All <code>AgentController</code> connections associated with this agent are closed.</p>
<p>(2) The system wants to optimize for resources.</p>
<p>Once the framework delivers a <code>Lifecycle.Terminate()</code>, the agent application
may exit itself, or is killed by framework after a timeout.</p>
<p>For more info see:</p>
<ul>
<li>fuchsia.modular.ComponentContext for capabilities an agent has.</li>
<li>fuchsia.modular.Lifecycle for how Components get lifecycle events.</li>
</ul>


### Connect {#Agent.Connect}

<p>Called when some component tries to connect to this agent. <code>requestor_url</code>
identifies the requesting client. Different client roles are identified differently:
* For Module clients in the general case, <code>requestor_url</code> will be the name provided at
Module create time (ie, in calls to StoryPuppetMaster's StoryCommand.AddMod/mod_name)
with :'s escaped (see below for a complete explanation).
* For all other clients (Agents and Shells), <code>requestor_url</code> is set to the requesting
component's URL.</p>
<p><code>services</code> must be connected to an implementation of fuchsia.sys.ServiceProvider offering
services specific to the requesting client.</p>
<p>Details on module naming: modules are named hierarchically based on what client created
them. This is called a module path. If created by 1) an agent or 2) an existing module, the
path is constructed differently.</p>
<p>In the case of (2), the module path is the concatenation of the existing module's path with
the new module's name, as provided by the parent module. In the case of (1), the module
path is the concatenation of StoryCommand.AddMod/mod_name and
StoryCommand.AddMod/surface_relation_parent.</p>
<p>The full path is encoded into <code>requestor_url</code> as escape_colons(module_path).join(':').</p>



#### Request {#Agent.Connect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>requestor_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>services</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceProvider'>ServiceProvider</a>&gt;</code>
            </td>
        </tr>
</table>


## AgentController {#AgentController}
*Defined in [fuchsia.modular/agent_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/agent_controller.fidl;l=11)*
<p>This interface is used by the caller of ComponentContext::DeprecatedConnectToAgent() to
tell the framework that it is still interested in keeping this Agent running.</p>
<p>The system counts AgentController connections and terminates this Agent if
the count goes to zero.</p>


## ComponentContext {#ComponentContext}
*Defined in [fuchsia.modular/component_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/component_context.fidl;l=11)*
<p>Provided to all component instances in their incoming namespace.</p>


### DeprecatedConnectToAgent {#ComponentContext.DeprecatedConnectToAgent}

<p>DEPRECATED: use the component's incoming namespace (for C++, see sys.ComponentContext)
to connect to services provided by agents. See
/docs/concepts/modular/guide/how_to_write_an_agent_cc.md for an example.</p>
<p>Used to start an agent in the user scope if it isn't already running, and
connect to it.</p>



#### Request {#ComponentContext.DeprecatedConnectToAgent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>incoming_services</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceProvider'>ServiceProvider</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>controller</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#AgentController'>AgentController</a>&gt;</code>
            </td>
        </tr>
</table>


### DeprecatedConnectToAgentService {#ComponentContext.DeprecatedConnectToAgentService}

<p>DEPRECATED: use the component's incoming namespace (for C++, see sys.ComponentContext)
to connect to services provided by agents. See
/docs/concepts/modular/guide/how_to_write_an_agent_cc.md for an example.</p>
<p>Connects to an agent that provides the given <code>request.service_name</code>, and
then connects the given <code>request.channel</code> to that service.</p>
<p>If an error is encountered, the <code>request.channel</code> will be closed with
a status code, such as:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code> -- if a <code>request.handler</code> agent URL is not
specified, and an agent for the <code>request.service_name</code> is not found</li>
<li><code>ZX_ERR_PEER_CLOSED</code> -- if <code>request.service_name</code> is not available from
the agent (either specified or discovered)</li>
</ul>



#### Request {#ComponentContext.DeprecatedConnectToAgentService_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#AgentServiceRequest'>AgentServiceRequest</a></code>
            </td>
        </tr>
</table>


## Lifecycle {#Lifecycle}
*Defined in [fuchsia.modular/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/lifecycle.fidl;l=8)*
<p>An interface implemented by applications that wish to terminate gracefully.</p>


### Terminate {#Lifecycle.Terminate}

<p>The client of this application has requested that this application
terminate gracefully.</p>
<p>If the application does not terminate itself in a timely manner, the client
may forcibly terminate the application.</p>



#### Request {#Lifecycle.Terminate_Request}

&lt;EMPTY&gt;


## ModuleContext {#ModuleContext}
*Defined in [fuchsia.modular/module_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_context.fidl;l=9)*
<p>This interface is exposed to all Module instances in a story. It allows to
create Link instances and run more Module instances.</p>


### RemoveSelfFromStory {#ModuleContext.RemoveSelfFromStory}

<p>When a module calls [RemoveSelfFromStory()] the framework will stop the
module and remove it from the story. If there are no more running modules
in the story the story will be deleted.</p>



#### Request {#ModuleContext.RemoveSelfFromStory_Request}

&lt;EMPTY&gt;


## OngoingActivity {#OngoingActivity}
*Defined in [fuchsia.modular/module_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_context.fidl;l=19)*
<p>This interface defines the protocol over which a Module can communicate about
an ongoing activity to the framework. It is provided to Modules via
ModuleContext.StartOngoingActivity().</p>


## PuppetMaster {#PuppetMaster}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=51)*


### ControlStory {#PuppetMaster.ControlStory}




#### Request {#PuppetMaster.ControlStory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#StoryPuppetMaster'>StoryPuppetMaster</a>&gt;</code>
            </td>
        </tr>
</table>


### DeleteStory {#PuppetMaster.DeleteStory}




#### Request {#PuppetMaster.DeleteStory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#PuppetMaster.DeleteStory_Response}

&lt;EMPTY&gt;

### GetStories {#PuppetMaster.GetStories}




#### Request {#PuppetMaster.GetStories_Request}

&lt;EMPTY&gt;


#### Response {#PuppetMaster.GetStories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>

## SessionRestartController {#SessionRestartController}
*Defined in [fuchsia.modular/session_restart_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/session_restart_controller.fidl;l=9)*
<p>A capability, typically offered from <code>sessionmgr</code> to select child components,
allowing them to request the session to be restarted.</p>


### Restart {#SessionRestartController.Restart}

<p>Requests to cleanly terminate and then immediately restart the session.</p>



#### Request {#SessionRestartController.Restart_Request}

&lt;EMPTY&gt;


## SessionShell {#SessionShell}
*Defined in [fuchsia.modular/session_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/session_shell.fidl;l=13)*
<p>This interface is implemented by a session shell and is used by the
sessionmgr to hand to the session shell views of stories, or to notify that
the view of a story is about to be closed.</p>


### AttachView {#SessionShell.AttachView}

<p>Displays the given story view. The story this view belongs to is
identified by <code>view_id.story_id</code>.
DEPRECATED.  For transitional purposes only.</p>



#### Request {#SessionShell.AttachView_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_id</code></td>
            <td>
                <code><a class='link' href='#ViewIdentifier'>ViewIdentifier</a></code>
            </td>
        </tr>
        <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr>
</table>


### AttachView2 {#SessionShell.AttachView2}




#### Request {#SessionShell.AttachView2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_id</code></td>
            <td>
                <code><a class='link' href='#ViewIdentifier'>ViewIdentifier</a></code>
            </td>
        </tr>
        <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr>
</table>


### AttachView3 {#SessionShell.AttachView3}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>



#### Request {#SessionShell.AttachView3_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_id</code></td>
            <td>
                <code><a class='link' href='#ViewIdentifier'>ViewIdentifier</a></code>
            </td>
        </tr>
        <tr>
            <td><code>viewport_creation_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
</table>


### DetachView {#SessionShell.DetachView}

<p>Instructs the session shell to detach the view identified by <code>view_id</code>
that was previously provided by AttachView() from the UI of the session
shell. The view will be closed soon after DetachView() returns, or when a
timeout is reached.</p>
<p>It is customary for the session shell to display a placeholder before a
view is attached for a given view identifier, or after it was detached.</p>
<p>If the story identified by <code>view_id.story_id</code> is about to be deleted, the
Shell will observe a call to StoryProviderWatcher.OnDelete() sometime
after DetachView() returns.</p>
<p>If the session for which this session shell is responsible for is being
terminated, or the session shell is stopped because it's replaced by
another session shell, DetachView() will <em>not</em> be called at all, and the
shell will rather observe a call to Lifecycle.Terminate().</p>



#### Request {#SessionShell.DetachView_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_id</code></td>
            <td>
                <code><a class='link' href='#ViewIdentifier'>ViewIdentifier</a></code>
            </td>
        </tr>
</table>


#### Response {#SessionShell.DetachView_Response}

&lt;EMPTY&gt;

## SessionShellContext {#SessionShellContext}
*Defined in [fuchsia.modular/session_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/session_shell.fidl;l=66)*
<p>This interface allows a <code>SessionShell</code> to request capabilities from its
creator in a way that is more explicit about the services that are
offered than a generic <code>ServiceProvider</code>.</p>


### GetComponentContext {#SessionShellContext.GetComponentContext}




#### Request {#SessionShellContext.GetComponentContext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#ComponentContext'>ComponentContext</a>&gt;</code>
            </td>
        </tr>
</table>


### GetPresentation {#SessionShellContext.GetPresentation}




#### Request {#SessionShellContext.GetPresentation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#Presentation'>Presentation</a>&gt;</code>
            </td>
        </tr>
</table>


### GetStoryProvider {#SessionShellContext.GetStoryProvider}




#### Request {#SessionShellContext.GetStoryProvider_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#StoryProvider'>StoryProvider</a>&gt;</code>
            </td>
        </tr>
</table>


### Logout {#SessionShellContext.Logout}

<p>Deprecated: Equivalent to Restart().</p>



#### Request {#SessionShellContext.Logout_Request}

&lt;EMPTY&gt;


### Restart {#SessionShellContext.Restart}

<p>Restarts the session.</p>



#### Request {#SessionShellContext.Restart_Request}

&lt;EMPTY&gt;


## StoryController {#StoryController}
*Defined in [fuchsia.modular/story_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_controller.fidl;l=11)*
<p>Used by the clients of StoryProvider (SessionShell) to interact with a single
story. Created by StoryProvider.</p>
<p>If <code>StoryController</code> is closed, the <code>StoryState</code> associated with this story
does not change.</p>


### Annotate {#StoryController.Annotate}

<p>Attach the <code>annotations</code> to the story.</p>
<p>Existing annotations with the same key will be overwritten.</p>



#### Request {#StoryController.Annotate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[50]</code>
            </td>
        </tr>
</table>


#### Response {#StoryController.Annotate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StoryController_Annotate_Result'>StoryController_Annotate_Result</a></code>
            </td>
        </tr>
</table>

### GetInfo {#StoryController.GetInfo}

<p>Gets information associated with the story.</p>



#### Request {#StoryController.GetInfo_Request}

&lt;EMPTY&gt;


#### Response {#StoryController.GetInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo'>StoryInfo</a></code>
            </td>
        </tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#StoryState'>StoryState</a></code>
            </td>
        </tr>
</table>

### GetInfo2 {#StoryController.GetInfo2}

<p>For transition purposes only.</p>



#### Request {#StoryController.GetInfo2_Request}

&lt;EMPTY&gt;


#### Response {#StoryController.GetInfo2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo2'>StoryInfo2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#StoryState'>StoryState</a></code>
            </td>
        </tr>
</table>

### RequestStart {#StoryController.RequestStart}

<p>Requests to run the story controlled by this <code>StoryController</code> instance.
When the story starts, if not yet running, the view of the newly started
story shell will be passed in a call to SessionShell.AttachView().</p>



#### Request {#StoryController.RequestStart_Request}

&lt;EMPTY&gt;


### Stop {#StoryController.Stop}

<p>Requests to stop the story controlled by this <code>StoryController</code>. If Start()
requests are pending when this request is issued, the request is queued
until the Start() requests complete. Before stopping the story, a snapshot
of the story will be taken and saved. Returns when the story is stopped.</p>



#### Request {#StoryController.Stop_Request}

&lt;EMPTY&gt;


#### Response {#StoryController.Stop_Response}

&lt;EMPTY&gt;

### Watch {#StoryController.Watch}

<p>Registers a watcher for changes of the story state.</p>
<p>Note that stories can stop themselves at any time and it is advisable
for the holder of a StoryController to provide a watcher.</p>



#### Request {#StoryController.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#StoryWatcher'>StoryWatcher</a></code>
            </td>
        </tr>
</table>


## StoryProvider {#StoryProvider}
*Defined in [fuchsia.modular/story_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_provider.fidl;l=12)*
<p>Sessionmgr passes a connection to this service to the SessionShell so it can
operate on stories for the user.</p>
<p>Closing a <code>StoryProvider</code> connection has no effect on the state of the
framework.</p>


### GetController {#StoryProvider.GetController}

<p>Obtains a controller for a previously created story identified by its story
ID. Obtaining the controller doesn't run it yet. If the story doesn't
exist, the interface request is closed.</p>



#### Request {#StoryProvider.GetController_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#StoryController'>StoryController</a>&gt;</code>
            </td>
        </tr>
</table>


### GetStories {#StoryProvider.GetStories}

<p>Returns a list of existing stories. If <code>watcher</code> is provided, the client will
be notified of story changes (new stories, deleted stories, runtime
state changes).</p>



#### Request {#StoryProvider.GetStories_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#StoryProviderWatcher'>StoryProviderWatcher</a>?</code>
            </td>
        </tr>
</table>


#### Response {#StoryProvider.GetStories_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_infos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoryInfo'>StoryInfo</a>&gt;</code>
            </td>
        </tr>
</table>

### GetStories2 {#StoryProvider.GetStories2}

<p>For transition purposes only.</p>



#### Request {#StoryProvider.GetStories2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#StoryProviderWatcher'>StoryProviderWatcher</a>?</code>
            </td>
        </tr>
</table>


#### Response {#StoryProvider.GetStories2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_infos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoryInfo2'>StoryInfo2</a>&gt;</code>
            </td>
        </tr>
</table>

### GetStoryInfo {#StoryProvider.GetStoryInfo}

<p>Requests detailed information about the given story. If the story doesn't
exist, returns null.</p>



#### Request {#StoryProvider.GetStoryInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#StoryProvider.GetStoryInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo'>StoryInfo</a>?</code>
            </td>
        </tr>
</table>

### GetStoryInfo2 {#StoryProvider.GetStoryInfo2}

<p>For transition purposes only.</p>



#### Request {#StoryProvider.GetStoryInfo2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#StoryProvider.GetStoryInfo2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo2'>StoryInfo2</a></code>
            </td>
        </tr>
</table>

### Watch {#StoryProvider.Watch}

<p>Registers a watcher for changes in the story collection.
DEPRECATED: In favor of GetStories().</p>



#### Request {#StoryProvider.Watch_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#StoryProviderWatcher'>StoryProviderWatcher</a></code>
            </td>
        </tr>
</table>


## StoryProviderWatcher {#StoryProviderWatcher}
*Defined in [fuchsia.modular/story_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_provider.fidl;l=58)*
<p>Implemented by clients of StoryProvider.</p>


### OnChange {#StoryProviderWatcher.OnChange}

<p>Called in three different situations:</p>
<ul>
<li>
<p>Immediately when a new watcher is registered with one OnChange()
invocation with the current infor and state of each story known on the
current device.</p>
</li>
<li>
<p>Every time a change to StoryInfo is applied to the record of the story.</p>
</li>
<li>
<p>Every time the StoryState of the story changes.</p>
</li>
</ul>
<p>The ID of the story the notifications are about are part of StoryInfo.</p>
<p><code>story_state</code> is STOPPED if the story was just created or just became known
on this device and was not yet started on the current device. It's RUNNING
when the story is started on the current device.</p>
<p><code>story_visibility_state</code> is deprecated and will always have a value of DEFAULT.</p>



#### Request {#StoryProviderWatcher.OnChange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo'>StoryInfo</a></code>
            </td>
        </tr>
        <tr>
            <td><code>story_state</code></td>
            <td>
                <code><a class='link' href='#StoryState'>StoryState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>story_visibility_state</code></td>
            <td>
                <code><a class='link' href='#StoryVisibilityState'>StoryVisibilityState</a></code>
            </td>
        </tr>
</table>


### OnChange2 {#StoryProviderWatcher.OnChange2}

<p>For transition purposes only.</p>



#### Request {#StoryProviderWatcher.OnChange2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_info</code></td>
            <td>
                <code><a class='link' href='#StoryInfo2'>StoryInfo2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>story_state</code></td>
            <td>
                <code><a class='link' href='#StoryState'>StoryState</a></code>
            </td>
        </tr>
        <tr>
            <td><code>story_visibility_state</code></td>
            <td>
                <code><a class='link' href='#StoryVisibilityState'>StoryVisibilityState</a></code>
            </td>
        </tr>
</table>


### OnDelete {#StoryProviderWatcher.OnDelete}

<p>Called when a story record is permanently deleted. The deletion could
have originated on this or on another device.</p>
<p>If the story is running on this device at the time it is deleted,
OnChange() will not be called first.</p>



#### Request {#StoryProviderWatcher.OnDelete_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


## StoryPuppetMaster {#StoryPuppetMaster}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=81)*


### Annotate {#StoryPuppetMaster.Annotate}

<p>Attach the <code>annotations</code> to the story. If the story does not yet exist,
it will be created.</p>
<p>Existing annotations with the same key will be overwritten, or
deleted if new value is null.</p>



#### Request {#StoryPuppetMaster.Annotate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[50]</code>
            </td>
        </tr>
</table>


#### Response {#StoryPuppetMaster.Annotate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StoryPuppetMaster_Annotate_Result'>StoryPuppetMaster_Annotate_Result</a></code>
            </td>
        </tr>
</table>

### Enqueue {#StoryPuppetMaster.Enqueue}




#### Request {#StoryPuppetMaster.Enqueue_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoryCommand'>StoryCommand</a>&gt;</code>
            </td>
        </tr>
</table>


### Execute {#StoryPuppetMaster.Execute}




#### Request {#StoryPuppetMaster.Execute_Request}

&lt;EMPTY&gt;


#### Response {#StoryPuppetMaster.Execute_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ExecuteResult'>ExecuteResult</a></code>
            </td>
        </tr>
</table>

### WatchAnnotations {#StoryPuppetMaster.WatchAnnotations}

<p>Returns the annotations attached to this story.</p>
<p>This is a &quot;hanging get&quot; that returns the current annotations on
first call, and on subsequent calls returns the full set of
annotations once they are updated.</p>
<p>Returns AnnotationError.NOT_FOUND if the story does not exist.</p>



#### Request {#StoryPuppetMaster.WatchAnnotations_Request}

&lt;EMPTY&gt;


#### Response {#StoryPuppetMaster.WatchAnnotations_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#StoryPuppetMaster_WatchAnnotations_Result'>StoryPuppetMaster_WatchAnnotations_Result</a></code>
            </td>
        </tr>
</table>

## StoryShell {#StoryShell}
*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=19)*
<p>This interface is implemented by a story shell. Dependencies are passed to it
in Initialize() on startup. The story shell is also expected to implement
Lifecycle in order to receive a Terminate() call on teardown.</p>
<p>In one component instance there can only be one StoryShell service instance.
The view token is sent to the separate View service. This way, the story
shell may be implemented as a flutter component.</p>
<p>Teardown may occur via the session shell calling StoryController.Stop(), the
sessionmgr being terminated, or by the system shutting down.</p>


### AddSurface {#StoryShell.AddSurface}

<p>Adds a new Surface and its corresponding view to be displayed by the
StoryShell. More context that allows the story shell to decide how
to layout will be added later. Also, interface to influence life cycle and
focus is obviously missing.
<code>view_connection</code> the new view and the associated Surface ID.
<code>surface_info</code> metadata relating to the Surface.</p>



#### Request {#StoryShell.AddSurface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection'>ViewConnection</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo'>SurfaceInfo</a></code>
            </td>
        </tr>
</table>


### AddSurface2 {#StoryShell.AddSurface2}

<p>DEPRECATED.  For transition purposes only.</p>



#### Request {#StoryShell.AddSurface2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection2'>ViewConnection2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo'>SurfaceInfo</a></code>
            </td>
        </tr>
</table>


### AddSurface3 {#StoryShell.AddSurface3}

<p>For transition purposes only.</p>



#### Request {#StoryShell.AddSurface3_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection'>ViewConnection</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo2'>SurfaceInfo2</a></code>
            </td>
        </tr>
</table>


### DefocusSurface {#StoryShell.DefocusSurface}

<p>Defocuses the surface with surface_id, dismissing it to the background.</p>



#### Request {#StoryShell.DefocusSurface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#StoryShell.DefocusSurface_Response}

&lt;EMPTY&gt;

### FocusSurface {#StoryShell.FocusSurface}

<p>Focuses the surface with surface_id, bringing it to the foreground.</p>



#### Request {#StoryShell.FocusSurface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


### Initialize {#StoryShell.Initialize}




#### Request {#StoryShell.Initialize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_shell_context</code></td>
            <td>
                <code><a class='link' href='#StoryShellContext'>StoryShellContext</a></code>
            </td>
        </tr>
</table>


### OnSurfaceFocused {#StoryShell.OnSurfaceFocused}

<p>Notify when a Surface is focused in the story. The focus could be from
a user interaction or requested by the framework through
StoryController#FocusModule.
EXPERIMENTAL</p>




#### Response {#StoryShell.OnSurfaceFocused_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>

### RemoveSurface {#StoryShell.RemoveSurface}

<p>Remove the Surface with surface_id from the StoryShell entirely. This is
final. The Surface is removed from the graph. If necessary, the
associated Surface is defocused. There is no expectation that
DefocusSurface is called before this.</p>



#### Request {#StoryShell.RemoveSurface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


### UpdateSurface {#StoryShell.UpdateSurface}

<p>Update the surface
This is called when the intent is to update the surface metadata in the
story graph in place. Any fields, except for the surface_id can be
updated. If no value or null is passed for a field it remains unchanged.
This includes the <code>view_holder_token</code> inside the connection.</p>
<p>E.g called when an intent resolves to a module that is known by the
caller to already be running, to update associated metadata.</p>



#### Request {#StoryShell.UpdateSurface_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection'>ViewConnection</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo'>SurfaceInfo</a></code>
            </td>
        </tr>
</table>


### UpdateSurface2 {#StoryShell.UpdateSurface2}

<p>DEPRECATED.  For transition purposes only.</p>



#### Request {#StoryShell.UpdateSurface2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection2'>ViewConnection2</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo'>SurfaceInfo</a></code>
            </td>
        </tr>
</table>


### UpdateSurface3 {#StoryShell.UpdateSurface3}

<p>For transition purposes only.</p>



#### Request {#StoryShell.UpdateSurface3_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_connection</code></td>
            <td>
                <code><a class='link' href='#ViewConnection'>ViewConnection</a></code>
            </td>
        </tr>
        <tr>
            <td><code>surface_info</code></td>
            <td>
                <code><a class='link' href='#SurfaceInfo2'>SurfaceInfo2</a></code>
            </td>
        </tr>
</table>


## StoryShellContext {#StoryShellContext}
*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=156)*
<p>The story shell receives this protocol upon initialization.</p>


## StoryShellFactory {#StoryShellFactory}
*Defined in [fuchsia.modular/story_shell_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell_factory.fidl;l=10)*
<p>StoryShellFactory creates or returns an existing <code>StoryShell</code> for a particular story.
This is intended to be implemented by session shells that want to implement
StoryShell functionality themselves.</p>


### AttachStory {#StoryShellFactory.AttachStory}

<p>Requests a StoryShell for the story with the given <code>story_id</code>.</p>



#### Request {#StoryShellFactory.AttachStory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>story_shell</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#StoryShell'>StoryShell</a>&gt;</code>
            </td>
        </tr>
</table>


### DetachStory {#StoryShellFactory.DetachStory}

<p>Instructs the session shell to teardown the story shell with the given <code>story_id</code>.
This will be called before the story is stopped.</p>



#### Request {#StoryShellFactory.DetachStory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
</table>


#### Response {#StoryShellFactory.DetachStory_Response}

&lt;EMPTY&gt;

## StoryWatcher {#StoryWatcher}
*Defined in [fuchsia.modular/story_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_controller.fidl;l=51)*
<p>Implemented by the client calling StoryController.Watch().</p>


### OnModuleAdded {#StoryWatcher.OnModuleAdded}

<p>DEPRECATED</p>



#### Request {#StoryWatcher.OnModuleAdded_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>module_data</code></td>
            <td>
                <code><a class='link' href='#ModuleData'>ModuleData</a></code>
            </td>
        </tr>
</table>


### OnModuleFocused {#StoryWatcher.OnModuleFocused}

<p>DEPRECATED</p>



#### Request {#StoryWatcher.OnModuleFocused_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>module_path</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>


### OnStateChange {#StoryWatcher.OnStateChange}

<p>Called with the current state right after registration, and subsequently
when the state changes.</p>



#### Request {#StoryWatcher.OnStateChange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>new_state</code></td>
            <td>
                <code><a class='link' href='#StoryState'>StoryState</a></code>
            </td>
        </tr>
</table>



## **STRUCTS**

### AddMod [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AddMod data-text="AddMod"}
*Defined in [fuchsia.modular/story_command.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_command.fidl;l=36)*
<p>Adds a mod described by <code>intent</code> to the story with name <code>mod_name</code>. If
<code>mod_name</code> already exists in the story, the mod is updated.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AddMod.mod_name">
            <td><code>mod_name</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The name of the mod within the story. The mod's name acts as the unique
ID of the mod, scoped to the story in which it is contained. Since
AddMod is reused for observation and mod names are vector<a href="string:MAX">string:MAX</a>
inside the framework, they are vector<a href="string:MAX">string:MAX</a>:MAX here as well.</p>
<p>Clients should treat the full vector as a single opaque value.</p>
<p>Clients should provide <code>mod_name_transitional</code> instead.
If both are provided, <code>mod_name</code> is ignored.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AddMod.mod_name_transitional">
            <td><code>mod_name_transitional</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name of the mod within the story. This should be used instead of
<code>mod_name</code>. If provided, it is equivalent to passing <code>mod_name</code> with
a single item. If both are provided, <code>mod_name</code> is ignored.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AddMod.intent">
            <td><code>intent</code></td>
            <td>
                <code><a class='link' href='#Intent'>Intent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="AddMod.surface_relation">
            <td><code>surface_relation</code></td>
            <td>
                <code><a class='link' href='#SurfaceRelation'>SurfaceRelation</a></code>
            </td>
            <td><p><code>surface_relation</code> defines the visual relationship between this mod and the
mod at <code>surface_parent_mod_name</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AddMod.surface_parent_mod_name">
            <td><code>surface_parent_mod_name</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Annotation [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Annotation data-text="Annotation"}
*Defined in [fuchsia.modular/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=9)*
<p>A user-defined annotation for a story or module.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Annotation.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#AnnotationKey'>AnnotationKey</a></code>
            </td>
            <td><p>An identfier for this annotation.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Annotation.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#AnnotationValue'>AnnotationValue</a>?</code>
            </td>
            <td><p>The contents of this annotation.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ExecuteResult  {#ExecuteResult data-text="ExecuteResult"}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=36)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ExecuteResult.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#ExecuteStatus'>ExecuteStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ExecuteResult.story_id">
            <td><code>story_id</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ExecuteResult.error_message">
            <td><code>error_message</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Intent [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Intent data-text="Intent"}
*Defined in [fuchsia.modular/intent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/intent.fidl;l=10)*
<p>The Intent struct is a runtime descriptor for an abstract action to be initiated
in Fuchsia. For details please see docs/intent.md.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Intent.action">
            <td><code>action</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name of the action represented by this Intent.</p>
<p>This is nullable for backwards compatibility.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Intent.handler">
            <td><code>handler</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>An explicit handler for the Intent. Specified as the component URL of the
module.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Intent.parameters">
            <td><code>parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IntentParameter'>IntentParameter</a>&gt;?</code>
            </td>
            <td><p>NON-FUNCTIONAL: <code>parameters</code> is no longer supported but must remain for ABI compatibility.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### IntentFilter  {#IntentFilter data-text="IntentFilter"}
*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=29)*
<p>This struct is used to describe an intent that a module is able to handle.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="IntentFilter.action">
            <td><code>action</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The action this module is able to handle.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="IntentFilter.parameter_constraints">
            <td><code>parameter_constraints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ParameterConstraint'>ParameterConstraint</a>&gt;</code>
            </td>
            <td><p>Includes the name and types of entities for the parameters required to
execute specified [action].</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="IntentFilter.action_display">
            <td><code>action_display</code></td>
            <td>
                <code><a class='link' href='#ActionDisplay'>ActionDisplay</a></code>
            </td>
            <td><p>Defines presentation properties for suggestions of this action.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### IntentParameter [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#IntentParameter data-text="IntentParameter"}
*Defined in [fuchsia.modular/intent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/intent.fidl;l=28)*
<p>NON-FUNCTIONAL: <code>IntentParameter</code> is no longer supported but must remain for ABI compatibility.
A struct representing a parameter that is passed to the handler of an Intent's
Action.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="IntentParameter.name">
            <td><code>name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name of the parameter. The handler (i.e. selected mod) will be provided
with the data for this parameter under a link called <code>name</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="IntentParameter.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#IntentParameterData'>IntentParameterData</a></code>
            </td>
            <td><p>The data that will be passed to the intent handler.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ModuleManifest  {#ModuleManifest data-text="ModuleManifest"}
*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=7)*
<p>Metadata that define the runtime properties of a Module.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ModuleManifest.binary">
            <td><code>binary</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The relative path from the root of the package where the Module executable
file can be found.
TODO(https://fxbug.dev/42089302): Extract a module's URL from its cmx manifest instead of
here.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ModuleManifest.suggestion_headline">
            <td><code>suggestion_headline</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>A human-readable string:MAX that can be used when suggesting this Module.
DEPRECATED.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ModuleManifest.intent_filters">
            <td><code>intent_filters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#IntentFilter'>IntentFilter</a>&gt;?</code>
            </td>
            <td><p>A list of intents that this module is able to handle.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ModuleManifest.composition_pattern">
            <td><code>composition_pattern</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>Identifies the pattern with which to compose this module with others.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ModuleManifest.placeholder_color">
            <td><code>placeholder_color</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>Defines the color of the placeholder widget used while the module loads.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ParameterConstraint  {#ParameterConstraint data-text="ParameterConstraint"}
*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=41)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ParameterConstraint.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ParameterConstraint.type">
            <td><code>type</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The entity type that is valid for this parameter.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RemoveMod  {#RemoveMod data-text="RemoveMod"}
*Defined in [fuchsia.modular/story_command.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_command.fidl;l=66)*
<p>Removes the mod under <code>mod_name</code> from the story.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RemoveMod.mod_name">
            <td><code>mod_name</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The name of the mod within the story.</p>
<p>Clients should provide <code>mod_name_transitional</code> instead.
If both are provided, <code>mod_name</code> is ignored.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RemoveMod.mod_name_transitional">
            <td><code>mod_name_transitional</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name of the mod within the story. This should be used instead of
<code>mod_name</code>. If provided, it is equivalent to passing <code>mod_name</code> with
a single item. If both are provided, <code>mod_name</code> is ignored.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StoryController_Annotate_Response  {#StoryController_Annotate_Response data-text="StoryController_Annotate_Response"}
*Defined in [fuchsia.modular/story_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_controller.fidl;l=47)*

&lt;EMPTY&gt;

### StoryInfo  {#StoryInfo data-text="StoryInfo"}
*Defined in [fuchsia.modular/story_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_info.fidl;l=7)*
<p>Information about a story as provided to the SessionShell.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StoryInfo.url">
            <td><code>url</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>URL of the first module run in this story. This module is free to
run more modules in the story. Used for display purposes only.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="StoryInfo.id">
            <td><code>id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The ID of the Story, used to reference it in method arguments.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="StoryInfo.last_focus_time">
            <td><code>last_focus_time</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Wallclock time when the story was last focused. A UTC time in
nanoseconds since UNIX epoch (1970-01-01 00:00).</p>
<p>A value of zero means the story has never been focused.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="StoryInfo.extra">
            <td><code>extra</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StoryInfoExtraEntry'>StoryInfoExtraEntry</a>&gt;?</code>
            </td>
            <td><p>Data the SessionShell wants to keep associated with this Story, like
title, a color, or a display rank.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StoryInfoExtraEntry  {#StoryInfoExtraEntry data-text="StoryInfoExtraEntry"}
*Defined in [fuchsia.modular/story_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_info.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StoryInfoExtraEntry.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="StoryInfoExtraEntry.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StoryOptions  {#StoryOptions data-text="StoryOptions"}
*Defined in [fuchsia.modular/story_options.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_options.fidl;l=6)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StoryOptions.kind_of_proto_story">
            <td><code>kind_of_proto_story</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not the story will be hidden on a call to
StoryProvider#GetStories.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StoryPuppetMaster_Annotate_Response  {#StoryPuppetMaster_Annotate_Response data-text="StoryPuppetMaster_Annotate_Response"}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=107)*

&lt;EMPTY&gt;

### StoryPuppetMaster_WatchAnnotations_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StoryPuppetMaster_WatchAnnotations_Response data-text="StoryPuppetMaster_WatchAnnotations_Response"}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=116)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StoryPuppetMaster_WatchAnnotations_Response.annotations">
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[100]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SurfaceInfo  {#SurfaceInfo data-text="SurfaceInfo"}
*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=114)*
<p>Contains metadata for a Surface.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SurfaceInfo.parent_id">
            <td><code>parent_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>ID of the view that is parent of this Surface.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SurfaceInfo.surface_relation">
            <td><code>surface_relation</code></td>
            <td>
                <code><a class='link' href='#SurfaceRelation'>SurfaceRelation</a>?</code>
            </td>
            <td><p>The relationship between the parent Surface and this new Surface. Used
for layout optimization.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SurfaceInfo.module_manifest">
            <td><code>module_manifest</code></td>
            <td>
                <code><a class='link' href='#ModuleManifest'>ModuleManifest</a>?</code>
            </td>
            <td><p>Information about the module populates the view.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SurfaceInfo.module_source">
            <td><code>module_source</code></td>
            <td>
                <code><a class='link' href='#ModuleSource'>ModuleSource</a></code>
            </td>
            <td><p>How the Surface was generated. By an action internal to the story or by
an external action.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SurfaceRelation  {#SurfaceRelation data-text="SurfaceRelation"}
*Defined in [fuchsia.modular/surface.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/surface.fidl;l=10)*
<p>Describes the relationship between two Surfaces.
Provides information to the StoryShell for layout optimization.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SurfaceRelation.arrangement">
            <td><code>arrangement</code></td>
            <td>
                <code><a class='link' href='#SurfaceArrangement'>SurfaceArrangement</a></code>
            </td>
            <td><p>Advice on arranging these surfaces on the screen together.</p>
</td>
            <td><a class='link' href='#SurfaceArrangement.NONE'>SurfaceArrangement.NONE</a></td>
        </tr>
        <tr id="SurfaceRelation.dependency">
            <td><code>dependency</code></td>
            <td>
                <code><a class='link' href='#SurfaceDependency'>SurfaceDependency</a></code>
            </td>
            <td><p>Advice for dismissal of surfaces to be linked.</p>
</td>
            <td><a class='link' href='#SurfaceDependency.NONE'>SurfaceDependency.NONE</a></td>
        </tr>
        <tr id="SurfaceRelation.emphasis">
            <td><code>emphasis</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Relative emphasis of the child surface, relative to the parent.
Influences relative areas of surfaces on screen.</p>
</td>
            <td>1</td>
        </tr>
</table>

### ViewConnection [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ViewConnection data-text="ViewConnection"}
*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=96)*
<p>A pair mapping a surface ID to a view (via <code>view_holder_token</code>).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ViewConnection.surface_id">
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The ID for the surface</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ViewConnection.view_holder_token">
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
            <td><p>Token for embedding the new view corresponding to the surface.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ViewConnection2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ViewConnection2 data-text="ViewConnection2"}
*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=105)*
<p>DEPRECATED, for transition purposes only.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ViewConnection2.surface_id">
            <td><code>surface_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The ID for the surface</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ViewConnection2.view_holder_token">
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
            <td><p>Token for embedding the new view corresponding to the surface.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ViewIdentifier  {#ViewIdentifier data-text="ViewIdentifier"}
*Defined in [fuchsia.modular/session_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/session_shell.fidl;l=58)*
<p>Identifies a view provided to a session shell. The values of the <code>story_id</code>
field match those used in the <code>StoryProvider</code> interface, allowing
identification of the same story across interfaces.</p>
<p>This is a struct rather than a naked string:MAX to allow for future evolution of
the identifier without changing the <code>SessionShell</code> API itself.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ViewIdentifier.story_id">
            <td><code>story_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AnnotationError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AnnotationError data-text="AnnotationError"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=58)*
<p>Error returned from calls to Annotate().</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AnnotationError.VALUE_TOO_BIG">
<td><h3 id="AnnotationError.VALUE_TOO_BIG" class="add-link hide-from-toc">VALUE_TOO_BIG</h3></td>
            <td><code>1</code></td>
            <td><p>The <code>AnnotationValue.buffer</code> size exceeds the maximum length,
<code>MAX_ANNOTATION_VALUE_BUFFER_LENGTH_BYTES</code>.</p>
</td>
        </tr>
        <tr id="AnnotationError.TOO_MANY_ANNOTATIONS">
<td><h3 id="AnnotationError.TOO_MANY_ANNOTATIONS" class="add-link hide-from-toc">TOO_MANY_ANNOTATIONS</h3></td>
            <td><code>2</code></td>
            <td><p>The total number of annotations on the story or module being annotated
exceeds <code>MAX_ANNOTATIONS_PER_STORY</code> or <code>MAX_ANNOTATIONS_PER_MODULE</code>.</p>
</td>
        </tr>
        <tr id="AnnotationError.NOT_FOUND">
<td><h3 id="AnnotationError.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>The resource to be annotated was not found and could not be resolved
by, for example, waiting, or creating the missing resource automatically.
This error may be returned by StoryPuppetMaster.AnnotateModule(), which
can wait for a missing Module, but requires the Module's Story exist.</p>
</td>
        </tr>
</table>

### ConfigureStoryError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConfigureStoryError data-text="ConfigureStoryError"}
Type: <code>int32</code>

*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=31)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConfigureStoryError.ERR_STORY_ALREADY_CREATED">
<td><h3 id="ConfigureStoryError.ERR_STORY_ALREADY_CREATED" class="add-link hide-from-toc">ERR_STORY_ALREADY_CREATED</h3></td>
            <td><code>1</code></td>
            <td><p>The story cannot be (re)configured because it was already created.</p>
</td>
        </tr>
</table>

### ExecuteStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ExecuteStatus data-text="ExecuteStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=6)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ExecuteStatus.OK">
<td><h3 id="ExecuteStatus.OK" class="add-link hide-from-toc">OK</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.INVALID_COMMAND">
<td><h3 id="ExecuteStatus.INVALID_COMMAND" class="add-link hide-from-toc">INVALID_COMMAND</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.INVALID_STORY_ID">
<td><h3 id="ExecuteStatus.INVALID_STORY_ID" class="add-link hide-from-toc">INVALID_STORY_ID</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.STORY_MUST_HAVE_MODS">
<td><h3 id="ExecuteStatus.STORY_MUST_HAVE_MODS" class="add-link hide-from-toc">STORY_MUST_HAVE_MODS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.INVALID_MOD">
<td><h3 id="ExecuteStatus.INVALID_MOD" class="add-link hide-from-toc">INVALID_MOD</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.NO_MODULES_FOUND">
<td><h3 id="ExecuteStatus.NO_MODULES_FOUND" class="add-link hide-from-toc">NO_MODULES_FOUND</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ExecuteStatus.INTERNAL_ERROR">
<td><h3 id="ExecuteStatus.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>

### ModuleSource [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ModuleSource data-text="ModuleSource"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/module_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_data.fidl;l=60)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ModuleSource.INTERNAL">
<td><h3 id="ModuleSource.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>0</code></td>
            <td><p>Module that was added to the story from within the story by another
module using ModuleContext.AddModuleToStory() or
ModuleContext.EmbedModule().</p>
</td>
        </tr>
        <tr id="ModuleSource.EXTERNAL">
<td><h3 id="ModuleSource.EXTERNAL" class="add-link hide-from-toc">EXTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>Module that was added to the story from outside the story using
PuppetMaster.</p>
</td>
        </tr>
</table>

### ModuleState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ModuleState data-text="ModuleState"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/module_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_state.fidl;l=20)*
<p>State used to notify about state transitions of a Module
instance. This is very similar to the StoryState, however it's not entirely
the same and hence a separate type. A module cannot have an INITIAL state,
because it's started as soon as it is created, and it gets deleted as soon as
it reaches the STOPPED state, whileas a story can be restarted.</p>
<p>Currently possible state transitions (and the events that cause
them) are:</p>
<pre><code>        -&gt; RUNNING     ModuleContext.AddModuleToStory() or
                       ModuleContext.EmbedModule() or
                       StoryController.AddModule()
</code></pre>
<p>RUNNING  -&gt; STOPPED     ModuleController.Stop() or StoryController.Stop()
RUNNING  -&gt; ERROR       application exits</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ModuleState.RUNNING">
<td><h3 id="ModuleState.RUNNING" class="add-link hide-from-toc">RUNNING</h3></td>
            <td><code>2</code></td>
            <td><p>Module instance was created.</p>
</td>
        </tr>
        <tr id="ModuleState.STOPPED">
<td><h3 id="ModuleState.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>4</code></td>
            <td><p>Module instance is stopped after Module.Stop(). No further transitions are
to be expected.</p>
</td>
        </tr>
        <tr id="ModuleState.ERROR">
<td><h3 id="ModuleState.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>5</code></td>
            <td><p>Connection to the Module instance was closed without Stop() request. No
further transitions are to be expected.</p>
</td>
        </tr>
</table>

### OngoingActivityType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#OngoingActivityType data-text="OngoingActivityType"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/module_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_context.fidl;l=21)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="OngoingActivityType.UNSPECIFIED">
<td><h3 id="OngoingActivityType.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="OngoingActivityType.VIDEO">
<td><h3 id="OngoingActivityType.VIDEO" class="add-link hide-from-toc">VIDEO</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="OngoingActivityType.AUDIO">
<td><h3 id="OngoingActivityType.AUDIO" class="add-link hide-from-toc">AUDIO</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### StoryState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StoryState data-text="StoryState"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/story_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_state.fidl;l=15)*
<p>State of a Story. A story is either running, stopping, or stopped, separately
on every device of the user. If it's running, it can also be focused, but
that's tracked in a separate service, cf. FocusProvider in focus.fidl.</p>
<p>Possible state transitions are:</p>
<p>STOPPED  -&gt; RUNNING
RUNNING  -&gt; STOPPING
STOPPING -&gt; STOPPED</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StoryState.RUNNING">
<td><h3 id="StoryState.RUNNING" class="add-link hide-from-toc">RUNNING</h3></td>
            <td><code>1</code></td>
            <td><p>Story was started using StoryController.Start().</p>
</td>
        </tr>
        <tr id="StoryState.STOPPING">
<td><h3 id="StoryState.STOPPING" class="add-link hide-from-toc">STOPPING</h3></td>
            <td><code>2</code></td>
            <td><p>Story is in the middle of stopping after StoryController.Stop() was
called.</p>
</td>
        </tr>
        <tr id="StoryState.STOPPED">
<td><h3 id="StoryState.STOPPED" class="add-link hide-from-toc">STOPPED</h3></td>
            <td><code>3</code></td>
            <td><p>Story was not yet run, or Story was stopped after StoryController.Stop()
was called.</p>
</td>
        </tr>
</table>

### StoryVisibilityState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StoryVisibilityState data-text="StoryVisibilityState"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/story_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_provider.fidl;l=99)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StoryVisibilityState.DEFAULT">
<td><h3 id="StoryVisibilityState.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StoryVisibilityState.IMMERSIVE">
<td><h3 id="StoryVisibilityState.IMMERSIVE" class="add-link hide-from-toc">IMMERSIVE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### StoryVisualState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StoryVisualState data-text="StoryVisualState"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=159)*
<p>Defines the visual state of the Story shell.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StoryVisualState.MINIMIZED">
<td><h3 id="StoryVisualState.MINIMIZED" class="add-link hide-from-toc">MINIMIZED</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="StoryVisualState.MAXIMIZED">
<td><h3 id="StoryVisualState.MAXIMIZED" class="add-link hide-from-toc">MAXIMIZED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StoryVisualState.MAXIMIZED_OVERLAYED">
<td><h3 id="StoryVisualState.MAXIMIZED_OVERLAYED" class="add-link hide-from-toc">MAXIMIZED_OVERLAYED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### SurfaceArrangement [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SurfaceArrangement data-text="SurfaceArrangement"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/surface.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/surface.fidl;l=26)*
<p>Expresses arrangement type.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SurfaceArrangement.NONE">
<td><h3 id="SurfaceArrangement.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>No arrangement specified.</p>
</td>
        </tr>
        <tr id="SurfaceArrangement.COPRESENT">
<td><h3 id="SurfaceArrangement.COPRESENT" class="add-link hide-from-toc">COPRESENT</h3></td>
            <td><code>1</code></td>
            <td><p>Desire to present simultaneously.</p>
</td>
        </tr>
        <tr id="SurfaceArrangement.SEQUENTIAL">
<td><h3 id="SurfaceArrangement.SEQUENTIAL" class="add-link hide-from-toc">SEQUENTIAL</h3></td>
            <td><code>2</code></td>
            <td><p>The parent prefers to not be presented simultaneously with its child.
(The child may still become part of a simultaneous presentation depending
on the relationships between it and subsequently added surfaces).</p>
</td>
        </tr>
        <tr id="SurfaceArrangement.ONTOP">
<td><h3 id="SurfaceArrangement.ONTOP" class="add-link hide-from-toc">ONTOP</h3></td>
            <td><code>3</code></td>
            <td><p>Place this surface on top of and obscuring the parent surface. This is a
complete replacement, not a modal or inset presentation.</p>
</td>
        </tr>
</table>

### SurfaceDependency [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SurfaceDependency data-text="SurfaceDependency"}
Type: <code>uint32</code>

*Defined in [fuchsia.modular/surface.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/surface.fidl;l=44)*
<p>Links surface dismissal.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SurfaceDependency.NONE">
<td><h3 id="SurfaceDependency.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>No dependency specified.</p>
</td>
        </tr>
        <tr id="SurfaceDependency.DEPENDENT">
<td><h3 id="SurfaceDependency.DEPENDENT" class="add-link hide-from-toc">DEPENDENT</h3></td>
            <td><code>1</code></td>
            <td><p>Child is dependent on parent.
If parent is dismissed, child is dismissed as well.</p>
</td>
        </tr>
</table>


## **TABLES**

### ActionDisplay  {#ActionDisplay data-text="ActionDisplay"}


*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=48)*
<p>Defines how a suggestion of an action will be presented.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ActionDisplay.display_info">
<td><h3 id="ActionDisplay.display_info" class="add-link hide-from-toc">1</h3></td>
            <td><code>display_info</code></td>
            <td>
                <code><a class='link' href='#DisplayInfo'>DisplayInfo</a></code>
            </td>
            <td><p>Defines presentation fields for a suggestion. The string:MAX fields might be
templated and will be filled from data in <code>parameter_mapping</code>.
For example: &quot;Listen to $artistName&quot;</p>
</td>
        </tr>
        <tr id="ActionDisplay.parameter_mapping">
<td><h3 id="ActionDisplay.parameter_mapping" class="add-link hide-from-toc">2</h3></td>
            <td><code>parameter_mapping</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ParameterMapping'>ParameterMapping</a>&gt;</code>
            </td>
            <td><p>Fields to be replaced in the given <code>display_info</code> templated strings.
In the example above, we would map name=artistName to the intent field
artist.name where artist is the intent parameter name and name a field
of it.</p>
</td>
        </tr>
</table>

### AgentServiceRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AgentServiceRequest data-text="AgentServiceRequest"}


*Defined in [fuchsia.modular/component_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/component_context.fidl;l=43)*
<p>Used by ComponentContext.ConnectToAgentService</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AgentServiceRequest.service_name">
<td><h3 id="AgentServiceRequest.service_name" class="add-link hide-from-toc">1</h3></td>
            <td><code>service_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the requested service.</p>
</td>
        </tr>
        <tr id="AgentServiceRequest.channel">
<td><h3 id="AgentServiceRequest.channel" class="add-link hide-from-toc">2</h3></td>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td><p>The channel that will be used to communicate with the requested service.</p>
</td>
        </tr>
        <tr id="AgentServiceRequest.handler">
<td><h3 id="AgentServiceRequest.handler" class="add-link hide-from-toc">3</h3></td>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
            <td><p>The component URL of the Agent that is to provide the specified service.
If no handler is specified, the framework will perform resolution to
find an appropriate handler.</p>
</td>
        </tr>
        <tr id="AgentServiceRequest.agent_controller">
<td><h3 id="AgentServiceRequest.agent_controller" class="add-link hide-from-toc">4</h3></td>
            <td><code>agent_controller</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#AgentController'>AgentController</a>&gt;</code>
            </td>
            <td><p>The AgentController handle is optional. If provided, the channel
will be kept open until the agent providing <code>service_name</code> is terminated.</p>
</td>
        </tr>
</table>

### DisplayInfo  {#DisplayInfo data-text="DisplayInfo"}


*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=62)*
<p>Presentation information about the suggestion.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DisplayInfo.title">
<td><h3 id="DisplayInfo.title" class="add-link hide-from-toc">1</h3></td>
            <td><code>title</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The title of the suggestion.</p>
</td>
        </tr>
        <tr id="DisplayInfo.subtitle">
<td><h3 id="DisplayInfo.subtitle" class="add-link hide-from-toc">2</h3></td>
            <td><code>subtitle</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A subtitle for the suggestion.</p>
</td>
        </tr>
        <tr id="DisplayInfo.icon">
<td><h3 id="DisplayInfo.icon" class="add-link hide-from-toc">3</h3></td>
            <td><code>icon</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A url from which to fetch the icon of the suggestion.</p>
</td>
        </tr>
</table>

### ModuleData [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ModuleData data-text="ModuleData"}


*Defined in [fuchsia.modular/module_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_data.fidl;l=9)*
<p>Information about a Module instance in a story.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ModuleData.module_url">
<td><h3 id="ModuleData.module_url" class="add-link hide-from-toc">1</h3></td>
            <td><code>module_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The URL of the Module binary.</p>
</td>
        </tr>
        <tr id="ModuleData.module_path">
<td><h3 id="ModuleData.module_path" class="add-link hide-from-toc">2</h3></td>
            <td><code>module_path</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The named path leading up to this Module instance. The last name in this
array is the name by which the Module was started by the parent Module
instance calling StartModule().</p>
</td>
        </tr>
        <tr id="ModuleData.">
<td><h3 id="ModuleData." class="add-link hide-from-toc">3</h3></td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="ModuleData.module_source">
<td><h3 id="ModuleData.module_source" class="add-link hide-from-toc">4</h3></td>
            <td><code>module_source</code></td>
            <td>
                <code><a class='link' href='#ModuleSource'>ModuleSource</a></code>
            </td>
            <td><p>The way in which this Module instance was first started in the story,
either by request from another Module instance (INTERNAL) or by request
from outside the story (i.e. by suggestion from an agent - EXTERNAL).</p>
</td>
        </tr>
        <tr id="ModuleData.surface_relation">
<td><h3 id="ModuleData.surface_relation" class="add-link hide-from-toc">5</h3></td>
            <td><code>surface_relation</code></td>
            <td>
                <code><a class='link' href='#SurfaceRelation'>SurfaceRelation</a></code>
            </td>
            <td><p>The <code>surface_relation</code> that was used to start this Module instance with.
The same is used when re-inflating the Module instance when the story is
resumed. A SurfaceRelation value of null represents an embedded Module
instance (started by EmbedModule()) that is not managed by the story shell.</p>
</td>
        </tr>
        <tr id="ModuleData.module_deleted">
<td><h3 id="ModuleData.module_deleted" class="add-link hide-from-toc">6</h3></td>
            <td><code>module_deleted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if this module was removed from its story either through
ModuleController.Stop() or ModuleContext.RemoveSelfFromStory().</p>
</td>
        </tr>
        <tr id="ModuleData.intent">
<td><h3 id="ModuleData.intent" class="add-link hide-from-toc">7</h3></td>
            <td><code>intent</code></td>
            <td>
                <code><a class='link' href='#Intent'>Intent</a></code>
            </td>
            <td><p>The intent that was issued to start add this Module instance to the story.
Some Module instances may have been added not by an Intent, for example as
the initial module of a story. For those the field may be null.</p>
<p>TODO(thatguy,mesch): This field should now always be set, so make it
required once the framework is cleaned up enough to guarantee this
statement.</p>
</td>
        </tr>
        <tr id="ModuleData.is_embedded">
<td><h3 id="ModuleData.is_embedded" class="add-link hide-from-toc">8</h3></td>
            <td><code>is_embedded</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, this module was started by a parent module using
ModuleContext.EmbedModule(), and its view is not managed by the
StoryShell.</p>
</td>
        </tr>
        <tr id="ModuleData.annotations">
<td><h3 id="ModuleData.annotations" class="add-link hide-from-toc">9</h3></td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[100]</code>
            </td>
            <td><p>Collection of user-defined key-value attributes that describe this surface (module).</p>
<p>The <code>Annotation.value</code> field of each <code>Annotation</code> is always set.</p>
</td>
        </tr>
        <tr id="ModuleData.additional_services">
<td><h3 id="ModuleData.additional_services" class="add-link hide-from-toc">10</h3></td>
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList'>ServiceList</a></code>
            </td>
            <td><p>Services passed to the module.</p>
<p>This is only set for modules that represent elements.</p>
</td>
        </tr>
</table>

### ParameterMapping  {#ParameterMapping data-text="ParameterMapping"}


*Defined in [fuchsia.modular/module_manifest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/module_manifest.fidl;l=74)*
<p>Defines pairs that will be replaced in the DisplayInfo.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ParameterMapping.name">
<td><h3 id="ParameterMapping.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the variable to be replaced in the template.</p>
</td>
        </tr>
        <tr id="ParameterMapping.parameter_property">
<td><h3 id="ParameterMapping.parameter_property" class="add-link hide-from-toc">2</h3></td>
            <td><code>parameter_property</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The path in the intent parameter to get that name.
<code>PARAMETER_PROPERTY</code> = string:MAX | string:MAX . <code>PARAMETER_PROPERTY</code>
The first string:MAX in the dot-separated string:MAX is the name of the intent
parameter and the following are nested subfields.</p>
</td>
        </tr>
</table>

### StoryInfo2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StoryInfo2 data-text="StoryInfo2"}


*Defined in [fuchsia.modular/story_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_info.fidl;l=29)*
<p>Information about a story as provided to the SessionShell.
For transition purposes only.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="StoryInfo2.id">
<td><h3 id="StoryInfo2.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The ID of the Story, used to reference it in method arguments.</p>
</td>
        </tr>
        <tr id="StoryInfo2.last_focus_time">
<td><h3 id="StoryInfo2.last_focus_time" class="add-link hide-from-toc">2</h3></td>
            <td><code>last_focus_time</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Wallclock time when the story was last focused. A UTC time in
nanoseconds since UNIX epoch (1970-01-01 00:00).</p>
<p>A value of zero means the story has never been focused.</p>
</td>
        </tr>
        <tr id="StoryInfo2.annotations">
<td><h3 id="StoryInfo2.annotations" class="add-link hide-from-toc">3</h3></td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[100]</code>
            </td>
            <td><p>Collection of user-defined key-value attributes that describe
this story.</p>
<p>The <code>Annotation.value</code> field of each <code>Annotation</code> is always set.</p>
</td>
        </tr>
</table>

### SurfaceInfo2 [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SurfaceInfo2 data-text="SurfaceInfo2"}


*Defined in [fuchsia.modular/story_shell.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_shell.fidl;l=131)*
<p>Contains metadata for a Surface.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SurfaceInfo2.parent_id">
<td><h3 id="SurfaceInfo2.parent_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>parent_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>ID of the view that is parent of this Surface.</p>
</td>
        </tr>
        <tr id="SurfaceInfo2.surface_relation">
<td><h3 id="SurfaceInfo2.surface_relation" class="add-link hide-from-toc">2</h3></td>
            <td><code>surface_relation</code></td>
            <td>
                <code><a class='link' href='#SurfaceRelation'>SurfaceRelation</a></code>
            </td>
            <td><p>The relationship between the parent Surface and this new Surface. Used
for layout optimization.</p>
</td>
        </tr>
        <tr id="SurfaceInfo2.module_manifest">
<td><h3 id="SurfaceInfo2.module_manifest" class="add-link hide-from-toc">3</h3></td>
            <td><code>module_manifest</code></td>
            <td>
                <code><a class='link' href='#ModuleManifest'>ModuleManifest</a></code>
            </td>
            <td><p>Information about the module populates the view.</p>
</td>
        </tr>
        <tr id="SurfaceInfo2.module_source">
<td><h3 id="SurfaceInfo2.module_source" class="add-link hide-from-toc">4</h3></td>
            <td><code>module_source</code></td>
            <td>
                <code><a class='link' href='#ModuleSource'>ModuleSource</a></code>
            </td>
            <td><p>How the Surface was generated. By an action internal to the story or by
an external action.</p>
</td>
        </tr>
        <tr id="SurfaceInfo2.annotations">
<td><h3 id="SurfaceInfo2.annotations" class="add-link hide-from-toc">5</h3></td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[100]</code>
            </td>
            <td><p>Collection of user-defined key-value attributes that describe this surface (module).</p>
<p>The <code>Annotation.value</code> field of each <code>Annotation</code> is always set.</p>
</td>
        </tr>
        <tr id="SurfaceInfo2.view_ref">
<td><h3 id="SurfaceInfo2.view_ref" class="add-link hide-from-toc">6</h3></td>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
            <td><p>The view ref associated with the surface, if one is present.</p>
</td>
        </tr>
</table>


## **UNIONS**

### AnnotationValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AnnotationValue data-text="AnnotationValue"}
*Defined in [fuchsia.modular/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=51)*
<p>The value of a <a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#Annotation'>Annotation</a>.</p>
<p>The actual field used depends on the type of annotation, which is
user-defined, and not enforced by the framework.</p>
<p>The size of <code>buffer</code> is limited to
<code>MAX_ANNOTATION_VALUE_BUFFER_LENGTH_BYTES</code> bytes.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="AnnotationValue.text">
<td><h3 id="AnnotationValue.text" class="add-link hide-from-toc">1</h3></td>
            <td><code>text</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
        </tr>
        <tr id="AnnotationValue.bytes">
<td><h3 id="AnnotationValue.bytes" class="add-link hide-from-toc">2</h3></td>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1024]</code>
            </td>
            <td></td>
        </tr>
        <tr id="AnnotationValue.buffer">
<td><h3 id="AnnotationValue.buffer" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
        </tr>
</table>

### IntentParameterData [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#IntentParameterData data-text="IntentParameterData"}
*Defined in [fuchsia.modular/intent.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/intent.fidl;l=39)*
<p>NON-FUNCTIONAL: <code>IntentParameterData</code> is no longer supported but must remain defined for
<code>IntentParameter</code>'s ABI compatibility.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="IntentParameterData.entity_reference">
<td><h3 id="IntentParameterData.entity_reference" class="add-link hide-from-toc">1</h3></td>
            <td><code>entity_reference</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Set this if you already have an Entity reference at runtime.
Entity.getTypes() will be used to set the constraints for this noun during
resolution.</p>
</td>
        </tr>
        <tr id="IntentParameterData.json">
<td><h3 id="IntentParameterData.json" class="add-link hide-from-toc">2</h3></td>
            <td><code>json</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>Set this if you have structured JSON data. Values typically are a JSON
object with a &quot;@type&quot; attribute and other associated data.  TODO(thatguy):
We need to decide if we want to keep this in place, or deprecate this
eventually and move entirely to using Entity references.</p>
<p>DEPRECATED: Use <code>entity_reference</code>.</p>
</td>
        </tr>
        <tr id="IntentParameterData.entity_type">
<td><h3 id="IntentParameterData.entity_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>entity_type</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Set this if you want to explicitly define this noun's allowed types. This
is also useful in the cases where the noun has a 'direction' of type
'output', and you wish to set the allowable output types from the Module
(see docs/modular/manifests/action_template.md for a definition of
'direction').</p>
<p>Only one entry in <code>entity_type</code> must match the constraint specified by
the Module for the constraint to be considered satisfied.</p>
</td>
        </tr>
</table>

### StoryCommand [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StoryCommand data-text="StoryCommand"}
*Defined in [fuchsia.modular/story_command.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_command.fidl;l=14)*
<p>StoryCommands are POD structures that describe the set of operations that
can be performed on a story by components outside the modular framework. All commands are:</p>
<p>(1) Scoped to a single story
(2) Idempotent: issuing the same command twice yields the same result
(3) Symmetrical with observation: the same structures are used to describe
operations to watchers of a story (through SessionWatcher) as are used
to control a story.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StoryCommand.">
<td><h3 id="StoryCommand." class="add-link hide-from-toc">1</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryCommand.add_mod">
<td><h3 id="StoryCommand.add_mod" class="add-link hide-from-toc">2</h3></td>
            <td><code>add_mod</code></td>
            <td>
                <code><a class='link' href='#AddMod'>AddMod</a></code>
            </td>
            <td><p>Adds a Mod.</p>
</td>
        </tr>
        <tr id="StoryCommand.remove_mod">
<td><h3 id="StoryCommand.remove_mod" class="add-link hide-from-toc">3</h3></td>
            <td><code>remove_mod</code></td>
            <td>
                <code><a class='link' href='#RemoveMod'>RemoveMod</a></code>
            </td>
            <td><p>Removes an existing Mod.</p>
</td>
        </tr>
        <tr id="StoryCommand.">
<td><h3 id="StoryCommand." class="add-link hide-from-toc">4</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryCommand.">
<td><h3 id="StoryCommand." class="add-link hide-from-toc">5</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryCommand.">
<td><h3 id="StoryCommand." class="add-link hide-from-toc">6</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
</table>

### StoryController_Annotate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StoryController_Annotate_Result data-text="StoryController_Annotate_Result"}
*Defined in [fuchsia.modular/story_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/story_controller.fidl;l=47)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StoryController_Annotate_Result.response">
<td><h3 id="StoryController_Annotate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StoryController_Annotate_Response'>StoryController_Annotate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryController_Annotate_Result.err">
<td><h3 id="StoryController_Annotate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StoryPuppetMaster_Annotate_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#StoryPuppetMaster_Annotate_Result data-text="StoryPuppetMaster_Annotate_Result"}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=107)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StoryPuppetMaster_Annotate_Result.response">
<td><h3 id="StoryPuppetMaster_Annotate_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StoryPuppetMaster_Annotate_Response'>StoryPuppetMaster_Annotate_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryPuppetMaster_Annotate_Result.err">
<td><h3 id="StoryPuppetMaster_Annotate_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### StoryPuppetMaster_WatchAnnotations_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StoryPuppetMaster_WatchAnnotations_Result data-text="StoryPuppetMaster_WatchAnnotations_Result"}
*Defined in [fuchsia.modular/puppet_master.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/puppet_master.fidl;l=116)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="StoryPuppetMaster_WatchAnnotations_Result.response">
<td><h3 id="StoryPuppetMaster_WatchAnnotations_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StoryPuppetMaster_WatchAnnotations_Response'>StoryPuppetMaster_WatchAnnotations_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="StoryPuppetMaster_WatchAnnotations_Result.err">
<td><h3 id="StoryPuppetMaster_WatchAnnotations_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ANNOTATIONS_PER_MODULE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=21">MAX_ANNOTATIONS_PER_MODULE</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of annotations on a single module.</p>
</td>
        </tr>
        <tr id="MAX_ANNOTATIONS_PER_STORY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=18">MAX_ANNOTATIONS_PER_STORY</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of annotations on a single story.</p>
</td>
        </tr>
        <tr id="MAX_ANNOTATIONS_PER_UPDATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=26">MAX_ANNOTATIONS_PER_UPDATE</a></td>
                <td>
                    <code>50</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of annotations that can be passed to either method
Annotate() AnnotateModule() in fuchsia.modular protocols that support
annotations.</p>
</td>
        </tr>
        <tr id="MAX_ANNOTATION_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=29">MAX_ANNOTATION_KEY_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of <a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#AnnotationKey'>AnnotationKey</a>.</p>
</td>
        </tr>
        <tr id="MAX_ANNOTATION_VALUE_BUFFER_LENGTH_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=39">MAX_ANNOTATION_VALUE_BUFFER_LENGTH_BYTES</a></td>
                <td>
                    <code>102400</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the <a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#AnnotationValue.buffer'>AnnotationValue.buffer</a> field, in
bytes.</p>
<p>Does not apply to other fields; see <a class='link' href='#MAX_ANNOTATION_VALUE_LENGTH'>MAX_ANNOTATION_VALUE_LENGTH</a>.</p>
</td>
        </tr>
        <tr id="MAX_ANNOTATION_VALUE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=33">MAX_ANNOTATION_VALUE_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of <a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#AnnotationValue'>AnnotationValue</a> fields:
<code>text</code> and <code>bytes</code>.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AnnotationKey">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular/annotation.fidl;l=42">AnnotationKey</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_ANNOTATION_KEY_LENGTH'>MAX_ANNOTATION_KEY_LENGTH</a></code>]</td>
            <td><p>An identifier for an <a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#Annotation'>Annotation</a>.</p>
</td>
        </tr>
</table>
