<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component.internal

<p>The FIDL representation of the component ID Index.</p>
<p>See (component ID index)[//docs/development/components/component_id_index.md]
for documentation on the schema.</p>






## **ENUMS**

### BuiltinBootResolver [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BuiltinBootResolver}
Type: <code>uint8</code>

*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=106)*

<p>The builtin resolver to use for the fuchsia-boot scheme, if any.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BuiltinBootResolver.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>No builtin boot resolver is used.</p>

</td>
        </tr><tr id="BuiltinBootResolver.BOOT">
            <td><code>BOOT</code></td>
            <td><code>2</code></td>
            <td><p>Try to use the /boot directory from the namespace. Typically this is provided
to component manager during initialization of the system.</p>

</td>
        </tr><tr id="BuiltinBootResolver.PKG">
            <td><code>PKG</code></td>
            <td><code>3</code></td>
            <td><p>Try to use the /pkg directory from the namespace. Typically this is provided
to a nested component manager that a part of a test package.</p>

</td>
        </tr></table>

### BuiltinPkgResolver [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BuiltinPkgResolver}
Type: <code>uint8</code>

*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=95)*

<p>The builtin resolver to use for the fuchsia-pkg scheme, if any.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BuiltinPkgResolver.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>No builtin package resolver is used. Products supply a package resolver as a component, or
can opt to not include one at all.</p>

</td>
        </tr><tr id="BuiltinPkgResolver.APPMGR_BRIDGE">
            <td><code>APPMGR_BRIDGE</code></td>
            <td><code>3</code></td>
            <td><p>Try to use the <code>fuchsia.sys.Loader</code> protocol from the namespace, typically this is provided
by <code>appmgr</code>. Test scenarios commonly use this option.</p>

</td>
        </tr></table>

### LogDestination [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LogDestination}
Type: <code>uint8</code>

*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=120)*

<p>Where to log to.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LogDestination.SYSLOG">
            <td><code>SYSLOG</code></td>
            <td><code>1</code></td>
            <td><p>Log to syslog.</p>

</td>
        </tr><tr id="LogDestination.KLOG">
            <td><code>KLOG</code></td>
            <td><code>2</code></td>
            <td><p>Log to klog.</p>

</td>
        </tr></table>

### OutDirContents [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OutDirContents}
Type: <code>uint8</code>

*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=191)*

<p>Determine what content to expose through component manager's outgoing
directory.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OutDirContents.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>Don't expose anything through the outgoing directory.</p>

</td>
        </tr><tr id="OutDirContents.HUB">
            <td><code>HUB</code></td>
            <td><code>2</code></td>
            <td><p>Expose component manager's <code>hub</code> directory.</p>

</td>
        </tr><tr id="OutDirContents.SVC">
            <td><code>SVC</code></td>
            <td><code>3</code></td>
            <td><p>Expose root component's <code>expose/svc</code>.</p>

</td>
        </tr></table>

### RealmBuilderResolverAndRunner [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RealmBuilderResolverAndRunner}
Type: <code>uint8</code>

*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=129)*

<p>If and how the realm builder resolver and runner will be used.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RealmBuilderResolverAndRunner.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>The realm builder resolver and runner are not used.</p>

</td>
        </tr><tr id="RealmBuilderResolverAndRunner.NAMESPACE">
            <td><code>NAMESPACE</code></td>
            <td><code>2</code></td>
            <td><p>The realm builder resolver and runner will be accessed through component
manager's namespace, and made available to the root realm.</p>

</td>
        </tr></table>



## **TABLES**

### AllowlistedDirectory  {#AllowlistedDirectory data-text="AllowlistedDirectory"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=213)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedEvent  {#AllowlistedEvent data-text="AllowlistedEvent"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=215)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedProtocol  {#AllowlistedProtocol data-text="AllowlistedProtocol"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=217)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedResolver  {#AllowlistedResolver data-text="AllowlistedResolver"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=225)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedRunner  {#AllowlistedRunner data-text="AllowlistedRunner"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=223)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedService  {#AllowlistedService data-text="AllowlistedService"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=219)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AllowlistedStorage  {#AllowlistedStorage data-text="AllowlistedStorage"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=221)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### AppmgrMoniker  {#AppmgrMoniker data-text="AppmgrMoniker"}


