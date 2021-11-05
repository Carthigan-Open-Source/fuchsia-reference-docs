<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.modular.session



## **PROTOCOLS**

## Launcher {#Launcher}
*Defined in [fuchsia.modular.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/launcher.fidl;l=13)*

<p>A protocol used to launch sessionmgr.</p>
<p>basemgr serves this protocol to session components.</p>


### LaunchSessionmgr {#Launcher.LaunchSessionmgr}

<p>Launches an instance of sessionmgr with the given Modular configuration.</p>
<p>|config| should contain all configuration necessary for starting a
session. When LaunchSessionmgr is called, basemgr uses only |config| to
configure the session. It does not use any fields from its startup
configuration (/config(_override)/data/startup.config).</p>
<p>|config| cannot include a session launcher component.</p>
<p>If sessionmgr is already running, it will be stopped and restarted with
the new configuration.</p>
<p>On error, the protocol channel is closed with:</p>
<ul>
<li>
<p><code>ZX_ERR_INVALID_ARGS</code>: |config| is invalid, could not be read, or
includes a session launcher component.</p>
</li>
<li>
<p><code>ZX_ERR_BAD_STATE</code>: The session cannot be launched because
basemgr is shutting down.</p>
</li>
<li>
<p><code>config</code> Modular configuration serialized as UTF-8 JSON</p>
</li>
</ul>


#### Request {#Launcher.LaunchSessionmgr_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>



### LaunchSessionmgrWithServices {#Launcher.LaunchSessionmgrWithServices}

<p>Launches an instance of sessionmgr with the given Modular configuration and
a list of services to be provided to agents in
ModularConfig.sessionmgr_config.session_agents and .startup_agents.</p>
<p>|additional_services.host_directory| is required. The channel will close with
ZX_ERR_INVALID_ARGS if not present.</p>


#### Request {#Launcher.LaunchSessionmgrWithServices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr><tr>
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList'>ServiceList</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### AgentServiceIndexEntry  {#AgentServiceIndexEntry data-text="AgentServiceIndexEntry"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=147)*

<p>A service and the URL of the agent known to provide that service.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AgentServiceIndexEntry.service_name">
            <td>1</td>
            <td><code>service_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The service name.</p>

</td>
        </tr><tr id="AgentServiceIndexEntry.agent_url">
            <td>2</td>
            <td><code>agent_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
            <td><p>The fuchsia component url for agent.</p>

</td>
        </tr></table>

### AppConfig  {#AppConfig data-text="AppConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=138)*

<p>Used to pass around configuration references to apps such as base shell,
session shell, story shell, and agents.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AppConfig.url">
            <td>1</td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The fuchsia package url for app.</p>

</td>
        </tr><tr id="AppConfig.args">
            <td>2</td>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The arguments for the app.</p>

</td>
        </tr></table>

### BaseShellConfig  {#BaseShellConfig data-text="BaseShellConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=46)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="BaseShellConfig.app_config">
            <td>1</td>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
            <td><p>Contains the fuchsia package url and arguments to pass to the shell.</p>

</td>
        </tr><tr id="BaseShellConfig.keep_alive_after_login">
            <td>2</td>
            <td><code>keep_alive_after_login</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to true, the base shell is kept alive after a log in. This is
used for testing because current integration tests expect base shell
to always be running.
Optional, if absent presumed to be false.</p>

</td>
        </tr></table>

### BasemgrConfig  {#BasemgrConfig data-text="BasemgrConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=12)*

<p>Descriptions and defaults for these configurations are echoed in
<a href="https://fuchsia.dev/fuchsia-src/concepts/modular/guide/config">modular config guide</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="BasemgrConfig.enable_cobalt">
            <td>1</td>
            <td><code>enable_cobalt</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to false, Cobalt statistics are disabled.
Default: true</p>

</td>
        </tr><tr id="BasemgrConfig.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="BasemgrConfig.use_session_shell_for_story_shell_factory">
            <td>3</td>
            <td><code>use_session_shell_for_story_shell_factory</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Create story shells through StoryShellFactory exposed by the session
shell instead of creating separate story shell components. When set,
<code>story_shell_url</code> and any story shell args are ignored.
Default: false</p>

</td>
        </tr><tr id="BasemgrConfig.base_shell">
            <td>4</td>
            <td><code>base_shell</code></td>
            <td>
                <code><a class='link' href='#BaseShellConfig'>BaseShellConfig</a></code>
            </td>
            <td><p>Launch configurations specific to base shell.</p>

</td>
        </tr><tr id="BasemgrConfig.session_shell_map">
            <td>5</td>
            <td><code>session_shell_map</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SessionShellMapEntry'>SessionShellMapEntry</a>&gt;</code>
            </td>
            <td><p>A map of launch configurations specific to session shells.</p>

</td>
        </tr><tr id="BasemgrConfig.story_shell">
            <td>6</td>
            <td><code>story_shell</code></td>
            <td>
                <code><a class='link' href='#StoryShellConfig'>StoryShellConfig</a></code>
            </td>
            <td><p>Launch configurations specific to story shell.</p>

</td>
        </tr><tr id="BasemgrConfig.">
            <td>7</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="BasemgrConfig.session_launcher">
            <td>8</td>
            <td><code>session_launcher</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
            <td><p>Launch configuration for a session launcher component.</p>
