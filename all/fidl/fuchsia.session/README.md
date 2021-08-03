<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.session



## **PROTOCOLS**

## ElementController {#ElementController}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=75)*

<p>An interface that gives clients of <code>ElementManager</code> (element proposers) control
over the proposed element's lifecycle and annotations.</p>
<h2>Lifecycle</h2>
<p>The client must keep <code>ElementController</code> connected to ensure the element
remains in the session and is not destroyed. Once <code>ElementController</code> is closed,
the element and its component will be terminated. The element may also terminate
itself, which will cause <code>ElementController</code> to close.</p>


### GetAnnotations {#ElementController.GetAnnotations}

<p>Returns the current <code>Annotations</code> for the element.</p>
<ul>
<li>error <code>AnnotationError.NOT_FOUND</code> if the annotations could not be read.</li>
</ul>


#### Request {#ElementController.GetAnnotations_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ElementController.GetAnnotations_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementController_GetAnnotations_Result'>ElementController_GetAnnotations_Result</a></code>
            </td>
        </tr></table>

### SetAnnotations {#ElementController.SetAnnotations}

<p>Adds, updates, or removes annotations on the element.</p>
<p>When <code>annotations.custom_annotations</code> is specified, the server is
expected to adhere to the following conventions:</p>
<ul>
<li>
<p>If a key is new, a new annotation is added</p>
</li>
<li>
<p>If a key already exists and the value is not null,
the annotation value is updated</p>
</li>
<li>
<p>If a key already exists and the value is null,
the annotation is deleted</p>
</li>
<li>
<p>error <code>AnnotationError.REJECTED</code> if the <code>annotations</code> could not be set
(the exact reason depends on the session implementation;
see <a class='link' href='#AnnotationError.REJECTED'>AnnotationError.REJECTED</a> for some specific examples)</p>
</li>
</ul>


#### Request {#ElementController.SetAnnotations_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
        </tr></table>


#### Response {#ElementController.SetAnnotations_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementController_SetAnnotations_Result'>ElementController_SetAnnotations_Result</a></code>
            </td>
        </tr></table>

## ElementManager {#ElementManager}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=25)*

<p>An interface used to add elements to a session.</p>
<p>An <em>element</em> is a component that is expected to be instantiated as a child
of the session and to interact with the user in some way. An <em>element proposer</em>
is a component that calls <code>ProposeElement</code> to add an element to the session.</p>
<p>The session will typically implement <code>ElementManager</code> and provide it
to its child element proposers.</p>
<p>For example, an element proposer may be a non-interactive application that
listens to the network for a command to display an element to the user.
When it receives the command, the element proposer proposes to add an
element to the session via the <code>ElementManager</code> protocol. Similarly,
the element proposer may be part of an interactive user interface that
proposes elements based on user input.</p>


### ProposeElement {#ElementManager.ProposeElement}

<p>Proposes to add an element to the session.</p>
<p>If <code>ProposeElement</code> returns without error, the caller can assume
the element is now part of the session. However, whether or not the
element component is actively running, or not, depends on the session
implementation. For example, a session may decide to conserve resources by
suspending an element which is not visible, or delay the running of an
element until a more appropriate time.</p>
<h2>ElementSpec</h2>
<ul>
<li><code>spec.component_url</code> is required</li>
</ul>
<p>If <code>spec.additional_services</code> is specified,</p>
<ul>
<li>
<p><code>spec.component_url</code> must point to a CFv1 component
(<code>additional_services</code> is not supported for CFv2 components)</p>
</li>
<li>
<p>The <a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList.host_directory'>ServiceList.host_directory</a> field in
<code>spec.additional_services</code> must be set to a channel to a directory hosting
the services (<a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList.provider'>ServiceList.provider</a> is not supported
and must be null)</p>
</li>
</ul>
<ul>
<li><code>spec</code> describes the element to add</li>
<li><code>element_controller</code> can be used to observe and affect the lifecycle of the
element, and to set and get annotations on the element</li>
</ul>
<ul>
<li>error <code>ProposeElementError.NOT_FOUND</code> if <code>spec.component_url</code> is
missing or could not be resolved</li>
<li>error <code>ProposeElementError.REJECTED</code> if <code>spec.additional_services</code> is
specified for a CFv2 <code>spec.component_url</code></li>
<li>error <code>ProposeElementError.REJECTED</code> if <code>spec.additional_services</code>
does not have a valid <a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList.host_directory'>ServiceList.host_directory</a></li>
<li>error <code>ProposeElementError.REJECTED</code> if <code>spec.additional_services</code>
contains a non-null <a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList.provider'>ServiceList.provider</a></li>
</ul>