*Defined in [fuchsia.component.internal/component_id_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/component_id_index.fidl;l=47)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="AppmgrMoniker.url">
            <td>1</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
            <td><p>The component's URL.</p>

</td>
        </tr><tr id="AppmgrMoniker.realm_path">
            <td>2</td>
            <td><code>realm_path</code></td>
            <td>
                <code><a class='link' href='#AppmgrRealmPath'>AppmgrRealmPath</a></code>
            </td>
            <td><p>The path to the appmgr realm where the component runs.</p>

</td>
        </tr><tr id="AppmgrMoniker.transitional_realm_paths">
            <td>3</td>
            <td><code>transitional_realm_paths</code></td>
            <td>
                <code>vector&lt;vector&lt;string&gt;&gt;[64]</code>
            </td>
            <td><p>The component instance's previous realm paths. <code>appmgr</code> will consider
these realms in addition to <code>realm_path</code>. This feature is useful when
moving a component to a new <code>realm_path</code>, but still needing to retain the
previous realm paths. For example, this feature can be used when a
component ID index change and the realm path code change cannot be
submitted atomically.</p>
<p>Optional.</p>

</td>
        </tr></table>

### CapabilityAllowlistEntry  {#CapabilityAllowlistEntry data-text="CapabilityAllowlistEntry"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=229)*

<p>Defines a single capability policy entry in the set of capability policy
allowlists.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityAllowlistEntry.source_moniker">
            <td>1</td>
            <td><code>source_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The <code>source_moniker</code> represents the origin of a capability. The
<code>source_moniker</code> is either an absolute moniker or '&lt;component_manager&gt;'.</p>

</td>
        </tr><tr id="CapabilityAllowlistEntry.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>The source name of this particular capability.</p>

</td>
        </tr><tr id="CapabilityAllowlistEntry.capability">
            <td>3</td>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#AllowlistedCapability'>AllowlistedCapability</a></code>
            </td>
            <td><p>Represents the type of capability that is being restricted along
with any other properties required by a particular capability type.</p>

</td>
        </tr><tr id="CapabilityAllowlistEntry.target_monikers">
            <td>4</td>
            <td><code>target_monikers</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>The set of components, described by either exact absolute monikers, realm, or collection,
that are allowed to use this specific capability.</p>

</td>
        </tr><tr id="CapabilityAllowlistEntry.source">
            <td>5</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#Ref'>Ref</a></code>
            </td>
            <td><p>The original source type of this capability, self or framework.</p>

</td>
        </tr></table>

### CapabilityPolicyAllowlists  {#CapabilityPolicyAllowlists data-text="CapabilityPolicyAllowlists"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=251)*

<p>Defines the total set of capability allowlists. Each
<code>source_moniker</code> + <code>capability</code> pair must be unique in the vector.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityPolicyAllowlists.allowlist">
            <td>1</td>
            <td><code>allowlist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CapabilityAllowlistEntry'>CapabilityAllowlistEntry</a>&gt;[128]</code>
            </td>
            <td>
</td>
        </tr></table>

### ChildPolicyAllowlists  {#ChildPolicyAllowlists data-text="ChildPolicyAllowlists"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=288)*

<p>Allowlists for privileged child options.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildPolicyAllowlists.reboot_on_terminate">
            <td>1</td>
            <td><code>reboot_on_terminate</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Allowlist entry monikers of component instances allowed to have the
<code>on_terminate=REBOOT</code> in their <code>children</code> declaration.</p>

</td>
        </tr></table>

### ComponentIdIndex  {#ComponentIdIndex data-text="ComponentIdIndex"}


*Defined in [fuchsia.component.internal/component_id_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/component_id_index.fidl;l=19)*

<p>Top-level type describing the component ID index.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentIdIndex.appmgr_restrict_isolated_persistent_storage">
            <td>1</td>
            <td><code>appmgr_restrict_isolated_persistent_storage</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>true</code>, <code>appmgr</code> requires components which use
<code>isolated-persistent-storage</code> to list their instance in the index.
Otherwise, they fail to run.  Note that this flag is only used by appmgr,
and is ignored by component_manager.</p>

