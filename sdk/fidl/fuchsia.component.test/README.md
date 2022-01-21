<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component.test



## **PROTOCOLS**

## Builder {#Builder}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=354)*



### Build {#Builder.Build}

<p>Assembles the realm being constructed and returns the URL for the root
component in the realm, which may then be used to create a new component
in any collection where fuchsia-test-component is properly set up. Once
this is called, any Realm channels for the realm will no longer be
usable. The <code>runner</code> argument must be provided if the <code>AddLocalChild</code>
function has been used in this realm, as this runner channel will be
used to inform the client when to start and stop running any local
component implementations.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_COMPONENT_DECL</code>: A component declaration failed validaiton.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Build</code> function has been called multiple
times on this channel.</li>
</ul>


#### Request {#Builder.Build_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentRunner'>ComponentRunner</a></code>
            </td>
        </tr></table>


#### Response {#Builder.Build_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Builder_Build_Result'>Builder_Build_Result</a></code>
            </td>
        </tr></table>

## Realm {#Realm}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=457)*



### AddChild {#Realm.AddChild}

<p>Adds a component to the realm.</p>
<p>Errors:</p>
<ul>
<li><code>CHILD_ALREADY_EXISTS</code>: this realm already contains a child with the
given name.</li>
<li><code>INVALID_MANIFEST_EXTENSION</code>: <code>url</code> ends with <code>.cmx</code>, and thus should
be used with <code>AddLegacyChild</code> instead of <code>AddChild</code>.</li>
<li><code>DECL_NOT_FOUND</code>: The test package does not contain the component
declaration referenced by a relative URL.</li>
<li><code>DECL_READ_ERROR</code>: Encountered an I/O error when attempting to read a
component declaration referenced by a relative URL from the test
package.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildOptions'>ChildOptions</a></code>
            </td>
        </tr></table>


#### Response {#Realm.AddChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChild_Result'>Realm_AddChild_Result</a></code>
            </td>
        </tr></table>

### AddChildFromDecl {#Realm.AddChildFromDecl}

<p>Adds a component to this realm whose declaration is set to <code>decl</code>. When
launched, the component will share the test package as its package
directory, and may access any resources from it.</p>
<p>Errors:</p>
<ul>
<li><code>CHILD_ALREADY_EXISTS</code>: this realm already contains a child with the
given name.</li>
<li><code>INVALID_COMPONENT_DECL</code>: <code>decl</code> failed validation.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddChildFromDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildOptions'>ChildOptions</a></code>
            </td>
        </tr></table>


#### Response {#Realm.AddChildFromDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChildFromDecl_Result'>Realm_AddChildFromDecl_Result</a></code>
            </td>
        </tr></table>

### AddChildRealm {#Realm.AddChildRealm}

<p>Adds a child realm which can be built with the client end of
<code>child_realm</code>.</p>
<p>Errors:</p>
<ul>
<li><code>CHILD_ALREADY_EXISTS</code>: this realm already contains a child with the
given name.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddChildRealm_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildOptions'>ChildOptions</a></code>
            </td>
        </tr><tr>
            <td><code>child_realm</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Realm'>Realm</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Realm.AddChildRealm_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChildRealm_Result'>Realm_AddChildRealm_Result</a></code>
            </td>
        </tr></table>

### AddLegacyChild {#Realm.AddLegacyChild}

<p>Adds a <a href="https://fuchsia.dev/fuchsia-src/concepts/components/v1">legacy
component</a> to
the realm. When the component is launched, RealmBuilder will reach out
to appmgr to assist with launching the component, and the component will
be able to utilize all of the features of the legacy component
framework. Note that <em>only</em> protocol capabilities may be routed to this
component. Capabilities of any other type (such as a directory) are
unsupported for legacy components launched by RealmBuilder, and this
legacy component should instead use the CMX features to access things
such as storage.</p>
<p>Errors:</p>
<ul>
<li><code>CHILD_ALREADY_EXISTS</code>: this realm already contains a child with the
given name.</li>
<li><code>INVALID_MANIFEST_EXTENSION</code>: <code>url</code> does not end with <code>.cmx</code>, and thus
should be used with <code>AddChild</code> instead of <code>AddLegacyChild</code>.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddLegacyChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>legacy_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildOptions'>ChildOptions</a></code>
            </td>
        </tr></table>


#### Response {#Realm.AddLegacyChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddLegacyChild_Result'>Realm_AddLegacyChild_Result</a></code>
            </td>
        </tr></table>

### AddLocalChild {#Realm.AddLocalChild}

<p>Adds a component to the realm whose implementation will be provided by
the client. When this component should be started, the runner channel
passed into <code>Build</code> will receive a start request for a component whose
<code>ProgramDecl</code> contains the relative moniker from the root of the
constructed realm for the child that is to be run under the <code>program</code>
key <code>LOCAL_COMPONENT_NAME</code>.</p>
<p>Errors:</p>
<ul>
<li><code>CHILD_ALREADY_EXISTS</code>: this realm already contains a child with the
given name.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddLocalChild_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#ChildOptions'>ChildOptions</a></code>
            </td>
        </tr></table>


#### Response {#Realm.AddLocalChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddLocalChild_Result'>Realm_AddLocalChild_Result</a></code>
            </td>
        </tr></table>

### AddRoute {#Realm.AddRoute}

<p>Mutates component manifests in the realm such that every component in
<code>to</code> will have a valid capability route for each item in <code>capabilities</code>
provided by <code>from</code>.</p>
<p>Errors:</p>
<ul>
<li><code>NO_SUCH_SOURCE</code>: <code>from</code> references a non-existent child.</li>
<li><code>NO_SUCH_TARGET</code>: <code>to</code> references a non-existent child.</li>
<li><code>CAPABILITIES_EMPTY</code>: <code>capabilities</code> is empty.</li>
<li><code>TARGETS_EMPTY</code>: <code>to</code> is empty.</li>
<li><code>SOURCE_AND_TARGET_MATCH</code>: <code>from</code> is equal to one of the elements in
<code>to</code>.</li>
<li><code>INVALID_COMPONENT_DECL</code>: The requested route caused one of the
involved manifests to fail validation.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.AddRoute_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>capabilities</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Capability2'>Capability2</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>from</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Ref'>Ref</a></code>
            </td>
        </tr><tr>
            <td><code>to</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Ref'>Ref</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Realm.AddRoute_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_AddRoute_Result'>Realm_AddRoute_Result</a></code>
            </td>
        </tr></table>