#### Request {#ElementManager.ProposeElement_Request}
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


#### Response {#ElementManager.ProposeElement_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ElementManager_ProposeElement_Result'>ElementManager_ProposeElement_Result</a></code>
            </td>
        </tr></table>

## GraphicalPresenter {#GraphicalPresenter}
*Defined in [fuchsia.session/graphical_presenter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/graphical_presenter.fidl;l=17)*

<p>An interface used to present graphical views.</p>
<p>The <code>GraphicalPresenter</code> protocol is typically implemented by a session component or
its child that presents element views.</p>
<p>The presented views can be annotated with <code>fuchsia.session.Annotations</code> to communicate
presentation properties to the <code>GraphicalPresenter</code>.</p>
<p><b>DEPRECATED </b>- Use fuchsia.element.GraphicalPresenter</p>

### PresentView {#GraphicalPresenter.PresentView}

<p>Presents the view described by <code>view_spec</code>.</p>
<h2>ViewSpec</h2>
<p><code>view_spec.view_holder_token</code> and <code>view_spec.view_ref</code> must be valid,
otherwise <code>PresentView</code> will fail with <code>ViewControllerEpitaph.INVALID_VIEW_SPEC</code>.</p>
<h2>ViewController</h2>
<p><code>view_controller_request</code> allows clients to receive a <code>ViewController</code> for the
presented view. The client can use the <code>ViewController</code> to control the view's
presentation and receive events.</p>
<p>If <code>view_controller_request</code> is closed, the client can assume that the view is
no longer being presented, and will not be presented in the future.</p>
<p>If the client closes the <code>view_controller_request</code>, or does not provide a request
to <code>PresentView</code>, the view may be dismissed at any time with no signal to the client.</p>
<h2>Errors</h2>
<p><code>PresentView</code> errors are signaled by closing <code>view_controller_request</code>
with an epitaph, <code>ViewControllerEpitaph</code>. See <a class='link' href='#ViewController'>ViewController</a>.</p>
<ul>
<li><code>view_spec</code> describes the view to present</li>
<li><code>view_controller_request</code> an optional request for a controller for the view</li>
</ul>


#### Request {#GraphicalPresenter.PresentView_Request}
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
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=10)*

<p>A protocol used to launch sessions.</p>


### Launch {#Launcher.Launch}

<p>Launches the session detailed in <code>configuration</code>.</p>
<p>If a session is currently running, the component associated with the running
session will be destroyed.</p>
<ul>
<li><code>configuration</code> describes the session to launch.</li>
</ul>
<ul>
<li>error <code>LaunchError.INVALID_ARGS</code> if <code>configuration.session_url</code> is not set.</li>
<li>error <code>LaunchError.NOT_FOUND</code> if <code>configuration.session_url</code>
could not be resolved.</li>
<li>error <code>LaunchError.DESTROY_COMPONENT_FAILED</code> if an existing session component
could not be destroyed. The existing session remains running at this point.</li>
<li>error <code>LaunchError.CREATE_COMPONENT_FAILED</code> if the session component
could not be started. No session will be running at this point.</li>
</ul>


#### Request {#Launcher.Launch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#LaunchConfiguration'>LaunchConfiguration</a></code>
            </td>
        </tr></table>


#### Response {#Launcher.Launch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Result'>Launcher_Launch_Result</a></code>
            </td>
        </tr></table>

## Restarter {#Restarter}
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=46)*

<p>A protocol used to restart the currently running session.</p>


### Restart {#Restarter.Restart}