</td>
        </tr><tr id="ComponentIdIndex.instances">
            <td>2</td>
            <td><code>instances</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InstanceIdEntry'>InstanceIdEntry</a>&gt;[1024]</code>
            </td>
            <td><p>A list of component ID instance entries.</p>
<p>Required, but may be empty.</p>

</td>
        </tr></table>

### Config  {#Config data-text="Config"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=13)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Config.debug">
            <td>1</td>
            <td><code>debug</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component manager will be in debug mode. In this mode, component manager
provides the <code>EventSource</code> protocol and exposes this protocol. Component
manager will not start until it is resumed by a call to
<code>EventSource.StartComponentTree</code>.</p>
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
        </tr><tr id="Config.builtin_capabilities">
            <td>17</td>
            <td><code>builtin_capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sys2/'>fuchsia.sys2</a>/<a class='link' href='../fuchsia.sys2/#CapabilityDecl'>CapabilityDecl</a>&gt;</code>
            </td>
            <td><p>Capabilities offered from component manager as built-in capabilities.</p>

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
If not present, interpreted as 1.</p>

</td>
        </tr><tr id="Config.builtin_pkg_resolver">
            <td>8</td>
            <td><code>builtin_pkg_resolver</code></td>
            <td>
                <code><a class='link' href='#BuiltinPkgResolver'>BuiltinPkgResolver</a></code>
            </td>
            <td><p>Which builtin resolver to use for the fuchsia-pkg scheme.
If not present, interpreted as BuiltinPkgResolver.NONE.</p>

</td>
        </tr><tr id="Config.out_dir_contents">
            <td>9</td>
            <td><code>out_dir_contents</code></td>
            <td>
                <code><a class='link' href='#OutDirContents'>OutDirContents</a></code>
            </td>
            <td><p>Determine what content to expose through the component manager's
outgoing directory.
If not present, interpreted as OutDirContents.NONE.</p>

</td>
        </tr><tr id="Config.root_component_url">
            <td>10</td>
            <td><code>root_component_url</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>URL of the root component to launch. This field is used if the no URL
is passed to component manager. If value is passed in both places, then
an error is raised.</p>

</td>
        </tr><tr id="Config.component_id_index_path">
            <td>11</td>
            <td><code>component_id_index_path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path to the component ID index. An empty value defaults to an empty index.
An invalid index causes component_manager to abort.</p>

</td>
        </tr><tr id="Config.log_destination">
            <td>12</td>
            <td><code>log_destination</code></td>
            <td>
                <code><a class='link' href='#LogDestination'>LogDestination</a></code>
            </td>
            <td><p>Where to log to.</p>

</td>
        </tr><tr id="Config.log_all_events">
            <td>13</td>
            <td><code>log_all_events</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component manager will log all events dispatched in the topology.</p>

</td>
        </tr><tr id="Config.builtin_boot_resolver">
            <td>14</td>
            <td><code>builtin_boot_resolver</code></td>
            <td>
                <code><a class='link' href='#BuiltinBootResolver'>BuiltinBootResolver</a></code>
            </td>
            <td><p>Which builtin resolver to use for the fuchsia-boot scheme.
If not present, interpreted as BuiltinBootResolver.NONE.</p>

</td>
        </tr><tr id="Config.reboot_on_terminate_enabled">
            <td>15</td>
            <td><code>reboot_on_terminate_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, allow components to set the <code>OnTerminate=REBOOT</code> option.</p>
