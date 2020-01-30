[TOC]

# fuchsia.session


## **PROTOCOLS**

## ElementManager {#ElementManager}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#27)*

<p>The ElementManager is responsible for service requests to add elements to a
session.</p>
<p>An Element is a component which is expected to be instantiated as a child
of the session and interact with the user in some way.</p>
<p>For example, a component acting as an element proposer may be listening to
the network for instructions to display an element to the user. When such
a network command is received, the element proposer proposes to add an
element to the session via the <code>ElementManager</code> protocol.</p>

### ProposeElement {#ProposeElement}

<p>Proposes to add an Element to the session.</p>
<p>If <code>ProposeElement()</code> returns without error, the caller can assume
the element is now part of the session. However, whether or not the
element component is actively running, or not, is left to the session's
discretion. For example, a session may decide to conserve resources by
suspending an element which is not in focus, or delay the running of an
element until a more appropriate time.</p>
<p><code>spec</code> describes the Element to add.
<code>element_controller</code> can be used to set and get annotations on the Element
created by the <code>ElementManager</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#ElementSpec'>ElementSpec</a></code>
            </td>
        </tr><tr>
            <td><code>element_controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ElementController'>ElementController</a>&gt;?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementManager_ProposeElement_Result'>ElementManager_ProposeElement_Result</a></code>
            </td>
        </tr></table>

## ElementController {#ElementController}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#44)*


### SetAnnotations {#SetAnnotations}

<p>The server is expected to adhere to the following conventions:</p>
<ul>
<li>If a key is new, a new annotation is added.</li>
<li>If a key already exists, the annotation is updated.</li>
<li>If a key exists with a null value, the annotation is deleted.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementController_SetAnnotations_Result'>ElementController_SetAnnotations_Result</a></code>
            </td>
        </tr></table>

### GetAnnotations {#GetAnnotations}

<p>Returns the current <code>annotations</code> for the controlled element.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
        </tr></table>

## Launcher {#Launcher}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#11)*

<p>A protocol used to launch sessions.</p>

### LaunchSession {#LaunchSession}

<p>Launches the session detailed in |configuration|.</p>
<p>If a session is currently running, the component associated with the running session will
be destroyed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#SessionConfiguration'>SessionConfiguration</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Launcher_LaunchSession_Result'>Launcher_LaunchSession_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ElementManager_ProposeElement_Response {#ElementManager_ProposeElement_Response}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ElementController_SetAnnotations_Response {#ElementController_SetAnnotations_Response}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Launcher_LaunchSession_Response {#Launcher_LaunchSession_Response}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ProposeElementError {#ProposeElementError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#56)*

<p>Errors which can be returned when attempting to add elements to a session.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td><p>There was an error resolving the element's component url.</p>
</td>
        </tr><tr>
            <td><code>REJECTED</code></td>
            <td><code>2</code></td>
            <td><p>The session rejected the proposal to add the element.</p>
</td>
        </tr></table>

### AnnotationError {#AnnotationError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#65)*

<p>Error returned from calls to SetAnnotations().</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>REJECTED</code></td>
            <td><code>1</code></td>
            <td><p>The session rejected the annotations to add to the controlled element.</p>
</td>
        </tr></table>

### LaunchSessionError {#LaunchSessionError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#20)*

<p>Errors returned when a session fails to launch.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td><p>There was an error resolving the session's component url.</p>
</td>
        </tr><tr>
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td><p>The session failed to launch.</p>
</td>
        </tr></table>



## **TABLES**

### Annotations {#Annotations}


*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#11)*

<p>Describes the annotations which is metadata that describes an element.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>custom_annotations</code></td>
            <td>
                <code><a class='link' href='../fuchsia.data/'>fuchsia.data</a>/<a class='link' href='../fuchsia.data/#Dictionary'>Dictionary</a></code>
            </td>
            <td><p>The user-defined annotations.</p>
</td>
        </tr></table>

### ElementSpec {#ElementSpec}


*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#71)*

<p>Describes an Element to be added to a session.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>component_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The component URL of the Element.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td><p>Initial <code>Annotations</code> on the element. Optional.</p>
</td>
        </tr></table>

### SessionConfiguration {#SessionConfiguration}


*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#29)*

<p>Describes a session to launch.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>session_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The component URL of the session.</p>
</td>
        </tr></table>



## **UNIONS**

### ElementManager_ProposeElement_Result {#ElementManager_ProposeElement_Result}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementManager_ProposeElement_Response'>ElementManager_ProposeElement_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ProposeElementError'>ProposeElementError</a></code>
            </td>
            <td></td>
        </tr></table>

### ElementController_SetAnnotations_Result {#ElementController_SetAnnotations_Result}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementController_SetAnnotations_Response'>ElementController_SetAnnotations_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td></td>
        </tr></table>

### Launcher_LaunchSession_Result {#Launcher_LaunchSession_Result}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_LaunchSession_Response'>Launcher_LaunchSession_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchSessionError'>LaunchSessionError</a></code>
            </td>
            <td></td>
        </tr></table>