<p>Restarts the session.</p>
<ul>
<li>error <code>RestartError.NOT_RUNNING</code> if there is no
currently running session to restart.</li>
<li>error <code>RestartError.DESTROY_COMPONENT_FAILED</code> if an existing session component
could not be destroyed. The existing session remains running at this point.</li>
<li>error <code>RestartError.CREATE_COMPONENT_FAILED</code> if the session component
could not be started. No session will be running at this point.</li>
</ul>


#### Request {#Restarter.Restart_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Restarter.Restart_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Restarter_Restart_Result'>Restarter_Restart_Result</a></code>
            </td>
        </tr></table>

## ViewController {#ViewController}
*Defined in [fuchsia.session/graphical_presenter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/graphical_presenter.fidl;l=108)*

<p>An interface that gives clients of <code>GraphicalPresenter</code> control over a view
that was presented.</p>
<h2>Lifecycle</h2>
<p>The client must keep <code>ViewController</code> connected to ensure the view is
presented. Once <code>ViewController</code> is closed, the view will be
permanently dismissed.</p>
<p>For example, if the view originates from an element, the component
that manages the element's lifecycle may choose to stop the element's
component once the <code>ViewController</code> is closed.</p>
<h2>Epitaph</h2>
<p>This protocol is closed with an epitaph:</p>
<ul>
<li><code>ViewControllerEpitaph.INVALID_VIEW_SPEC</code> if the view failed to be
presented because of a malformed <code>ViewSpec</code>
(see <a class='link' href='#GraphicalPresenter.PresentView'>GraphicalPresenter.PresentView</a>)</li>
<li><code>ViewControllerEpitaph.REJECTED</code> if the presenter rejected the request
to present the view (see <a class='link' href='#GraphicalPresenter.PresentView'>GraphicalPresenter.PresentView</a>)</li>
<li><code>ViewControllerEpitaph.ZX_OK</code> when the view is dismissed</li>
</ul>
<p><b>DEPRECATED </b>- Use fuchsia.element.ViewController</p>

### Annotate {#ViewController.Annotate}

<p>Annotates the view with <code>annotations</code>.</p>
<p>The presenter must observe incoming annotation requests and update
the presentation accordingly.</p>
<p>The presenter must adhere to the following rules for annotation updates:</p>
<ul>
<li>Annotations are added when their <code>Annotation.key</code> was not present in a
previous set of annotations</li>
<li>Annotations are updated when their <code>Annotation.value</code> is non-null</li>
<li>Annotations are deleted when their <code>Annotation.value</code> is null</li>
</ul>
<p>When the <code>Annotate</code> call returns, clients can assume that annotations have
been updated and incorporated into the presentation.</p>


#### Request {#ViewController.Annotate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
        </tr></table>


#### Response {#ViewController.Annotate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Dismiss {#ViewController.Dismiss}

<p>Instructs the presenter to dismiss the associated view.</p>
<p>This call results in the <code>ViewController</code> being closed with a
<code>ZX_OK</code> epitaph once any exit animation has been performed, the
view/view holder connection has been severed, and the component
instance serving the view can be terminated.</p>


#### Request {#ViewController.Dismiss_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnPresented {#ViewController.OnPresented}

<p>Informs the view controller that the view was presented successfully.</p>




#### Response {#ViewController.OnPresented_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Annotation [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Annotation data-text="Annotation"}
*Defined in [fuchsia.session/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/annotation.fidl;l=21)*

<p>An annotation defined dynamically by key/value pair.</p>
<p>The Session Framework does not constrain the contents of <code>key</code> and <code>value</code>
in any way. Cooperating components that exchange annotations must define
and validate annotation entries based on their own conventions.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Annotation.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>An identfier for this annotation.</p>