<p>This lets a parent copmonent designate that the system should reboot if a child terminates
(except when it's shut down).</p>

</td>
        </tr><tr id="Config.realm_builder_resolver_and_runner">
            <td>16</td>
            <td><code>realm_builder_resolver_and_runner</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderResolverAndRunner'>RealmBuilderResolverAndRunner</a></code>
            </td>
            <td><p>If and how the realm builder resolver and runner will be used. Typically
these capabilities from realm builder are available to a nested
component manager that is undergoing an integration test.</p>

</td>
        </tr></table>

### DebugRegistrationAllowlistEntry  {#DebugRegistrationAllowlistEntry data-text="DebugRegistrationAllowlistEntry"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=262)*

<p>Defines a capability policy entry in the set of debug capability policy
allowlists.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DebugRegistrationAllowlistEntry.source_moniker">
            <td>1</td>
            <td><code>source_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The <code>source_moniker</code> represents the origin of a capability. The
<code>source_moniker</code> is absolute moniker.</p>

</td>
        </tr><tr id="DebugRegistrationAllowlistEntry.source_name">
            <td>2</td>
            <td><code>source_name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>The source name of this particular capability.</p>

</td>
        </tr><tr id="DebugRegistrationAllowlistEntry.debug">
            <td>3</td>
            <td><code>debug</code></td>
            <td>
                <code><a class='link' href='#AllowlistedDebugRegistration'>AllowlistedDebugRegistration</a></code>
            </td>
            <td><p>Represents the type of capability that is being restricted along
with any other properties required by a particular capability type.</p>

</td>
        </tr><tr id="DebugRegistrationAllowlistEntry.target_moniker">
            <td>4</td>
            <td><code>target_moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The <code>target_moniker</code> represents the component which is allowed to register
this capability in its environment's debug sction.</p>

</td>
        </tr><tr id="DebugRegistrationAllowlistEntry.environment_name">
            <td>5</td>
            <td><code>environment_name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>Name of the environment where this capability can be registered.</p>

</td>
        </tr></table>

### DebugRegistrationPolicyAllowlists  {#DebugRegistrationPolicyAllowlists data-text="DebugRegistrationPolicyAllowlists"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=283)*

<p>Defines the total set of debug capability allowlists.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DebugRegistrationPolicyAllowlists.allowlist">
            <td>1</td>
            <td><code>allowlist</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DebugRegistrationAllowlistEntry'>DebugRegistrationAllowlistEntry</a>&gt;[128]</code>
            </td>
            <td>
</td>
        </tr></table>

### InstanceIdEntry  {#InstanceIdEntry data-text="InstanceIdEntry"}


*Defined in [fuchsia.component.internal/component_id_index.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/component_id_index.fidl;l=32)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="InstanceIdEntry.instance_id">
            <td>1</td>
            <td><code>instance_id</code></td>
            <td>
                <code><a class='link' href='#InstanceId'>InstanceId</a></code>
            </td>
            <td><p>A 256-bit identifier encoded in base64 which is unique across all other
instance IDs in the index.</p>

</td>
        </tr><tr id="InstanceIdEntry.appmgr_moniker">
            <td>2</td>
            <td><code>appmgr_moniker</code></td>
            <td>
                <code><a class='link' href='#AppmgrMoniker'>AppmgrMoniker</a></code>
            </td>
            <td><p>An appmgr-based moniker identifying an appmgr component instance
associated with <code>instance_id</code>. Note that component manager ignores
this field; it is only consumed by appmgr.</p>

</td>
        </tr><tr id="InstanceIdEntry.moniker">
            <td>3</td>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The absolute moniker identifying the component instance. Note that
appmgr ignores thie field; it is only consumed by component manager.</p>

</td>
        </tr></table>

### JobPolicyAllowlists  {#JobPolicyAllowlists data-text="JobPolicyAllowlists"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=165)*

<p>Allowlists for Zircon job policy.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="JobPolicyAllowlists.ambient_mark_vmo_exec">
            <td>1</td>
            <td><code>ambient_mark_vmo_exec</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Allowlist entry monikers for components allowed to be given the
ZX_POL_AMBIENT_MARK_VMO_EXEC job policy.</p>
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
            <td><p>Allowlist entry monikers for components allowed to have their original process
marked as critical to component_manager's job.</p>
<p>Components must request this critical marking by including &quot;main_process_critical: true&quot; in
their CML's <code>program</code> section and must be using the ELF runner.</p>

</td>
        </tr><tr id="JobPolicyAllowlists.create_raw_processes">
            <td>3</td>
            <td><code>create_raw_processes</code></td>
            <td>
                <code>vector&lt;string&gt;[128]</code>
            </td>
            <td><p>Allowlist entry monikers for components allowed to call zx_process_create directly
(e.g., do not have ZX_POL_NEW_PROCESS set to ZX_POL_ACTION_DENY).</p>
<p>Components must request this policy by including &quot;job_policy_create_raw_processes: true&quot; in
their manifest's program object and must be using the ELF runner.</p>

</td>
        </tr></table>

### SecurityPolicy  {#SecurityPolicy data-text="SecurityPolicy"}


*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=139)*