### GetComponentDecl {#Realm.GetComponentDecl}

<p>Returns the component decl for the given component. <code>name</code> must refer to
a component that is one of the following:</p>
<ul>
<li>A component with a local implementation</li>
<li>A legacy component</li>
<li>A component added with a relative URL</li>
<li>An automatically generated realm (ex: the root)</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NO_SUCH_CHILD</code>: This realm does not contain a child with the given
name.</li>
<li><code>CHILD_DECL_NOT_VISIBLE</code>: The component decl cannot be fetched for
the referenced child, because the child was added to the realm using
an absolute (not-relative) and modern (not legacy) URL.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.GetComponentDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr></table>


#### Response {#Realm.GetComponentDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_GetComponentDecl_Result'>Realm_GetComponentDecl_Result</a></code>
            </td>
        </tr></table>

### GetRealmDecl {#Realm.GetRealmDecl}

<p>Returns the component decl for this realm.</p>
<p>Errors:</p>
<ul>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.GetRealmDecl_Request}
&lt;EMPTY&gt;


#### Response {#Realm.GetRealmDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_GetRealmDecl_Result'>Realm_GetRealmDecl_Result</a></code>
            </td>
        </tr></table>

### ReadOnlyDirectory {#Realm.ReadOnlyDirectory}

<p>Offers a directory capability to a component in this realm. The
directory will be read-only (i.e. have <code>r*</code> rights), and will have the
contents described in <code>directory_contents</code>.</p>
<p>Errors:</p>
<ul>
<li><code>NO_SUCH_TARGET</code>: <code>offer-to</code> references a non-existent child.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.ReadOnlyDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>to</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Ref'>Ref</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>directory_contents</code></td>
            <td>
                <code><a class='link' href='#DirectoryContents'>DirectoryContents</a></code>
            </td>
        </tr></table>


#### Response {#Realm.ReadOnlyDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_ReadOnlyDirectory_Result'>Realm_ReadOnlyDirectory_Result</a></code>
            </td>
        </tr></table>

### ReplaceComponentDecl {#Realm.ReplaceComponentDecl}

<p>Replaces the component decl for the given component. <code>name</code> must
refer to a component that is one of the following:</p>
<ul>
<li>A component with a local implementation</li>
<li>A legacy component</li>
<li>A component added with a relative URL</li>
<li>An automatically generated realm (ex: the root)</li>
</ul>
<p>Errors:</p>
<ul>
<li><code>NO_SUCH_CHILD</code>: This realm does not contain a child with the given
name.</li>
<li><code>CHILD_ALREADY_EXISTS</code>: The component whose decl is being replaced has
had a child added to it through realm builder with the same name as an
element in <code>component_decl.children</code>.</li>
<li><code>CHILD_DECL_NOT_VISIBLE</code>: The component decl cannot be manipulated for
the referenced child, because the child was added to the realm using
an absolute (not relative) and modern (not legacy) URL.</li>
<li><code>INVALID_COMPONENT_DECL</code>: <code>component_decl</code> failed validation.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.ReplaceComponentDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
        </tr><tr>
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
        </tr></table>


#### Response {#Realm.ReplaceComponentDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_ReplaceComponentDecl_Result'>Realm_ReplaceComponentDecl_Result</a></code>
            </td>
        </tr></table>

### ReplaceRealmDecl {#Realm.ReplaceRealmDecl}

<p>Replaces the component decl for this realm.</p>
<p>Errors:</p>
<ul>
<li><code>INVALID_COMPONENT_DECL</code>: <code>component_decl</code> failed validation.</li>
<li><code>BUILD_ALREADY_CALLED</code>: The <code>Builder.Build</code> function has been called
for this realm, and thus this <code>Realm</code> channel can no longer be used.</li>
</ul>


#### Request {#Realm.ReplaceRealmDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
        </tr></table>


#### Response {#Realm.ReplaceRealmDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Realm_ReplaceRealmDecl_Result'>Realm_ReplaceRealmDecl_Result</a></code>
            </td>
        </tr></table>

## RealmBuilder {#RealmBuilder}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=184)*

<p>This stateful protocol can be used to construct a new component realm at
runtime. This new realm is built iteratively by calling the methods on this
protocol to add new components and capability routes between them. Due to
the stateful nature of this protocol, one realm may be constructed per
connection.</p>
<p>Once the realm details are successfully processed, <code>Commit</code> should be called
to produce a URL which can be used to create the component.</p>


### Commit {#RealmBuilder.Commit}

<p>Assembles the realm being constructed and returns the URL for the root
component in the realm, which may then be used to create a new component
in any collection where fuchsia-test-component is properly set up.</p>


#### Request {#RealmBuilder.Commit_Request}
&lt;EMPTY&gt;


#### Response {#RealmBuilder.Commit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Commit_Result'>RealmBuilder_Commit_Result</a></code>
            </td>
        </tr></table>

### Contains {#RealmBuilder.Contains}

<p>Returns true if the component exists in this realm.</p>


#### Request {#RealmBuilder.Contains_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.Contains_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>exists</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetComponentDecl {#RealmBuilder.GetComponentDecl}

<p>Returns the current value of a component decl in the realm being
constructed. Note that this cannot retrieve decls through external
URLs, so for example if <code>SetComponent</code> is called with <code>Component::url</code>
and then <code>GetComponentDecl</code> is called with the same moniker, an error
will be returned.</p>


#### Request {#RealmBuilder.GetComponentDecl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.GetComponentDecl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_GetComponentDecl_Result'>RealmBuilder_GetComponentDecl_Result</a></code>
            </td>
        </tr></table>

### Init {#RealmBuilder.Init}

<p>Initializes this connection to the framework intermediary. This function
should be called at the stat of every new RealmBuilder
connection, with the <code>pkg_dir_handle</code> argument providing a connection
to the test's package with rx* permissions. Components that are added
with a relative URL are loaded from this directory handle. If this call
is not made, any call to SetComponent with a relative URL will return an
error.</p>


#### Request {#RealmBuilder.Init_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pkg_dir_handle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.Init_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Init_Result'>RealmBuilder_Init_Result</a></code>
            </td>
        </tr></table>

### MarkAsEager {#RealmBuilder.MarkAsEager}

<p>Marks the component and any ancestors of it as eager, ensuring that the
component is started immediately once the realm is bound to.</p>


#### Request {#RealmBuilder.MarkAsEager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.MarkAsEager_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_MarkAsEager_Result'>RealmBuilder_MarkAsEager_Result</a></code>
            </td>
        </tr></table>