</td>
            <td>No default</td>
        </tr><tr id="Annotation.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a>?</code>
            </td>
            <td><p>The content of this annotation.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ElementController_GetAnnotations_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementController_GetAnnotations_Response data-text="ElementController_GetAnnotations_Response"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=97)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ElementController_GetAnnotations_Response.annotations">
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ElementController_SetAnnotations_Response  {#ElementController_SetAnnotations_Response data-text="ElementController_SetAnnotations_Response"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=92)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ElementManager_ProposeElement_Response  {#ElementManager_ProposeElement_Response data-text="ElementManager_ProposeElement_Response"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=63)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Launcher_Launch_Response  {#Launcher_Launch_Response data-text="Launcher_Launch_Response"}
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Restarter_Restart_Response  {#Restarter_Restart_Response data-text="Restarter_Restart_Response"}
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=55)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### AnnotationError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AnnotationError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/annotation.fidl;l=30)*

<p>Error returned from methods that operate on annotations.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AnnotationError.REJECTED">
            <td><code>REJECTED</code></td>
            <td><code>1</code></td>
            <td><p>The session rejected the provided annotations.</p>
<p>Reasons for rejection may be due to annotations that violate defined
type constraints, such as:</p>
<ul>
<li>The <code>Value</code> size exceeds the maximum length</li>
<li>The total number of annotations on an element exceeds <code>MAX</code></li>
</ul>

</td>
        </tr><tr id="AnnotationError.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>The annotations on an element could not be returned.</p>
<p>Reasons for this failure may be due to inability to read buffer bytes.</p>

</td>
        </tr></table>

### LaunchError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LaunchError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=30)*

<p>An error that occurs when launching a session.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LaunchError.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>1</code></td>
            <td><p>The session's <code>LaunchConfiguration</code> is malformed.</p>

</td>
        </tr><tr id="LaunchError.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>There was an error resolving the session's component URL.</p>

</td>
        </tr><tr id="LaunchError.DESTROY_COMPONENT_FAILED">
            <td><code>DESTROY_COMPONENT_FAILED</code></td>
            <td><code>3</code></td>
            <td><p>The session component could not be destroyed.</p>

</td>
        </tr><tr id="LaunchError.CREATE_COMPONENT_FAILED">
            <td><code>CREATE_COMPONENT_FAILED</code></td>
            <td><code>4</code></td>
            <td><p>The session component could not be created.</p>

</td>
        </tr></table>

### ProposeElementError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ProposeElementError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=103)*

<p>Errors that can be returned when attempting to add elements to a session.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ProposeElementError.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td><p>The element's component URL could not be resolved.</p>

</td>
        </tr><tr id="ProposeElementError.REJECTED">
            <td><code>REJECTED</code></td>
            <td><code>2</code></td>
            <td><p>The session rejected the proposal to add the element.</p>
<p>This may be because of a malformed <code>ElementSpec</code>.</p>

</td>
        </tr></table>

### RestartError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RestartError}
Type: <code>uint32</code>

*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=59)*

<p>An error that occurs when restarting a session.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RestartError.NOT_RUNNING">
            <td><code>NOT_RUNNING</code></td>
            <td><code>1</code></td>
            <td><p>There is no currently running session to restart.</p>

</td>
        </tr><tr id="RestartError.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>2</code></td>
            <td><p>There was an error resolving the session's component URL.</p>

</td>
        </tr><tr id="RestartError.DESTROY_COMPONENT_FAILED">
            <td><code>DESTROY_COMPONENT_FAILED</code></td>
            <td><code>3</code></td>
            <td><p>The session component could not be destroyed.</p>

</td>
        </tr><tr id="RestartError.CREATE_COMPONENT_FAILED">
            <td><code>CREATE_COMPONENT_FAILED</code></td>
            <td><code>4</code></td>
            <td><p>The session component could not be created.</p>

</td>
        </tr></table>

### ViewControllerEpitaph [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ViewControllerEpitaph}
Type: <code>uint32</code>

*Defined in [fuchsia.session/graphical_presenter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/graphical_presenter.fidl;l=52)*

<p>Epitaph returned when <code>ViewController</code> is closed to signal an error.</p>
<p><b>DEPRECATED </b>- Not applicable to fuchsia.element.GraphicalPresenter</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ViewControllerEpitaph.INVALID_VIEW_SPEC">
            <td><code>INVALID_VIEW_SPEC</code></td>
            <td><code>1</code></td>
            <td><p>The provided <code>ViewSpec</code> was missing a valid <code>ViewHolderToken</code>.</p>

