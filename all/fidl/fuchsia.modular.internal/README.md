<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.modular.internal



## **PROTOCOLS**

## BasemgrDebug {#BasemgrDebug}
*Defined in [fuchsia.modular.internal/basemgr_debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.internal/basemgr_debug.fidl;l=9)*

<p>A debug interface exposed by <code>basemgr</code> to allow developer tools to control
state within the <code>basemgr</code> process.</p>


### RestartSession {#BasemgrDebug.RestartSession}

<p>Restarts the current session.</p>
<p>If the original session was started with a random session ID the new
session will use a different random ID. If the original session was
started with a stable ID the new session will use the same ID.</p>
<p>The restarted session will use the same configuration as the
current session.</p>
<p>If no session is running, does nothing.</p>


#### Request {#BasemgrDebug.RestartSession_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BasemgrDebug.RestartSession_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Shutdown {#BasemgrDebug.Shutdown}

<p>Kills the running instance of basemgr.</p>
<p>Closes the channel with ZX_OK after successful shutdown.</p>


#### Request {#BasemgrDebug.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StartSessionWithRandomId {#BasemgrDebug.StartSessionWithRandomId}

<p>Starts a new session using a randomly generated session ID.</p>
<p>This has no effect if a session is already running.</p>


#### Request {#BasemgrDebug.StartSessionWithRandomId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## SessionContext {#SessionContext}
*Defined in [fuchsia.modular.internal/sessionmgr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.internal/sessionmgr.fidl;l=34)*

<p>This interface is provided by basemgr to <code>Sessionmgr</code>.</p>


### GetPresentation {#SessionContext.GetPresentation}



#### Request {#SessionContext.GetPresentation_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>presentation</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#Presentation'>Presentation</a>&gt;</code>
            </td>
        </tr></table>



### Restart {#SessionContext.Restart}

<p>Restarts the session.</p>


#### Request {#SessionContext.Restart_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### RestartDueToCriticalFailure {#SessionContext.RestartDueToCriticalFailure}

<p>Restarts the session due to an unrecoverable error. This may reboot the
device.</p>


#### Request {#SessionContext.RestartDueToCriticalFailure_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Sessionmgr {#Sessionmgr}
*Defined in [fuchsia.modular.internal/sessionmgr.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.internal/sessionmgr.fidl;l=13)*

<p>The basemgr application (there is no <code>Basemgr</code> service) requests
an instance of this service in order to launch and display a <code>Sessionmgr</code>.</p>


### Initialize {#Sessionmgr.Initialize}

<p>Launches a sessionmgr instance identified by a unique device-local
<code>session_id</code>. The uniqueness of <code>session_id</code> must be guaranteed by the
caller, because <code>sessionmgr</code> creates an Environment namespace with the
given <code>session_id</code>, and this will crash if we try to create an
environment with a pre-existing name, because the services sessionmgr
tries to access won't be available.</p>


#### Request {#Sessionmgr.Initialize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>session_context</code></td>
            <td>
                <code><a class='link' href='#SessionContext'>SessionContext</a></code>
            </td>
        </tr><tr>
            <td><code>additional_services_for_agents</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList'>ServiceList</a></code>
            </td>
        </tr><tr>
            <td><code>view_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewToken'>ViewToken</a></code>
            </td>
        </tr><tr>
            <td><code>control_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRefControl'>ViewRefControl</a></code>
            </td>
        </tr><tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### StoryData [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StoryData data-text="StoryData"}


*Defined in [fuchsia.modular.internal/story_data.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.internal/story_data.fidl;l=10)*

<p>Metadata and summary information about a single story.  Does not contain the
data necessary to run a story: see story_model.fidl for that.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="StoryData.story_info">
            <td>1</td>
            <td><code>story_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#StoryInfo2'>StoryInfo2</a></code>
            </td>
            <td><p>Metadata available to the SessionShell.</p>

</td>
        </tr><tr id="StoryData.story_name">
            <td>2</td>
            <td><code>story_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A client-supplied name for this story.</p>

</td>
        </tr><tr id="StoryData.story_options">
            <td>3</td>
            <td><code>story_options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.modular/'>fuchsia.modular</a>/<a class='link' href='../fuchsia.modular/#StoryOptions'>StoryOptions</a></code>
            </td>
            <td><p>Story metadata and configuration.</p>

</td>
        </tr><tr id="StoryData.story_page_id">
            <td>4</td>
            <td><code>story_page_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Page id on the user's ledger which stores story information.</p>

</td>
        </tr></table>