### OnMockRunRequest {#RealmBuilder.OnMockRunRequest}

<p>The component framework is requesting that a mock component start
running</p>




#### Response {#RealmBuilder.OnMockRunRequest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
        </tr><tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#MockComponentStartInfo'>MockComponentStartInfo</a></code>
            </td>
        </tr></table>

### OnMockStopRequest {#RealmBuilder.OnMockStopRequest}

<p>The component framework is requesting that a mock component stop
running</p>




#### Response {#RealmBuilder.OnMockStopRequest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
        </tr></table>

### RouteCapability {#RealmBuilder.RouteCapability}

<p>Adds a capability route to the realm being constructed, adding any
necessary offers, exposes, uses, and capability declarations to any
component involved in the route. Note that components added with
<code>Component::url</code> can not be modified, and they are presumed to already
have the declarations needed for the route to be valid. If an error is
returned some of the components in the route may have been updated while
others were not.</p>


#### Request {#RealmBuilder.RouteCapability_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>route</code></td>
            <td>
                <code><a class='link' href='#CapabilityRoute'>CapabilityRoute</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.RouteCapability_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_RouteCapability_Result'>RealmBuilder_RouteCapability_Result</a></code>
            </td>
        </tr></table>

### SetComponent {#RealmBuilder.SetComponent}

<p>Sets the component to the provided component source. If the source is
a <code>Component::decl</code> then a new node is added to the internal tree
structure maintained for this connection. If the source is a
<code>Component::url</code> then a new ChildDecl is added to the parent of the
moniker. If any parents for the component do not exist then they are
added. If a different component already exists under this moniker,
then it is replaced.</p>


#### Request {#RealmBuilder.SetComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code><a class='link' href='#Component'>Component</a></code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.SetComponent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetComponent_Result'>RealmBuilder_SetComponent_Result</a></code>
            </td>
        </tr></table>

### SetMockComponent {#RealmBuilder.SetMockComponent}

<p>Sets the component to be a mock component. A new Component decl is
generated for the component, and assigned a new mock id. This id is
returned by this function, and when the mock component should start
running a new OnMockRunRequest is issued with this same id.</p>


#### Request {#RealmBuilder.SetMockComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr></table>


#### Response {#RealmBuilder.SetMockComponent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetMockComponent_Result'>RealmBuilder_SetMockComponent_Result</a></code>
            </td>
        </tr></table>

## RealmBuilderFactory {#RealmBuilderFactory}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=277)*

<p>This protocol can be used to instruct the Realm Builder Server to begin
creating a new realm.</p>


### Create {#RealmBuilderFactory.Create}

<p>Creates a new RealmBuilder. The client end of <code>realm_server_end</code> can be
used to mutate the realm that is being constructed, by doing things such
as adding new children to the realm or adding capability routes between
them. The client end of <code>builder_server_end</code> is used to finalize the
realm, after which point it can be launched in a collection.</p>


#### Request {#RealmBuilderFactory.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pkg_dir_handle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr><tr>
            <td><code>realm_server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Realm'>Realm</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>builder_server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Builder'>Builder</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#RealmBuilderFactory.Create_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### AboveRoot  {#AboveRoot data-text="AboveRoot"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=169)*

<p>The capability route's endpoint exists above the constructed realm, and is
offered to the realm's collection or will be accessed by the parent using
<code>fuchsia.component#Realm</code>.</p>



&lt;EMPTY&gt;