<p>Runtime security policy.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SecurityPolicy.job_policy">
            <td>1</td>
            <td><code>job_policy</code></td>
            <td>
                <code><a class='link' href='#JobPolicyAllowlists'>JobPolicyAllowlists</a></code>
            </td>
            <td><p>Allowlists for Zircon job policy.</p>

</td>
        </tr><tr id="SecurityPolicy.capability_policy">
            <td>2</td>
            <td><code>capability_policy</code></td>
            <td>
                <code><a class='link' href='#CapabilityPolicyAllowlists'>CapabilityPolicyAllowlists</a></code>
            </td>
            <td><p>Capability access policy.</p>

</td>
        </tr><tr id="SecurityPolicy.debug_registration_policy">
            <td>3</td>
            <td><code>debug_registration_policy</code></td>
            <td>
                <code><a class='link' href='#DebugRegistrationPolicyAllowlists'>DebugRegistrationPolicyAllowlists</a></code>
            </td>
            <td><p>Debug capability registration policy.</p>

</td>
        </tr><tr id="SecurityPolicy.child_policy">
            <td>4</td>
            <td><code>child_policy</code></td>
            <td>
                <code><a class='link' href='#ChildPolicyAllowlists'>ChildPolicyAllowlists</a></code>
            </td>
            <td><p>Component child options policy.</p>

</td>
        </tr></table>



## **UNIONS**

### AllowlistedCapability [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AllowlistedCapability data-text="AllowlistedCapability"}
*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=203)*

<p>Represents the class of capabilities supported to be allowlisted.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AllowlistedCapability.directory">
            <td>1</td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#AllowlistedDirectory'>AllowlistedDirectory</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.event">
            <td>2</td>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#AllowlistedEvent'>AllowlistedEvent</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.protocol">
            <td>3</td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#AllowlistedProtocol'>AllowlistedProtocol</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.service">
            <td>4</td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#AllowlistedService'>AllowlistedService</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.storage">
            <td>5</td>
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#AllowlistedStorage'>AllowlistedStorage</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.runner">
            <td>6</td>
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='#AllowlistedRunner'>AllowlistedRunner</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AllowlistedCapability.resolver">
            <td>7</td>
            <td><code>resolver</code></td>
            <td>
                <code><a class='link' href='#AllowlistedResolver'>AllowlistedResolver</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AllowlistedDebugRegistration [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AllowlistedDebugRegistration data-text="AllowlistedDebugRegistration"}
*Defined in [fuchsia.component.internal/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=256)*

<p>Represents the class of capabilities supported to be allowlisted.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AllowlistedDebugRegistration.protocol">
            <td>1</td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#AllowlistedProtocol'>AllowlistedProtocol</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ALLOWLIST_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=11">MAX_ALLOWLIST_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum size of the JobPolicyAllowlists entries.
This value is currently set arbitrarily.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AllowlistEntryMoniker">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/config.fidl;l=162">AllowlistEntryMoniker</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#MAX_MONIKER_LENGTH'>MAX_MONIKER_LENGTH</a></code>]</td>
            <td><p>A single entry in an allowlist, expressed in one of three forms:</p>
<ol>
<li>Exact absolute moniker - Most entries should fall under this case,
where the exact absolute monikers of allowed components are listed.
For example, &quot;/foo/bar&quot;.</li>
<li>Realm - Realms can be allowlisted such that any descendant will be
allowed without being listed explicitly. For example, &quot;/foo/**&quot;
allows any descendant of &quot;/foo&quot; (but not foo itself).</li>
<li>Collection - Individual collections can also be allowlisted. For
example, &quot;/foo/bar:**&quot; will allow any child in foo's &quot;bar&quot;
collection and any descendant thereof, but not foo or other
children of foo.</li>
</ol>

</td>
        </tr><tr id="AppmgrRealmPath">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/component_id_index.fidl;l=16">AppmgrRealmPath</a></td>
            <td>
                <code>vector</code>[<code>256</code>]</td>
            <td><p>The path to the appmgr realm where the component runs.</p>

</td>
        </tr><tr id="InstanceId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.internal/component_id_index.fidl;l=14">InstanceId</a></td>
            <td>
                <code>string</code>[<code>64</code>]</td>
            <td><p>256 bits encoded in lower-cased base64 (64 chars).</p>

</td>
        </tr></table>

