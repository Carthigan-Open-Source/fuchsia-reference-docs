[TOC]

# fuchsia.component.internal








## **TABLES**

### Config {#Config}


*Defined in [fuchsia.component.internal/config.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component.internal/config.fidl#14)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Config.debug">
            <td>1</td>
            <td><code>debug</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component manager will be in debug mode. In this mode, component manager
provides the <code>BlockingEventSource</code> protocol and exposes this protocol. Component
manager will not start until it is resumed by a call to
<code>BlockingEventSource.StartComponentTree</code>.</p>
<p>This is done so that an external component (say an integration test) can subscribe
to events before the root component has started.</p>
</td>
        </tr><tr id="Config.list_children_batch_size">
            <td>2</td>
            <td><code>list_children_batch_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>How many children, maximum, are returned by a call to <code>Realm.ChildIterator.next()</code>.</p>
</td>
        </tr><tr id="Config.security_policy">
            <td>3</td>
            <td><code>security_policy</code></td>
            <td>
                <code><a class='link' href='#SecurityPolicy'>SecurityPolicy</a></code>
            </td>
            <td><p>Security policy configuration.</p>
</td>
        </tr><tr id="Config.namespace_capabilities">
            <td>4</td>
            <td><code>namespace_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#CapabilityDecl'>CapabilityDecl</a>&gt;</code>
            </td>
            <td><p>Capabilities offered from component manager's namespace.</p>
</td>
        </tr><tr id="Config.use_builtin_process_launcher">
            <td>5</td>
            <td><code>use_builtin_process_launcher</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component_manager will serve an instance of fuchsia.process.Launcher and use this
launcher for the built-in ELF component runner. The root component can additionally
use and/or offer this service using <code>/builtin/fuchsia.process.Launcher</code> from realm.
This flag exists because the built-in process launcher <em>only</em> works when
component_manager runs under a job that has ZX_POL_NEW_PROCESS set to allow, like the root
job. Otherwise, the component_manager process cannot directly create process through
zx_process_create. When we run component_manager elsewhere, like in test environments, it
has to use the fuchsia.process.Launcher service provided through its namespace instead.</p>
</td>
        </tr><tr id="Config.maintain_utc_clock">
            <td>6</td>
            <td><code>maintain_utc_clock</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component_manager will maintain a UTC kernel clock and vend write handles through
an instance of <code>fuchsia.time.Maintenance</code>. This flag should only be used with the top-level
component_manager.</p>
</td>
        </tr><tr id="Config.num_threads">
            <td>7</td>
            <td><code>num_threads</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of threads to use for running component_manager's executor.
Value defaults to 1.</p>
</td>
        </tr></table>

### JobPolicyAllowlists {#JobPolicyAllowlists}


*Defined in [fuchsia.component.internal/config.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component.internal/config.fidl#60)*

<p>Allowlists for Zircon job policy.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="JobPolicyAllowlists.ambient_mark_vmo_exec">
            <td>1</td>
            <td><code>ambient_mark_vmo_exec</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Absolute monikers for components allowed to be given the ZX_POL_AMBIENT_MARK_VMO_EXEC job
policy.</p>
<p>Components must request this policy by including &quot;job_policy_ambient_mark_vmo_exec: true&quot; in
their CML's <code>program</code> section and must be using the ELF runner.
This is equivalent to the v1 'deprecated-ambient-replace-as-executable' feature.</p>
</td>
        </tr><tr id="JobPolicyAllowlists.main_process_critical">
            <td>2</td>
            <td><code>main_process_critical</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Absolute monikers for components allowed to have their original process marked as critical
to component_manager's job.</p>
<p>Components must request this critical marking by including &quot;main_process_critical: true&quot; in
their CML's <code>program</code> section and must be using the ELF runner.</p>
</td>
        </tr></table>

### SecurityPolicy {#SecurityPolicy}


*Defined in [fuchsia.component.internal/config.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component.internal/config.fidl#54)*

<p>Runtime security policy.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SecurityPolicy.job_policy">
            <td>1</td>
            <td><code>job_policy</code></td>
            <td>
                <code><a class='link' href='#JobPolicyAllowlists'>JobPolicyAllowlists</a></code>
            </td>
            <td><p>Allowlists for Zircon job policy.</p>
</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ALLOWLIST_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component.internal/config.fidl#12">MAX_ALLOWLIST_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum size of the JobPolicyAllowlists entries.
This value is currently set arbitrarily.</p>
</td>
        </tr>
    
</table>