### Builder_Build_Response  {#Builder_Build_Response data-text="Builder_Build_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=370)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Builder_Build_Response.root_component_url">
            <td><code>root_component_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Debug  {#Debug data-text="Debug"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=173)*

<p>The capability route's endpoint exists in the environment and is offered as
&quot;debug&quot;.</p>



&lt;EMPTY&gt;

### DirectoryContents [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryContents data-text="DirectoryContents"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=444)*

<p>The contents of a directory that should be provided by the realm builder
server.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DirectoryContents.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirectoryEntry'>DirectoryEntry</a>&gt;[1024]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DirectoryEntry [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryEntry data-text="DirectoryEntry"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=448)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DirectoryEntry.file_path">
            <td><code>file_path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td><p>The path to the file. Valid examples include <code>foo.txt</code> and
<code>foo/bar.json</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="DirectoryEntry.file_contents">
            <td><code>file_contents</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>The contents of the file.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### RealmBuilder_Commit_Response  {#RealmBuilder_Commit_Response data-text="RealmBuilder_Commit_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=256)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_Commit_Response.root_component_url">
            <td><code>root_component_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RealmBuilder_GetComponentDecl_Response  {#RealmBuilder_GetComponentDecl_Response data-text="RealmBuilder_GetComponentDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=225)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_GetComponentDecl_Response.component_decl">
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RealmBuilder_Init_Response  {#RealmBuilder_Init_Response data-text="RealmBuilder_Init_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=194)*




&lt;EMPTY&gt;

### RealmBuilder_MarkAsEager_Response  {#RealmBuilder_MarkAsEager_Response data-text="RealmBuilder_MarkAsEager_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=244)*




&lt;EMPTY&gt;

### RealmBuilder_RouteCapability_Response  {#RealmBuilder_RouteCapability_Response data-text="RealmBuilder_RouteCapability_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=238)*




&lt;EMPTY&gt;

### RealmBuilder_SetComponent_Response  {#RealmBuilder_SetComponent_Response data-text="RealmBuilder_SetComponent_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=206)*




&lt;EMPTY&gt;

### RealmBuilder_SetMockComponent_Response  {#RealmBuilder_SetMockComponent_Response data-text="RealmBuilder_SetMockComponent_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=214)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RealmBuilder_SetMockComponent_Response.mock_id">
            <td><code>mock_id</code></td>
            <td>
                <code>string[1000]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Realm_AddChildFromDecl_Response  {#Realm_AddChildFromDecl_Response data-text="Realm_AddChildFromDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=531)*




&lt;EMPTY&gt;

### Realm_AddChildRealm_Response  {#Realm_AddChildRealm_Response data-text="Realm_AddChildRealm_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=571)*




&lt;EMPTY&gt;

### Realm_AddChild_Response  {#Realm_AddChild_Response data-text="Realm_AddChild_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=481)*




&lt;EMPTY&gt;

### Realm_AddLegacyChild_Response  {#Realm_AddLegacyChild_Response data-text="Realm_AddLegacyChild_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=510)*




&lt;EMPTY&gt;

### Realm_AddLocalChild_Response  {#Realm_AddLocalChild_Response data-text="Realm_AddLocalChild_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=551)*




&lt;EMPTY&gt;

### Realm_AddRoute_Response  {#Realm_AddRoute_Response data-text="Realm_AddRoute_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=668)*




&lt;EMPTY&gt;

### Realm_GetComponentDecl_Response  {#Realm_GetComponentDecl_Response data-text="Realm_GetComponentDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=592)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Realm_GetComponentDecl_Response.component_decl">
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Realm_GetRealmDecl_Response  {#Realm_GetRealmDecl_Response data-text="Realm_GetRealmDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=629)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Realm_GetRealmDecl_Response.component_decl">
            <td><code>component_decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Realm_ReadOnlyDirectory_Response  {#Realm_ReadOnlyDirectory_Response data-text="Realm_ReadOnlyDirectory_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=687)*




&lt;EMPTY&gt;

### Realm_ReplaceComponentDecl_Response  {#Realm_ReplaceComponentDecl_Response data-text="Realm_ReplaceComponentDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=622)*




&lt;EMPTY&gt;

### Realm_ReplaceRealmDecl_Response  {#Realm_ReplaceRealmDecl_Response data-text="Realm_ReplaceRealmDecl_Response"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=642)*




&lt;EMPTY&gt;



## **ENUMS**

### RealmBuilderError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RealmBuilderError}
Type: <code>uint32</code>

*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RealmBuilderError.NODE_BEHIND_CHILD_DECL">
            <td><h3 id="RealmBuilderError.NODE_BEHIND_CHILD_DECL" class="add-link hide-from-toc">NODE_BEHIND_CHILD_DECL</h3></td>
            <td><code>0</code></td>
            <td><p>An attempt was made to interact with a component declaration for a
component which is located behind a child declaration, and is thus not
directly available to RealmBuilder.</p>

</td>
        </tr><tr id="RealmBuilderError.NO_SUCH_CHILD">
            <td><h3 id="RealmBuilderError.NO_SUCH_CHILD" class="add-link hide-from-toc">NO_SUCH_CHILD</h3></td>
            <td><code>1</code></td>
            <td><p>An attempt was made to retrieve a child of a component which does not
exist.</p>

</td>
        </tr><tr id="RealmBuilderError.ROOT_CANNOT_BE_SET_TO_URL">
            <td><h3 id="RealmBuilderError.ROOT_CANNOT_BE_SET_TO_URL" class="add-link hide-from-toc">ROOT_CANNOT_BE_SET_TO_URL</h3></td>
            <td><code>2</code></td>
            <td><p>The root component cannot have a URL-based source.</p>

</td>
        </tr><tr id="RealmBuilderError.ROOT_CANNOT_BE_EAGER">
            <td><h3 id="RealmBuilderError.ROOT_CANNOT_BE_EAGER" class="add-link hide-from-toc">ROOT_CANNOT_BE_EAGER</h3></td>
            <td><code>3</code></td>
            <td><p>The root component cannot be marked as eager.</p>

</td>
        </tr><tr id="RealmBuilderError.BAD_FIDL">
            <td><h3 id="RealmBuilderError.BAD_FIDL" class="add-link hide-from-toc">BAD_FIDL</h3></td>
            <td><code>4</code></td>
            <td><p>RealmBuilder failed to parse the FIDL from one of the arguments.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_FIELD">
            <td><h3 id="RealmBuilderError.MISSING_FIELD" class="add-link hide-from-toc">MISSING_FIELD</h3></td>
            <td><code>5</code></td>
            <td><p>A required field was missing in the input.</p>

</td>
        </tr><tr id="RealmBuilderError.ROUTE_TARGETS_EMPTY">
            <td><h3 id="RealmBuilderError.ROUTE_TARGETS_EMPTY" class="add-link hide-from-toc">ROUTE_TARGETS_EMPTY</h3></td>
            <td><code>6</code></td>
            <td><p>The set of targets for a route is not allowed to be empty.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_ROUTE_SOURCE">
            <td><h3 id="RealmBuilderError.MISSING_ROUTE_SOURCE" class="add-link hide-from-toc">MISSING_ROUTE_SOURCE</h3></td>
            <td><code>7</code></td>
            <td><p>The source for the route does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError.MISSING_ROUTE_TARGET">
            <td><h3 id="RealmBuilderError.MISSING_ROUTE_TARGET" class="add-link hide-from-toc">MISSING_ROUTE_TARGET</h3></td>
            <td><code>8</code></td>
            <td><p>A target for the route does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError.ROUTE_SOURCE_AND_TARGET_MATCH">
            <td><h3 id="RealmBuilderError.ROUTE_SOURCE_AND_TARGET_MATCH" class="add-link hide-from-toc">ROUTE_SOURCE_AND_TARGET_MATCH</h3></td>
            <td><code>9</code></td>
            <td><p>A target for the route is equal to the source, and it is impossible to
route a component's capability to itself.</p>

</td>
        </tr><tr id="RealmBuilderError.VALIDATION_ERROR">
            <td><h3 id="RealmBuilderError.VALIDATION_ERROR" class="add-link hide-from-toc">VALIDATION_ERROR</h3></td>
            <td><code>10</code></td>
            <td><p>A component manifest has failed validation.</p>

</td>
        </tr><tr id="RealmBuilderError.UNABLE_TO_EXPOSE">
            <td><h3 id="RealmBuilderError.UNABLE_TO_EXPOSE" class="add-link hide-from-toc">UNABLE_TO_EXPOSE</h3></td>
            <td><code>11</code></td>
            <td><p>The requested route is impossible because the capability type cannot be
exposed.</p>

</td>
        </tr><tr id="RealmBuilderError.STORAGE_SOURCE_INVALID">
            <td><h3 id="RealmBuilderError.STORAGE_SOURCE_INVALID" class="add-link hide-from-toc">STORAGE_SOURCE_INVALID</h3></td>
            <td><code>12</code></td>
            <td><p>The source of the route is invalid because currently &quot;above root&quot; is the
only supported source for storage capabilities.</p>

</td>
        </tr><tr id="RealmBuilderError.MONIKER_NOT_FOUND">
            <td><h3 id="RealmBuilderError.MONIKER_NOT_FOUND" class="add-link hide-from-toc">MONIKER_NOT_FOUND</h3></td>
            <td><code>13</code></td>
            <td><p>There is no component in this realm with the given moniker.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_ALREADY_SET">
            <td><h3 id="RealmBuilderError.PKG_DIR_ALREADY_SET" class="add-link hide-from-toc">PKG_DIR_ALREADY_SET</h3></td>
            <td><code>14</code></td>
            <td><p>The package directory has already been set for this connection.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_NOT_SET">
            <td><h3 id="RealmBuilderError.PKG_DIR_NOT_SET" class="add-link hide-from-toc">PKG_DIR_NOT_SET</h3></td>
            <td><code>15</code></td>
            <td><p>Unable to load component from package, the package dir is not set.</p>

</td>
        </tr><tr id="RealmBuilderError.PKG_DIR_IO_ERROR">
            <td><h3 id="RealmBuilderError.PKG_DIR_IO_ERROR" class="add-link hide-from-toc">PKG_DIR_IO_ERROR</h3></td>
            <td><code>16</code></td>
            <td><p>Failed to load component from package due to IO error.</p>

</td>
        </tr><tr id="RealmBuilderError.FAILED_TO_LOAD_COMPONENT_DECL">
            <td><h3 id="RealmBuilderError.FAILED_TO_LOAD_COMPONENT_DECL" class="add-link hide-from-toc">FAILED_TO_LOAD_COMPONENT_DECL</h3></td>
            <td><code>17</code></td>
            <td><p>Failed to load the component decl.</p>

</td>
        </tr><tr id="RealmBuilderError.INVALID_CAPABILITY_FROM_DEBUG">
            <td><h3 id="RealmBuilderError.INVALID_CAPABILITY_FROM_DEBUG" class="add-link hide-from-toc">INVALID_CAPABILITY_FROM_DEBUG</h3></td>
            <td><code>18</code></td>
            <td><p>An invalid capability was requested from the &quot;debug&quot; route endpoint.</p>
<p>Only protocols may be requested from the &quot;debug&quot; route endpoint in
RealmBuilder.</p>

</td>
        </tr></table>

### RealmBuilderError2 [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RealmBuilderError2}
Type: <code>uint32</code>

*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=294)*

<p>Errors that may be returned by the <code>Realm</code> and <code>Builder</code> protocols.</p>
<p>Will be renamed to <code>RealmBuilderError</code> once the other definition under this
name earlier in this file is removed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RealmBuilderError2.CHILD_ALREADY_EXISTS">
            <td><h3 id="RealmBuilderError2.CHILD_ALREADY_EXISTS" class="add-link hide-from-toc">CHILD_ALREADY_EXISTS</h3></td>
            <td><code>0</code></td>
            <td><p>Child cannot be added to the realm, as there is already a child in the
realm with that name.</p>

</td>
        </tr><tr id="RealmBuilderError2.INVALID_MANIFEST_EXTENSION">
            <td><h3 id="RealmBuilderError2.INVALID_MANIFEST_EXTENSION" class="add-link hide-from-toc">INVALID_MANIFEST_EXTENSION</h3></td>
            <td><code>1</code></td>
            <td><p>A legacy component URL was given to <code>AddChild</code>, or a modern component
url was given to <code>AddLegacyChild</code>.</p>

</td>
        </tr><tr id="RealmBuilderError2.INVALID_COMPONENT_DECL">
            <td><h3 id="RealmBuilderError2.INVALID_COMPONENT_DECL" class="add-link hide-from-toc">INVALID_COMPONENT_DECL</h3></td>
            <td><code>2</code></td>
            <td><p>A component declaration failed validation.</p>

</td>
        </tr><tr id="RealmBuilderError2.NO_SUCH_CHILD">
            <td><h3 id="RealmBuilderError2.NO_SUCH_CHILD" class="add-link hide-from-toc">NO_SUCH_CHILD</h3></td>
            <td><code>3</code></td>
            <td><p>The referenced child does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError2.CHILD_DECL_NOT_VISIBLE">
            <td><h3 id="RealmBuilderError2.CHILD_DECL_NOT_VISIBLE" class="add-link hide-from-toc">CHILD_DECL_NOT_VISIBLE</h3></td>
            <td><code>4</code></td>
            <td><p>The component declaration for the referenced child cannot be viewed nor
manipulated by RealmBuilder, because the child was added to the realm
using an URL that was neither a relative nor a legacy URL.</p>

</td>
        </tr><tr id="RealmBuilderError2.NO_SUCH_SOURCE">
            <td><h3 id="RealmBuilderError2.NO_SUCH_SOURCE" class="add-link hide-from-toc">NO_SUCH_SOURCE</h3></td>
            <td><code>5</code></td>
            <td><p>The source does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError2.NO_SUCH_TARGET">
            <td><h3 id="RealmBuilderError2.NO_SUCH_TARGET" class="add-link hide-from-toc">NO_SUCH_TARGET</h3></td>
            <td><code>6</code></td>
            <td><p>A target does not exist.</p>

</td>
        </tr><tr id="RealmBuilderError2.CAPABILITIES_EMPTY">
            <td><h3 id="RealmBuilderError2.CAPABILITIES_EMPTY" class="add-link hide-from-toc">CAPABILITIES_EMPTY</h3></td>
            <td><code>7</code></td>
            <td><p>The <code>capabilities</code> field is empty.</p>

</td>
        </tr><tr id="RealmBuilderError2.TARGETS_EMPTY">
            <td><h3 id="RealmBuilderError2.TARGETS_EMPTY" class="add-link hide-from-toc">TARGETS_EMPTY</h3></td>
            <td><code>8</code></td>
            <td><p>The <code>targets</code> field is empty.</p>

</td>
        </tr><tr id="RealmBuilderError2.SOURCE_AND_TARGET_MATCH">
            <td><h3 id="RealmBuilderError2.SOURCE_AND_TARGET_MATCH" class="add-link hide-from-toc">SOURCE_AND_TARGET_MATCH</h3></td>
            <td><code>9</code></td>
            <td><p>The <code>from</code> value is equal to one of the elements in <code>to</code>.</p>

</td>
        </tr><tr id="RealmBuilderError2.DECL_NOT_FOUND">
            <td><h3 id="RealmBuilderError2.DECL_NOT_FOUND" class="add-link hide-from-toc">DECL_NOT_FOUND</h3></td>
            <td><code>10</code></td>
            <td><p>The test package does not contain the component declaration referenced
by a relative URL.</p>

</td>
        </tr><tr id="RealmBuilderError2.DECL_READ_ERROR">
            <td><h3 id="RealmBuilderError2.DECL_READ_ERROR" class="add-link hide-from-toc">DECL_READ_ERROR</h3></td>
            <td><code>11</code></td>
            <td><p>Encountered an I/O error when attempting to read a component declaration
referenced by a relative URL from the test package.</p>

</td>
        </tr><tr id="RealmBuilderError2.BUILD_ALREADY_CALLED">
            <td><h3 id="RealmBuilderError2.BUILD_ALREADY_CALLED" class="add-link hide-from-toc">BUILD_ALREADY_CALLED</h3></td>
            <td><code>12</code></td>
            <td><p>The <code>Build</code> function has been called multiple times on this channel.</p>

</td>
        </tr><tr id="RealmBuilderError2.CAPABILITY_INVALID">
            <td><h3 id="RealmBuilderError2.CAPABILITY_INVALID" class="add-link hide-from-toc">CAPABILITY_INVALID</h3></td>
            <td><code>13</code></td>
            <td><p>A capability is invalid. This may occur if a required field is empty or
if an unsupported type is received.</p>

</td>
        </tr><tr id="RealmBuilderError2.INVALID_CHILD_REALM_HANDLE">
            <td><h3 id="RealmBuilderError2.INVALID_CHILD_REALM_HANDLE" class="add-link hide-from-toc">INVALID_CHILD_REALM_HANDLE</h3></td>
            <td><code>14</code></td>
            <td><p>The handle the client provided for the child realm is not usable</p>

</td>
        </tr><tr id="RealmBuilderError2.IMMUTABLE_PROGRAM">
            <td><h3 id="RealmBuilderError2.IMMUTABLE_PROGRAM" class="add-link hide-from-toc">IMMUTABLE_PROGRAM</h3></td>
            <td><code>15</code></td>
            <td><p><code>ReplaceComponentDecl</code> was called on a legacy or local component with a
program declaration that did not match the one from the old component
declaration. This could render a legacy or local component
non-functional, and is disallowed.</p>

</td>
        </tr></table>



## **TABLES**

### CapabilityRoute  {#CapabilityRoute data-text="CapabilityRoute"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=111)*

<p>A capability route, denoting where a capability comes from and where it goes
to.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CapabilityRoute.capability">
            <td><h3 id="CapabilityRoute.capability" class="add-link hide-from-toc">1</h3></td>
            <td><code>capability</code></td>
            <td>
                <code><a class='link' href='#Capability'>Capability</a></code>
            </td>
            <td><p>The capability to route</p>

</td>
        </tr><tr id="CapabilityRoute.source">
            <td><h3 id="CapabilityRoute.source" class="add-link hide-from-toc">2</h3></td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#RouteEndpoint'>RouteEndpoint</a></code>
            </td>
            <td><p>Where the capability comes from</p>

</td>
        </tr><tr id="CapabilityRoute.targets">
            <td><h3 id="CapabilityRoute.targets" class="add-link hide-from-toc">3</h3></td>
            <td><code>targets</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RouteEndpoint'>RouteEndpoint</a>&gt;[100]</code>
            </td>
            <td><p>Where the capability goes to</p>

</td>
        </tr><tr id="CapabilityRoute.force_route">
            <td><h3 id="CapabilityRoute.force_route" class="add-link hide-from-toc">4</h3></td>
            <td><code>force_route</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true any components loaded in from the package will be modified as
needed to make the route valid. If false the package-local components
will not be modified.</p>

</td>
        </tr></table>

### ChildOptions  {#ChildOptions data-text="ChildOptions"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=434)*

<p>Properties that may be set on a child when it is added to a realm</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChildOptions.startup">
            <td><h3 id="ChildOptions.startup" class="add-link hide-from-toc">1</h3></td>
            <td><code>startup</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#StartupMode'>StartupMode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ChildOptions.environment">
            <td><h3 id="ChildOptions.environment" class="add-link hide-from-toc">2</h3></td>
            <td><code>environment</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ChildOptions.on_terminate">
            <td><h3 id="ChildOptions.on_terminate" class="add-link hide-from-toc">3</h3></td>
            <td><code>on_terminate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#OnTerminate'>OnTerminate</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Directory  {#Directory data-text="Directory"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=396)*

<p>A directory capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Directory.name">
            <td><h3 id="Directory.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory.as">
            <td><h3 id="Directory.as" class="add-link hide-from-toc">2</h3></td>
            <td><code>as</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory.type">
            <td><h3 id="Directory.type" class="add-link hide-from-toc">3</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#DependencyType'>DependencyType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory.subdir">
            <td><h3 id="Directory.subdir" class="add-link hide-from-toc">4</h3></td>
            <td><code>subdir</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="Directory.rights">
            <td><h3 id="Directory.rights" class="add-link hide-from-toc">5</h3></td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Directory.path">
            <td><h3 id="Directory.path" class="add-link hide-from-toc">6</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>

### DirectoryCapability  {#DirectoryCapability data-text="DirectoryCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=146)*

<p>A directory capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DirectoryCapability.name">
            <td><h3 id="DirectoryCapability.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryCapability.path">
            <td><h3 id="DirectoryCapability.path" class="add-link hide-from-toc">2</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryCapability.rights">
            <td><h3 id="DirectoryCapability.rights" class="add-link hide-from-toc">3</h3></td>
            <td><code>rights</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights'>Rights</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Event  {#Event data-text="Event"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=426)*

<p>An event capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Event.name">
            <td><h3 id="Event.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Event.as">
            <td><h3 id="Event.as" class="add-link hide-from-toc">2</h3></td>
            <td><code>as</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Event.mode">
            <td><h3 id="Event.mode" class="add-link hide-from-toc">3</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#EventMode'>EventMode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Event.filter">
            <td><h3 id="Event.filter" class="add-link hide-from-toc">4</h3></td>
            <td><code>filter</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MockComponentStartInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MockComponentStartInfo data-text="MockComponentStartInfo"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=95)*

<p>The handles a mock component uses to consume capabilities from and provide
capabilities to the framework.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MockComponentStartInfo.ns">
            <td><h3 id="MockComponentStartInfo.ns" class="add-link hide-from-toc">1</h3></td>
            <td><code>ns</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.runner/'>fuchsia.component.runner</a>/<a class='link' href='../fuchsia.component.runner/#ComponentNamespaceEntry'>ComponentNamespaceEntry</a>&gt;[32]</code>
            </td>
            <td>
</td>
        </tr><tr id="MockComponentStartInfo.outgoing_dir">
            <td><h3 id="MockComponentStartInfo.outgoing_dir" class="add-link hide-from-toc">2</h3></td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### Protocol  {#Protocol data-text="Protocol"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=388)*

<p>A protocol capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Protocol.name">
            <td><h3 id="Protocol.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Protocol.as">
            <td><h3 id="Protocol.as" class="add-link hide-from-toc">2</h3></td>
            <td><code>as</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Protocol.type">
            <td><h3 id="Protocol.type" class="add-link hide-from-toc">3</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#DependencyType'>DependencyType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Protocol.path">
            <td><h3 id="Protocol.path" class="add-link hide-from-toc">4</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>

### ProtocolCapability  {#ProtocolCapability data-text="ProtocolCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=141)*

<p>A protocol capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ProtocolCapability.name">
            <td><h3 id="ProtocolCapability.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr></table>

### Service  {#Service data-text="Service"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=417)*

<p>A service capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Service.name">
            <td><h3 id="Service.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Service.as">
            <td><h3 id="Service.as" class="add-link hide-from-toc">2</h3></td>
            <td><code>as</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Service.path">
            <td><h3 id="Service.path" class="add-link hide-from-toc">3</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>

### ServiceCapability  {#ServiceCapability data-text="ServiceCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=136)*

<p>A service capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ServiceCapability.name">
            <td><h3 id="ServiceCapability.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr></table>

### Storage  {#Storage data-text="Storage"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=408)*

<p>A storage capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Storage.name">
            <td><h3 id="Storage.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Storage.as">
            <td><h3 id="Storage.as" class="add-link hide-from-toc">2</h3></td>
            <td><code>as</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Storage.path">
            <td><h3 id="Storage.path" class="add-link hide-from-toc">3</h3></td>
            <td><code>path</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component/'>fuchsia.component</a>/<a class='link' href='../fuchsia.component/#name'>name</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StorageCapability  {#StorageCapability data-text="StorageCapability"}


*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=153)*

<p>A storage capability</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StorageCapability.name">
            <td><h3 id="StorageCapability.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td>
</td>
        </tr><tr id="StorageCapability.path">
            <td><h3 id="StorageCapability.path" class="add-link hide-from-toc">2</h3></td>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Builder_Build_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Builder_Build_Result data-text="Builder_Build_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=370)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Builder_Build_Result.response">
            <td><h3 id="Builder_Build_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Builder_Build_Response'>Builder_Build_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Builder_Build_Result.err">
            <td><h3 id="Builder_Build_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Capability [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capability data-text="Capability"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=128)*

<p>A capability to be routed</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Capability.protocol">
            <td><h3 id="Capability.protocol" class="add-link hide-from-toc">1</h3></td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#ProtocolCapability'>ProtocolCapability</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability.directory">
            <td><h3 id="Capability.directory" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#DirectoryCapability'>DirectoryCapability</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability.storage">
            <td><h3 id="Capability.storage" class="add-link hide-from-toc">3</h3></td>
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#StorageCapability'>StorageCapability</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability.service">
            <td><h3 id="Capability.service" class="add-link hide-from-toc">4</h3></td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#ServiceCapability'>ServiceCapability</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Capability2 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Capability2 data-text="Capability2"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=379)*

<p>A capability that can be routed around a realm using <code>AddRoute</code>.</p>
<p>Will be renamed to <code>Capability</code> once the other definition under this name
earlier in this file is removed.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Capability2.protocol">
            <td><h3 id="Capability2.protocol" class="add-link hide-from-toc">1</h3></td>
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability2.directory">
            <td><h3 id="Capability2.directory" class="add-link hide-from-toc">2</h3></td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#Directory'>Directory</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability2.storage">
            <td><h3 id="Capability2.storage" class="add-link hide-from-toc">3</h3></td>
            <td><code>storage</code></td>
            <td>
                <code><a class='link' href='#Storage'>Storage</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability2.service">
            <td><h3 id="Capability2.service" class="add-link hide-from-toc">4</h3></td>
            <td><code>service</code></td>
            <td>
                <code><a class='link' href='#Service'>Service</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Capability2.event">
            <td><h3 id="Capability2.event" class="add-link hide-from-toc">5</h3></td>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#Event'>Event</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Component [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Component data-text="Component"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=103)*

<p>A component to be added to the realm, which is either a component
declaration that RealmBuilder should provide or an external URL that should
be referenced in a child decl.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Component.decl">
            <td><h3 id="Component.decl" class="add-link hide-from-toc">1</h3></td>
            <td><code>decl</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.decl/'>fuchsia.component.decl</a>/<a class='link' href='../fuchsia.component.decl/#Component'>Component</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Component.url">
            <td><h3 id="Component.url" class="add-link hide-from-toc">2</h3></td>
            <td><code>url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr><tr id="Component.legacy_url">
            <td><h3 id="Component.legacy_url" class="add-link hide-from-toc">3</h3></td>
            <td><code>legacy_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_Commit_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_Commit_Result data-text="RealmBuilder_Commit_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=256)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_Commit_Result.response">
            <td><h3 id="RealmBuilder_Commit_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Commit_Response'>RealmBuilder_Commit_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_Commit_Result.err">
            <td><h3 id="RealmBuilder_Commit_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_GetComponentDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_GetComponentDecl_Result data-text="RealmBuilder_GetComponentDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=225)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_GetComponentDecl_Result.response">
            <td><h3 id="RealmBuilder_GetComponentDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_GetComponentDecl_Response'>RealmBuilder_GetComponentDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_GetComponentDecl_Result.err">
            <td><h3 id="RealmBuilder_GetComponentDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_Init_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_Init_Result data-text="RealmBuilder_Init_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=194)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_Init_Result.response">
            <td><h3 id="RealmBuilder_Init_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_Init_Response'>RealmBuilder_Init_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_Init_Result.err">
            <td><h3 id="RealmBuilder_Init_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_MarkAsEager_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_MarkAsEager_Result data-text="RealmBuilder_MarkAsEager_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=244)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_MarkAsEager_Result.response">
            <td><h3 id="RealmBuilder_MarkAsEager_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_MarkAsEager_Response'>RealmBuilder_MarkAsEager_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_MarkAsEager_Result.err">
            <td><h3 id="RealmBuilder_MarkAsEager_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_RouteCapability_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_RouteCapability_Result data-text="RealmBuilder_RouteCapability_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=238)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_RouteCapability_Result.response">
            <td><h3 id="RealmBuilder_RouteCapability_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_RouteCapability_Response'>RealmBuilder_RouteCapability_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_RouteCapability_Result.err">
            <td><h3 id="RealmBuilder_RouteCapability_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_SetComponent_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_SetComponent_Result data-text="RealmBuilder_SetComponent_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=206)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_SetComponent_Result.response">
            <td><h3 id="RealmBuilder_SetComponent_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetComponent_Response'>RealmBuilder_SetComponent_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_SetComponent_Result.err">
            <td><h3 id="RealmBuilder_SetComponent_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RealmBuilder_SetMockComponent_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RealmBuilder_SetMockComponent_Result data-text="RealmBuilder_SetMockComponent_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=214)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RealmBuilder_SetMockComponent_Result.response">
            <td><h3 id="RealmBuilder_SetMockComponent_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RealmBuilder_SetMockComponent_Response'>RealmBuilder_SetMockComponent_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RealmBuilder_SetMockComponent_Result.err">
            <td><h3 id="RealmBuilder_SetMockComponent_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError'>RealmBuilderError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddChildFromDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddChildFromDecl_Result data-text="Realm_AddChildFromDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=531)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddChildFromDecl_Result.response">
            <td><h3 id="Realm_AddChildFromDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChildFromDecl_Response'>Realm_AddChildFromDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddChildFromDecl_Result.err">
            <td><h3 id="Realm_AddChildFromDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddChildRealm_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddChildRealm_Result data-text="Realm_AddChildRealm_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=571)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddChildRealm_Result.response">
            <td><h3 id="Realm_AddChildRealm_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChildRealm_Response'>Realm_AddChildRealm_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddChildRealm_Result.err">
            <td><h3 id="Realm_AddChildRealm_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddChild_Result data-text="Realm_AddChild_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=481)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddChild_Result.response">
            <td><h3 id="Realm_AddChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddChild_Response'>Realm_AddChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddChild_Result.err">
            <td><h3 id="Realm_AddChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddLegacyChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddLegacyChild_Result data-text="Realm_AddLegacyChild_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=510)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddLegacyChild_Result.response">
            <td><h3 id="Realm_AddLegacyChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddLegacyChild_Response'>Realm_AddLegacyChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddLegacyChild_Result.err">
            <td><h3 id="Realm_AddLegacyChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddLocalChild_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddLocalChild_Result data-text="Realm_AddLocalChild_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=551)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddLocalChild_Result.response">
            <td><h3 id="Realm_AddLocalChild_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddLocalChild_Response'>Realm_AddLocalChild_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddLocalChild_Result.err">
            <td><h3 id="Realm_AddLocalChild_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_AddRoute_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_AddRoute_Result data-text="Realm_AddRoute_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=668)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_AddRoute_Result.response">
            <td><h3 id="Realm_AddRoute_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_AddRoute_Response'>Realm_AddRoute_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_AddRoute_Result.err">
            <td><h3 id="Realm_AddRoute_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_GetComponentDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_GetComponentDecl_Result data-text="Realm_GetComponentDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=592)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_GetComponentDecl_Result.response">
            <td><h3 id="Realm_GetComponentDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_GetComponentDecl_Response'>Realm_GetComponentDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_GetComponentDecl_Result.err">
            <td><h3 id="Realm_GetComponentDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_GetRealmDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_GetRealmDecl_Result data-text="Realm_GetRealmDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=629)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_GetRealmDecl_Result.response">
            <td><h3 id="Realm_GetRealmDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_GetRealmDecl_Response'>Realm_GetRealmDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_GetRealmDecl_Result.err">
            <td><h3 id="Realm_GetRealmDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_ReadOnlyDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_ReadOnlyDirectory_Result data-text="Realm_ReadOnlyDirectory_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=687)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_ReadOnlyDirectory_Result.response">
            <td><h3 id="Realm_ReadOnlyDirectory_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_ReadOnlyDirectory_Response'>Realm_ReadOnlyDirectory_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_ReadOnlyDirectory_Result.err">
            <td><h3 id="Realm_ReadOnlyDirectory_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_ReplaceComponentDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_ReplaceComponentDecl_Result data-text="Realm_ReplaceComponentDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=622)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_ReplaceComponentDecl_Result.response">
            <td><h3 id="Realm_ReplaceComponentDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_ReplaceComponentDecl_Response'>Realm_ReplaceComponentDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_ReplaceComponentDecl_Result.err">
            <td><h3 id="Realm_ReplaceComponentDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Realm_ReplaceRealmDecl_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_ReplaceRealmDecl_Result data-text="Realm_ReplaceRealmDecl_Result"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=642)*