</td>
        </tr><tr id="ViewControllerEpitaph.REJECTED">
            <td><code>REJECTED</code></td>
            <td><code>2</code></td>
            <td><p>The presenter rejected the request to present the view.</p>

</td>
        </tr></table>



## **TABLES**

### Annotations [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Annotations data-text="Annotations"}


*Defined in [fuchsia.session/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/annotation.fidl;l=47)*

<p>The annotations applied to an element.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Annotations.custom_annotations">
            <td>1</td>
            <td><code>custom_annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;</code>
            </td>
            <td><p>A list of dynamically-defined annotations.</p>

</td>
        </tr></table>

### ElementSpec [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementSpec data-text="ElementSpec"}


*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=114)*

<p>Description of an element to be added to a session.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ElementSpec.component_url">
            <td>1</td>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
            <td><p>The component URL of the element. Required.</p>

</td>
        </tr><tr id="ElementSpec.annotations">
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code><a class='link' href='#Annotations'>Annotations</a></code>
            </td>
            <td><p>Initial annotations on the element. Optional.</p>

</td>
        </tr><tr id="ElementSpec.additional_services">
            <td>3</td>
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ServiceList'>ServiceList</a></code>
            </td>
            <td><p>A list of services passed to the Element. Optional.</p>

</td>
        </tr></table>

### LaunchConfiguration  {#LaunchConfiguration data-text="LaunchConfiguration"}


*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=74)*

<p>Describes a session to launch.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LaunchConfiguration.session_url">
            <td>1</td>
            <td><code>session_url</code></td>
            <td>
                <code>string[4096]</code>
            </td>
            <td><p>The component URL of the session.</p>

</td>
        </tr></table>

### ViewSpec [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ViewSpec data-text="ViewSpec"}


*Defined in [fuchsia.session/graphical_presenter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/graphical_presenter.fidl;l=62)*

<p>A description of a view that can be presented by a <code>GraphicalPresenter</code>.</p>
<p><b>DEPRECATED </b>- Use fuchsia.element.ViewSpec</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ViewSpec.view_holder_token">
            <td>1</td>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
            <td><p>The view holder token for the presented view.</p>

</td>
        </tr><tr id="ViewSpec.view_ref">
            <td>2</td>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
            <td><p>The <code>ViewRef</code> of the presented view.</p>

</td>
        </tr><tr id="ViewSpec.annotations">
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

### ElementController_GetAnnotations_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ElementController_GetAnnotations_Result data-text="ElementController_GetAnnotations_Result"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ElementController_GetAnnotations_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementController_GetAnnotations_Response'>ElementController_GetAnnotations_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ElementController_GetAnnotations_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ElementController_SetAnnotations_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ElementController_SetAnnotations_Result data-text="ElementController_SetAnnotations_Result"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=92)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ElementController_SetAnnotations_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementController_SetAnnotations_Response'>ElementController_SetAnnotations_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ElementController_SetAnnotations_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AnnotationError'>AnnotationError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ElementManager_ProposeElement_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ElementManager_ProposeElement_Result data-text="ElementManager_ProposeElement_Result"}
*Defined in [fuchsia.session/element_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/element_manager.fidl;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ElementManager_ProposeElement_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ElementManager_ProposeElement_Response'>ElementManager_ProposeElement_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ElementManager_ProposeElement_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ProposeElementError'>ProposeElementError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Launcher_Launch_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Launcher_Launch_Result data-text="Launcher_Launch_Result"}
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Launcher_Launch_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Launcher_Launch_Response'>Launcher_Launch_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Launcher_Launch_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Restarter_Restart_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Restarter_Restart_Result data-text="Restarter_Restart_Result"}
*Defined in [fuchsia.session/launcher.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/launcher.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Restarter_Restart_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Restarter_Restart_Response'>Restarter_Restart_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Restarter_Restart_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RestartError'>RestartError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Value [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Value data-text="Value"}
*Defined in [fuchsia.session/annotation.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.session/annotation.fidl;l=11)*

<p>The value of an <a class='link' href='#Annotation'>Annotation</a>.</p>
<p>The actual field used depends on the type of annotation.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Value.text">
            <td><code>text</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
        </tr></table>