<p>If specified, this component is started instead of sessionmgr,
and all other configuration fields are ignored, except <code>enable_cobalt</code>.</p>
<p>The session launcher component can then use the <code>Launcher</code> protocol
to launch sessionmgr with a particular configuration.</p>

</td>
        </tr></table>

### ModularConfig  {#ModularConfig data-text="ModularConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=156)*

<p>Contains the configurations for the modular framework components.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ModularConfig.basemgr_config">
            <td>1</td>
            <td><code>basemgr_config</code></td>
            <td>
                <code><a class='link' href='#BasemgrConfig'>BasemgrConfig</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ModularConfig.sessionmgr_config">
            <td>2</td>
            <td><code>sessionmgr_config</code></td>
            <td>
                <code><a class='link' href='#SessionmgrConfig'>SessionmgrConfig</a></code>
            </td>
            <td>
</td>
        </tr></table>

### SessionShellConfig  {#SessionShellConfig data-text="SessionShellConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=65)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SessionShellConfig.app_config">
            <td>1</td>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
            <td><p>Contains the fuchsia package url and arguments to pass to the shell.</p>

</td>
        </tr><tr id="SessionShellConfig.display_usage">
            <td>2</td>
            <td><code>display_usage</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#DisplayUsage'>DisplayUsage</a></code>
            </td>
            <td><p>The display usage policy for this session shell.</p>
<p>Optional, if absent presumed to be <a class='link' href='../fuchsia.ui.policy/'>fuchsia.ui.policy</a>/<a class='link' href='../fuchsia.ui.policy/#DisplayUsage.UNKNOWN'>DisplayUsage.UNKNOWN</a>.</p>

</td>
        </tr><tr id="SessionShellConfig.screen_height">
            <td>3</td>
            <td><code>screen_height</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The screen height in millimeters for the session shell's display.</p>
<p>Optional, if absent presumed to be full screen.</p>

</td>
        </tr><tr id="SessionShellConfig.screen_width">
            <td>4</td>
            <td><code>screen_width</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The screen width in millimeters for the session shell's display.</p>
<p>Optional, if absent presumed to be full screen.</p>

</td>
        </tr></table>

### SessionShellMapEntry  {#SessionShellMapEntry data-text="SessionShellMapEntry"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=57)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SessionShellMapEntry.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The name of the session shell represented by its url.</p>

</td>
        </tr><tr id="SessionShellMapEntry.config">
            <td>2</td>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#SessionShellConfig'>SessionShellConfig</a></code>
            </td>
            <td><p>The launch configurations for the session shell.</p>

</td>
        </tr></table>

### SessionmgrConfig  {#SessionmgrConfig data-text="SessionmgrConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=90)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SessionmgrConfig.">
            <td>1</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SessionmgrConfig.enable_cobalt">
            <td>2</td>
            <td><code>enable_cobalt</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to false, Cobalt statistics are disabled. This is used for
testing.
Default: true</p>

</td>
        </tr><tr id="SessionmgrConfig.reserved">
            <td>3</td>
            <td><code>reserved</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="SessionmgrConfig.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SessionmgrConfig.startup_agents">
            <td>5</td>
            <td><code>startup_agents</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of fuchsia package urls that specify which agents to launch at
startup.</p>

</td>
        </tr><tr id="SessionmgrConfig.session_agents">
            <td>6</td>
            <td><code>session_agents</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of fuchsia package urls that specify which agents to launch at
startup with PuppetMaster and FocusProvider services.</p>

</td>
        </tr><tr id="SessionmgrConfig.story_shell_url">
            <td>7</td>
            <td><code>story_shell_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The fuchsia package url for which story shell to use.</p>

</td>
        </tr><tr id="SessionmgrConfig.component_args">
            <td>8</td>
            <td><code>component_args</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AppConfig'>AppConfig</a>&gt;</code>
            </td>
            <td><p>A map of agents to the arguments they should be started with.</p>

</td>
        </tr><tr id="SessionmgrConfig.">
            <td>9</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SessionmgrConfig.agent_service_index">
            <td>10</td>
            <td><code>agent_service_index</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AgentServiceIndexEntry'>AgentServiceIndexEntry</a>&gt;</code>
            </td>
            <td><p>A list of services mapped to the component URL that serves it.
Valid components to specify here are agents or the session shell.
Services listed here are available in the incoming namespaces for
modules, shells, and agents.</p>

</td>
        </tr><tr id="SessionmgrConfig.restart_session_on_agent_crash">
            <td>11</td>
            <td><code>restart_session_on_agent_crash</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of agent URLs that will cause the session to be restarted
when they terminate. If an agent is not in this list, sessionmgr will
restart it individually, preserving the session.</p>
<p>The session shell is automatically added to this list.</p>

</td>
        </tr><tr id="SessionmgrConfig.disable_agent_restart_on_crash">
            <td>12</td>
            <td><code>disable_agent_restart_on_crash</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If set to true, disables any automatic agent restarts when an agent is
observed to have crashed.</p>

</td>
        </tr></table>

### StoryShellConfig  {#StoryShellConfig data-text="StoryShellConfig"}


*Defined in [fuchsia.modular.session/modular_config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.modular.session/modular_config.fidl;l=85)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StoryShellConfig.app_config">
            <td>1</td>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
            <td><p>Contains the fuchsia package url and arguments to pass to the shell.</p>

</td>
        </tr></table>