<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Realm_ReplaceRealmDecl_Result.response">
            <td><h3 id="Realm_ReplaceRealmDecl_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_ReplaceRealmDecl_Response'>Realm_ReplaceRealmDecl_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Realm_ReplaceRealmDecl_Result.err">
            <td><h3 id="Realm_ReplaceRealmDecl_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RealmBuilderError2'>RealmBuilderError2</a></code>
            </td>
            <td>
</td>
        </tr></table>

### RouteEndpoint [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#RouteEndpoint data-text="RouteEndpoint"}
*Defined in [fuchsia.component.test/realm_builder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=160)*

<p>The endpoint of a capability route, describing either the provider or
consumer of a capability.</p>


<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="RouteEndpoint.component">
            <td><h3 id="RouteEndpoint.component" class="add-link hide-from-toc">1</h3></td>
            <td><code>component</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr><tr id="RouteEndpoint.above_root">
            <td><h3 id="RouteEndpoint.above_root" class="add-link hide-from-toc">2</h3></td>
            <td><code>above_root</code></td>
            <td>
                <code><a class='link' href='#AboveRoot'>AboveRoot</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RouteEndpoint.debug">
            <td><h3 id="RouteEndpoint.debug" class="add-link hide-from-toc">3</h3></td>
            <td><code>debug</code></td>
            <td>
                <code><a class='link' href='#Debug'>Debug</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LOCAL_COMPONENT_NAME_KEY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=20">LOCAL_COMPONENT_NAME_KEY</a></td>
            <td><code>LOCAL_COMPONENT_NAME</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_DIRECTORY_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=440">MAX_DIRECTORY_ENTRIES</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_LEN_ROUTE_ENDPOINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=91">MAX_LEN_ROUTE_ENDPOINTS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_MOCK_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component.test/realm_builder.fidl;l=90">MAX_MOCK_ID_LENGTH</a></td>
            <td>
                    <code>1000</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



