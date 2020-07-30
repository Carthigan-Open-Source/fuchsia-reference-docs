[TOC]

# fuchsia.session


## **PROTOCOLS**

## ElementController {#ElementController}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#39)*


### GetAnnotations {#fuchsia.session/ElementController.GetAnnotations}

<p>Returns the current <code>Annotations</code> for the controlled element.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementController_GetAnnotations_Result'>ElementController_GetAnnotations_Result</a></code>
            </td>
        </tr></table>

### SetAnnotations {#fuchsia.session/ElementController.SetAnnotations}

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

## ElementManager {#ElementManager}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#22)*

<p>The ElementManager is responsible for service requests to add elements to a
session.</p>
<p>An Element is a component which is expected to be instantiated as a child
of the session and interact with the user in some way.</p>
<p>For example, a component acting as an element proposer may be listening to
the network for instructions to display an element to the user. When such
a network command is received, the element proposer proposes to add an
element to the session via the <code>ElementManager</code> protocol.</p>

### ProposeElement {#fuchsia.session/ElementManager.ProposeElement}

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

## GraphicalPresenter {#GraphicalPresenter}
*Defined in [fuchsia.session/graphical_presenter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/graphical_presenter.fidl#22)*

<p>A <code>GraphicalPresenter</code> organizes and presents graphical views.</p>
<p>The presented views can be annotated with <code>fuchsia.session.Annotations</code> to communicate
presentation properties to the <code>GraphicalPresenter</code>.</p>
<p>The <code>GraphicalPresenter</code> protocol is used, for example, when a session component written
in Rust wants to delegate presenting element views to a child component written in
Flutter.</p>
<p>For example, a session component that manages the lifecycle of elements may delegate
presentation of element views to a different child component that implements
<code>GraphicalPresenter</code>.</p>

### PresentView {#fuchsia.session/GraphicalPresenter.PresentView}

<p>Presents the view described by <code>view_spec</code>.</p>
<p><code>view_controller_request</code> allows clients to control aspects of the presented view.
If the <code>view_controller_request</code> is closed by the <code>GraphicalPresenter</code>, the client
can assume that the view is no longer being presented.</p>
<p>If the client closes the <code>view_controller_request</code>, or there is no request, the
<code>GraphicalPresenter</code> may dismiss the view at any time with no signal to the
client.</p>
<p>The client is notified of view events via the <code>ViewController</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_spec</code></td>
            <td>
                <code><a class='link' href='#ViewSpec'>ViewSpec</a></code>
            </td>
        </tr><tr>
            <td><code>view_controller_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ViewController'>ViewController</a>&gt;?</code>
            </td>
        </tr></table>



## Launcher {#Launcher}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#11)*

<p>A protocol used to launch sessions.</p>

### LaunchSession {#fuchsia.session/Launcher.LaunchSession}

<p>Launches the session detailed in <code>configuration</code>.</p>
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

### RestartSession {#fuchsia.session/Launcher.RestartSession}

<p>Restarts the current session.</p>
<p>An error is returned if there is no current session or the session failed to restart.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Launcher_RestartSession_Result'>Launcher_RestartSession_Result</a></code>
            </td>
        </tr></table>

## ViewController {#ViewController}
*Defined in [fuchsia.session/graphical_presenter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/graphical_presenter.fidl#79)*

<p>A <code>ViewController</code> gives clients of <code>GraphicalPresenter</code> control over the views
they present.</p>
<p>EPITAPH</p>
<p>This interface uses a FIDL epitaph to indicate that the view:</p>
<ul>
<li>failed to be presented: <code>INVALID_VIEW_SPEC</code></li>
<li>presentation was rejected: <code>REJECTED</code></li>
<li>view was dismissed: <code>ZX_OK</code></li>
</ul>

### Annotate {#fuchsia.session/ViewController.Annotate}

<p>Annotates the view with <code>annotations</code>.
The presenter must observe incoming annotation requests and update
the presentation accordingly.</p>
<p>The presenter must adhere to the following rules for annotation updates:</p>
<ul>
<li>Annotations are added when their <code>Annotation.key</code> was not present in a previous
set of annotations.</li>
<li>Annotations are updated when their <code>Annotation.value</code> is non-null.</li>
<li>Annotations are deleted when their <code>Annotation.value</code> is null.</li>
</ul>
<p>When the <code>Annotate</code> call returns, clients can assume that annotations have
been updated and incorporated into the presentation.</p>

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
    </table>

### Dismiss {#fuchsia.session/ViewController.Dismiss}

<p>Instructs the presenter to dismiss the associated view.</p>
<p>This call results in the <code>ViewController</code> being closed with a
<code>ZX_OK</code> epitaph once any exit animation has been performed, the
view/view holder connection has been severed, and the component
instance serving the view can be terminated.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnPresented {#fuchsia.session/ViewController.OnPresented}

<p>Informs the view controller that the view was presented successfully.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### AdditionalCapabilities {#AdditionalCapabilities}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#85)*

<p>Provides a list of capabilities to be offered to a proposed element, and a Directory from which
another component can connect to the implementations of those capabilities.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>A list of capabilities by absolute path name, relative to the given host_directory (for
example, &quot;/svc/fuchsia.util.SomeService&quot;).</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>host_directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>The <code>Directory</code> from which the capabilities are served.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Annotation {#Annotation}
*Defined in [fuchsia.session/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/annotation.fidl#22)*

<p>An annotation defined dynamically by key/value pair.</p>
<p>The <code>Key</code>, <code>Value</code> type, and legal values are not enforced by the Session Framework. Cooperating
components that exchange annotations must define and validate annotation entries based on their
own conventions.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>An identfier for this annotation.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a>?</code>
            </td>
            <td><p>The content of this annotation.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ElementController_GetAnnotations_Response {#ElementController_GetAnnotations_Response}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ElementController_SetAnnotations_Response {#ElementController_SetAnnotations_Response}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ElementManager_ProposeElement_Response {#ElementManager_ProposeElement_Response}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Launcher_LaunchSession_Response {#Launcher_LaunchSession_Response}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Launcher_RestartSession_Response {#Launcher_RestartSession_Response}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### AnnotationError {#AnnotationError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/annotation.fidl#31)*

<p>Error returned from calls to SetAnnotations() or GetAnnotations().</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>REJECTED</code></td>
            <td><code>1</code></td>
            <td><p>The session rejected the annotations to add to the controlled element.
Reasons for rejection may be due to annotations that violate defined
type constraints, such as:</p>
<ul>
<li>The <code>Value</code> size exceeds the maximum length.</li>
<li>The total number of annotations on an element exceeds <code>MAX</code></li>
</ul>
</td>
        </tr><tr>
            <td><code>NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>The element failed to return the annotations from a call to get_annotations()/
Reasons for the failure may be due to inability to read buffer bytes.</p>
</td>
        </tr></table>

### LaunchSessionError {#LaunchSessionError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#25)*

<p>Errors returned when a session fails to launch or restart.</p>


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

### ProposeElementError {#ProposeElementError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#51)*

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
            <td><p>The session rejected the proposal to add the element. Reasons may include
errors with components of the ElementSpec. (See <code>AnnotationError</code> for
some specific examples.)</p>
</td>
        </tr></table>

### ViewControllerEpitaph {#ViewControllerEpitaph}
Type: <code>uint32</code>

*Defined in [fuchsia.session/graphical_presenter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/graphical_presenter.fidl#38)*

<p>Errors returned by <code>GraphicalPresenter.PresentView</code>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INVALID_VIEW_SPEC</code></td>
            <td><code>1</code></td>
            <td><p>The provided <code>ViewSpec</code> was missing a valid <code>ViewHolderToken</code>.</p>
</td>
        </tr><tr>
            <td><code>REJECTED</code></td>
            <td><code>2</code></td>
            <td><p>The presenter rejected the request to present the view.</p>
</td>
        </tr></table>



## **TABLES**

### Annotations {#Annotations}


*Defined in [fuchsia.session/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/annotation.fidl#48)*

<p>Contains the annotations applied to an Element.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>custom_annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;</code>
            </td>
            <td><p>A list of dynamically-defined annotations.</p>
</td>
        </tr></table>

### ElementSpec {#ElementSpec}


*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#62)*

<p>Describes an Element to be added to a session.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The component URL of the Element.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td><p>Initial metadata on the element. Optional.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>additional_capabilities</code></td>
            <td>
                <code><a class='link' href='#AdditionalCapabilities'>AdditionalCapabilities</a></code>
            </td>
            <td><p>Requests the Element Manager forward the given capabilities to the component at launch.
The Element Manager should forward these capabilities to the relevant Runner, and the
Runner should expose these capabilities to the launched component's incoming namespace.
(This mechanism allows backward compatibility for Runners to launch v1 (<code>.cmx</code>) components
that require additional services.)</p>
</td>
        </tr></table>

### SessionConfiguration {#SessionConfiguration}


*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#34)*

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

### ViewSpec {#ViewSpec}


*Defined in [fuchsia.session/graphical_presenter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/graphical_presenter.fidl#46)*

<p>A <code>ViewSpec</code> contains all the information <code>GraphicalPresenter</code> needs to present a view.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
            <td><p>The view holder token for the presented view.
Required.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
            <td><p>The <code>ViewRef</code> of the presented view.
Required.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td><p>The annotations associated with the presented view.</p>
<p>The presenter must observe incoming annotations and update the presentation
accordingly.</p>
<p>For views that come from elements, the annotations are expected to be the same
as the annotations for the element. For example, if the <code>GraphicalPresenter</code>
component uses <code>ElementManager</code> to add an element to the session, and gives it
an annotation, the presenter can expect that annotation to be passed back in
<code>ViewSpec.annotations</code> for the associated view.</p>
<p>Optional.</p>
</td>
        </tr></table>



## **UNIONS**

### ElementController_GetAnnotations_Result {#ElementController_GetAnnotations_Result}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#47)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementController_GetAnnotations_Response'>ElementController_GetAnnotations_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td></td>
        </tr></table>

### ElementController_SetAnnotations_Result {#ElementController_SetAnnotations_Result}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#44)*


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

### ElementManager_ProposeElement_Result {#ElementManager_ProposeElement_Result}
*Defined in [fuchsia.session/element_manager.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/element_manager.fidl#36)*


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

### Launcher_RestartSession_Result {#Launcher_RestartSession_Result}
*Defined in [fuchsia.session/launcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/launcher.fidl#21)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_RestartSession_Response'>Launcher_RestartSession_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchSessionError'>LaunchSessionError</a></code>
            </td>
            <td></td>
        </tr></table>

### Value {#Value}
*Defined in [fuchsia.session/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.session/annotation.fidl#12)*

<p>The value of a <a class='link' href='#Entry'>Entry</a>.</p>
<p>The actual field used depends on the type of annotation.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>text</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
        </tr></table>







