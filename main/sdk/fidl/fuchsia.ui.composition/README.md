<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.composition

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=109)*


### RegisterBufferCollection {#Allocator.RegisterBufferCollection}

<p>A BufferCollection is a set of VMOs created by Sysmem and shared by a number of
participants, one of which is the Flatland Renderer. Some content, such as Images, use a
BufferCollection as their backing memory.</p>
<p>See <a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a> for information on each argument.</p>



#### Request {#Allocator.RegisterBufferCollection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionArgs'>RegisterBufferCollectionArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#Allocator.RegisterBufferCollection_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Result'>Allocator_RegisterBufferCollection_Result</a></code>
            </td>
        </tr>
</table>

## ChildViewWatcher {#ChildViewWatcher}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=197)*
<p>A protocol that provides information about a particular child View which is attached to the
Viewport owned by the parent client; connections to this protocol are estabished in
<a class='link' href='#CreateViewport'>CreateViewport</a>.  Since a Flatland session may contain any number of Viewports, each of
which may or may not be attached to a transform, the client can maintain connections to an
equal number of ChildViewWatcher instances.</p>
<p>Each ChildViewWatcher instance will remain connected as long as the corresponding child View
exists; the connection will also be closed if the child's ViewCreationToken is dropped without
using it to create a View.</p>


### GetStatus {#ChildViewWatcher.GetStatus}

<p>A hanging get for receiving the status of a View. This provides information to the parent,
such as whether or not the child has successfully presented content through this View.</p>
<p>This hanging get will only fire when the ChildViewStatus is different than the previously
returned ChildViewStatus.  This can happen immediately, and even if the creator of the
Viewport hasn't yet called Present() after calling CreateViewport().  This allows the parent
to know that the child has content ready to display before the parent modifies their own
local scene graph to incorporate the child content.</p>
<p>It is invalid to call <code>GetStatus</code> while a previous call is still pending. Doing so will
cause both this channel and the Flatland channel that handed out ChildViewWatcher to be
closed.</p>



#### Request {#ChildViewWatcher.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#ChildViewWatcher.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#ChildViewStatus'>ChildViewStatus</a></code>
            </td>
        </tr>
</table>

### GetViewRef {#ChildViewWatcher.GetViewRef}

<p>Hanging get to receive the ViewRef of the child View. This will only fire when the View ref
is different from the previously-returned View ref. Note: currently the View ref will not
change after it is first received, but this will change if/when the API changes to allow
relinking of views.</p>
<p>The ViewRef is not returned until the View is included in the View tree, in other words when
there is a chain of ancestor transforms all the way back up to the root of the scene graph,
i.e. the display.</p>
<p>It is invalid to call <code>GetViewRef</code> while a previous call is still pending. Doing so will
cause both this channel and the Flatland channel that handed out ChildViewWatcher to be
closed.</p>
<p>A <code>GetViewRef</code> call will hang if the View was created using <code>CreateView</code>, but returns the
View if the View was created using CreateView2. This is because <code>CreateView</code> does not mint
a ViewRef for that View.</p>



#### Request {#ChildViewWatcher.GetViewRef_Request}

&lt;EMPTY&gt;


#### Response {#ChildViewWatcher.GetViewRef_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr>
</table>

## Flatland {#Flatland}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=471)*
<p>Each Flatland session contains a Graph, which consists of a set of objects, and the
relationships between those objects. The client can specify a subset of those objects
(specifically, the directed acyclic graph starting at the root transform) to be presented as
content to some kind of output -- usually, a display.</p>
<p>Flatland Graphs are both hierarchical, and distributed. Graphs from different Flatland sessions
may be connected together, allowing multiple processes to be involved in authoring content for a
particular output.</p>
<p>All functions in this protocol are feed-forward. The operations they represent are not fully
executed until <a class='link' href='#Present'>Present</a> is called.</p>


### AddChild {#Flatland.AddChild}

<p>Adds a child Transform to a parent Transform. The new child Transform,
and any Content attached to it or its children, will be rendered on top
of the parent's Content, as well as any previously added children.</p>
<p>The caller must ensure that <code>child_transform_id</code> is valid and that there
are no repetitions.  Sending a repeated <code>child_transform_id</code> over
multiple calls will result in session closure.</p>



#### Request {#Flatland.AddChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
</table>


### Clear {#Flatland.Clear}

<p>This function will reset all state on this interface. This includes destroying all existing
View and Viewports without returning the associated Token to the caller.</p>



#### Request {#Flatland.Clear_Request}

&lt;EMPTY&gt;


### CreateFilledRect {#Flatland.CreateFilledRect}

<p>Creates a solid-color rectangle. By default a filled-rect does not have a defined
color or size. It is necessary to call |SetSolidFill| to specify a color and size
before a filled rect can be used for rendering. Not doing so will result the
rectangle having a default size of (0,0) and so it will not show up when rendering.</p>
<p><code>rect_id</code> must satisfy standard <a class='link' href='#ContentId'>ContentId</a> creation constraints.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.CreateFilledRect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rect_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
</table>


### CreateImage {#Flatland.CreateImage}

<p>An Image is a bitmap backed by a specific VMO in a BufferCollection.</p>
<p>Image creation requires an allocated BufferCollection registered with Allocator. This
function will fail unless all clients of the specified BufferCollection have set their
constraints.</p>
<p>The Image must reference a valid VMO index and must have ImageProperties that fall within
the constraints specified by the backing BufferCollection (i.e. width and height within a
valid range, etc.)</p>
<p><code>image_id</code> must satisfy standard <a class='link' href='#ContentId'>ContentId</a> creation constraints.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.CreateImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>import_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ImageProperties'>ImageProperties</a></code>
            </td>
        </tr>
</table>


### CreateImage2 {#Flatland.CreateImage2}

<p>Creates an Image resource.</p>
<p><code>image_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland.CreateImage2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>import_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ImageProperties'>ImageProperties</a></code>
            </td>
        </tr>
</table>


### CreateLayer {#Flatland.CreateLayer}

<p>A Layer is a type of <code>Content</code> that composites either a single <code>Image</code> or a solid
color. It separates visual properties (such as size, flip, opacity, and blending)
from the raw pixel data.</p>
<p>Unlike typical <code>Content</code> items which represent a static visual resource, a Layer is designed
to be a dynamic container for an image sequence. Typical usage involves setting the layer's
visual properties and image metadata infrequently, and then rapidly swapping the active
<code>Image</code> (e.g. on every frame) with another image of matching metadata.</p>
<p>This separation allows a single <code>Image</code> resource to be reused across multiple layers with
different visual configurations simultaneously.</p>
<p>To use a Layer:</p>
<ol>
<li>Create a <code>Layer</code> using <a class='link' href='#CreateLayer'>CreateLayer</a>.</li>
<li>Set properties on the <code>Layer</code> via <a class='link' href='#SetLayerProperties'>SetLayerProperties</a>, including the
composition mode.</li>
<li>For an image layer, associate an <code>Image</code> with the <code>Layer</code> via <a class='link' href='#SetLayerImage'>SetLayerImage</a>.</li>
<li>Add the <code>Layer</code> to a <code>LayerStack</code> via <a class='link' href='#SetStackLayers'>SetStackLayers</a>.</li>
<li>Set the <code>LayerStack</code> as the content of a node via <a class='link' href='#SetTransformContent'>SetTransformContent</a>.</li>
</ol>
<p><code>layer_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland.CreateLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### CreateLayerStack {#Flatland.CreateLayerStack}

<p>Creates a new layer stack with the specified <code>stack_id</code>.</p>
<p><code>stack_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland.CreateLayerStack_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
</table>


### CreateTransform {#Flatland.CreateTransform}

<p>Creates a new Transform node. Transforms are a hierarchical piece of a Flatland graph. They
can have children, and can reference Content. A sub-graph represented by a Transform and its
descendants can be rendered to a display.</p>
<p>Transforms are kept alive, even when released, as long as they are children of either an
unreleased Transform, or the Root Transform.</p>
<p>Each Transform can have a single piece of attached Content. Common types of Content include
bitmaps, asynchronous streams of images, and Viewports to Views hosted in other Flatland
sessions.</p>
<p>Transforms have attributes. Child Transforms inherit the combined attributes of their
parents. Content attached to a Transform is also affected by that Transform's attributes.</p>
<p>When a sub-graph of Transforms is rendered, Content will be rendered back-to-front, starting
with the Content on the root transform, and continuing recursively through all of its child
Transforms in the order the children were added. See <a class='link' href='#AddChild'>AddChild</a> for more information.</p>
<p>Zero is not a valid transform id. All other values are valid, assuming they are not already
in use (see <a class='link' href='#ReleaseTransform'>ReleaseTransform</a> for more details).</p>



#### Request {#Flatland.CreateTransform_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
</table>


### CreateView {#Flatland.CreateView}

<p>Two Flatland sessions may be connected in a parent-child relationship. The parent endpoint
is held in a Viewport, and the child endpoint is held in a View. The parent Flatland
session that creates a Viewport has control over how the child's View is integrated into
its own View.</p>
<p>The lifecycle of a parent-child connection starts with two endpoints of a channel object:
a ViewportCreationToken and a ViewCreationToken. Out-of-band protocols pass the
ViewportCreationToken to the parent, which calls <a class='link' href='#CreateViewport'>CreateViewport</a>, and the
ViewCreationToken to the child, which calls <a class='link' href='#CreateView'>CreateView</a>.</p>
<p>Only nodes connected to the Root Transform in this Flatland session will be rendered into
the parent's Viewport.</p>
<p>Calling <a class='link' href='#CreateView'>CreateView</a> a second time will disconnect the Root Transform from the existing
parent's Viewport, and attach it to a new parent's Viewport. In other words, each View can
only have one parent.</p>
<p>This function is queued, meaning that the Root Transform will not be attached to the
parent Viewport until <a class='link' href='#Present'>Present</a> is called. However, clients will receive information
through their ParentViewportWatcher (e.g., LayoutInfo) immediately after calling this
function, even if they have not called <a class='link' href='#Present'>Present</a> or <a class='link' href='#SetRootTransform'>SetRootTransform</a>. This allows
clients to wait for layout information from their parent before calling <a class='link' href='#Present'>Present</a>.</p>
<p>Any illegal operations on ParentViewportWatcher will cause both ParentViewportWatcher
channel and this Flatland channel to be torn down.</p>
<p>Lifecycle note. The lifetime of the ParentViewportWatcher channel is bound by the peer
ViewportCreationToken. When the ViewportCreationToken dies, this ParentViewportWatcher
channel is destroyed.</p>
<p>Views and subgraphs of Views created using <code>CreateView</code> will not be represented in the
ViewTree, and hence will not be able to participate in any ViewTree-dependent interactions
such as touch, mouse or focus.
The Flatland protocol provides no way for Views in the subgraph of a View created with
<code>CreateView</code> to know that they are excluded from the ViewTree.</p>



#### Request {#Flatland.CreateView_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewCreationToken'>ViewCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>parent_viewport_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ParentViewportWatcher'>ParentViewportWatcher</a></code>
            </td>
        </tr>
</table>


### CreateView2 {#Flatland.CreateView2}

<p>Identical to <a class='link' href='#CreateView'>CreateView</a>, except it allows association of View identity (ViewRef) and
view-bound protocols.</p>



#### Request {#Flatland.CreateView2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewCreationToken'>ViewCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>view_identity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewIdentityOnCreation'>ViewIdentityOnCreation</a></code>
            </td>
        </tr>
        <tr>
            <td><code>protocols</code></td>
            <td>
                <code><a class='link' href='#ViewBoundProtocols'>ViewBoundProtocols</a></code>
            </td>
        </tr>
        <tr>
            <td><code>parent_viewport_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ParentViewportWatcher'>ParentViewportWatcher</a></code>
            </td>
        </tr>
</table>


### CreateViewport {#Flatland.CreateViewport}

<p>The Viewport and View pair, together, represent the connection between two Flatland
sessions. The Viewport is created in the parent, and the View is created in the child. The
parent has control over how the child's View is integrated into its own View.</p>
<p>Any illegal operations on ChildViewWatcher will cause both ChildViewWatcher channel and this
Flatland channel to be torn down.</p>
<p><code>ViewportProperties</code> must have logical_size set. This is the initial size that will drive
the layout of the child. The logical_size is also used as the default Content size, but
subsequent changes to the logical_size will have no effect on the Content size.</p>
<p><code>ViewportProperties</code> may have inset field not set. In that case, the default value of
(0, 0, 0, 0) is used.</p>
<p>The logical_size must have positive X and Y components.</p>
<p>Lifecycle note. The lifetime of the ChildViewWatcher channel is bound by the peer
ViewCreationToken. When the ViewCreationToken dies, this ChildViewWatcher channel is
destroyed.</p>
<p><code>viewport_id</code> must satisfy standard <a class='link' href='#ContentId'>ContentId</a> creation constraints.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.CreateViewport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_view_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChildViewWatcher'>ChildViewWatcher</a></code>
            </td>
        </tr>
</table>


### CreateViewport2 {#Flatland.CreateViewport2}

<p>Creates a Viewport resource.</p>
<p><code>viewport_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland.CreateViewport2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_view_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChildViewWatcher'>ChildViewWatcher</a></code>
            </td>
        </tr>
</table>


### NotifyExpectedPresent {#Flatland.NotifyExpectedPresent}

<p>Hints that upcoming presentations from this session are expected with
target <code>frame_interval</code>, and the first frame with such timing is
expected at <code>expected_present_time</code>.</p>
<p>Unlike scene-graph commands (which take effect at
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>), <code>NotifyExpectedPresent</code> is
an immediate advisory scheduling hint that may be sent ahead of
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> (for example, to wake up a
variable-refresh-rate display panel out of idle) or immediately before
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> when presentation cadence
changes.</p>
<p>Refer to <a class='link' href='#LayerProperties'>LayerProperties</a> for the general safety and performance
semantics of hints: Scenic may arbitrate or ignore hints across
concurrent sessions, and rendering correctness does not depend on them.</p>



#### Request {#Flatland.NotifyExpectedPresent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Flatland2NotifyExpectedPresentRequest'>Flatland2NotifyExpectedPresentRequest</a></code>
            </td>
        </tr>
</table>


### OnError {#Flatland.OnError}

<p>If an error occurs after a <a class='link' href='#Present'>Present</a>, an <code>OnError</code> event will fire with associated
information.</p>
<p>FlatlandErrors will close the connection with the client.</p>
<ul>
<li>response <code>error</code> the error a client may receive after performing some invalid operations.</li>
</ul>




#### Response {#Flatland.OnError_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#FlatlandError'>FlatlandError</a></code>
            </td>
        </tr>
</table>

### OnFramePresented {#Flatland.OnFramePresented}

<p>This event is fired whenever a set of one or more <a class='link' href='#Present'>Present</a>s are presented simultaneously,
and are therefore no longer in flight.</p>
<p>This event signifies that the commands enqueued before the <a class='link' href='#Present'>Present</a> have taken effect in
the scene graph, and are globally visible.</p>
<p>Clients do NOT have to implement a handler for this event for basic frame scheduling, unless
they explicitly want feedback on prior frame presentation. All future frame information is
given in the <a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a> event.</p>
<p>TODO(https://fxbug.dev/42141795): remove <code>num_presents_allowed</code> from this event.</p>




#### Response {#Flatland.OnFramePresented_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>frame_presented_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.scenic.scheduling/'>fuchsia.scenic.scheduling</a>/<a class='link' href='../fuchsia.scenic.scheduling/#FramePresentedInfo'>FramePresentedInfo</a></code>
            </td>
        </tr>
</table>

### OnNextFrameBegin {#Flatland.OnNextFrameBegin}

<p>This event is fired when clients should expect minimal resource contention. Clients may use
the timing of this event to begin their rendering work, using the information returned to
inform their scheduling decisions.</p>
<p>Importantly, OnNextFrameBegin is only fired when the client has one or more present credits,
including what is returned in this event. It is therefore safe to present once every time
this event fires.</p>
<ul>
<li>response <code>values</code> the table of information a client needs to produce its next frame. See
<a class='link' href='#OnNextFrameBeginValues'>OnNextFrameBeginValues</a> for more information.</li>
</ul>




#### Response {#Flatland.OnNextFrameBegin_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>values</code></td>
            <td>
                <code><a class='link' href='#OnNextFrameBeginValues'>OnNextFrameBeginValues</a></code>
            </td>
        </tr>
</table>

### Present {#Flatland.Present}

<p>Complete execution of all feed-forward operations.</p>
<p>If executing an operation produces an error (e.g., CreateTransform(0)), an <a class='link' href='#OnError'>OnError</a> event
is emitted. Operations that produce errors are ignored and the channel is closed.</p>
<p>If execution completes successfully, <a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a> is emitted with valid frame
production information.</p>
<p>The client may only call <a class='link' href='#Present'>Present</a> when they have a non-zero number of present credits,
which are tracked by the server. The server may increment the number of credits when it
fires the <a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a> event, which informs the client when it receives additional
present credits. Each <a class='link' href='#Present'>Present</a> call uses one present credit and decrements the server
count by one. If the client calls <a class='link' href='#Present'>Present</a> with no present credits, the server will
return a <code>NO_PRESENTS_REMAINING</code> error.</p>
<p>The client should assume that prior to receiving any <a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a> events, they have
one present credit.</p>
<p>Every <a class='link' href='#Present'>Present</a> call results in one <a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a> event, and one
<a class='link' href='#OnFramePresented'>OnFramePresented</a> event, typically in that order.</p>
<p>When the commands flushed by <a class='link' href='#Present'>Present</a> make it to display, an <a class='link' href='#OnFramePresented'>OnFramePresented</a> event
is fired. This event includes information pertaining to all <a class='link' href='#Present'>Present</a>s that had content
that were part of that frame.</p>
<p>See <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#PresentArgs'>PresentArgs</a> documentation above for more detailed information
on what arguments are passed in and their role.</p>



#### Request {#Flatland.Present_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#PresentArgs'>PresentArgs</a></code>
            </td>
        </tr>
</table>


### ReleaseFilledRect {#Flatland.ReleaseFilledRect}

<p>Automatically garbage collects the rectangle when it is no longer needed for
rendering. |rect_id| must have been instantiated with a call to
|CreateFilledRect|. Once released, the ID immediately goes out of scope and is free
to be used again.</p>
<p><code>rect_id</code> must refer to a valid, unreleased filled rectangle.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.ReleaseFilledRect_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rect_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
</table>


### ReleaseImage {#Flatland.ReleaseImage}

<p>Released Images will be garbage collected by the system once they are no longer necessary
for rendering. For Images, this means the Image is no longer attached to any Transform and
any pending rendering that references the Image is complete.</p>
<p>Use SetContent(transform_id, 0) to clean up references to released Images.</p>
<p>Once released, the id immediately goes out of scope for future function calls and can be
reused when creating new Images.</p>
<p>It is an error to call functions with a released id (unless that id has been reused to
construct a new Image).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.ReleaseImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
</table>


### ReleaseImage2 {#Flatland.ReleaseImage2}

<p>Released Images will be garbage collected by the system once they are no longer necessary
for rendering. For Images, this means:</p>
<ul>
<li>the Image is no longer bound to any Layer, and</li>
<li>any pending rendering that references the Image is complete.</li>
</ul>
<p>The <code>image_id</code> value is freed for reuse immediately by the client (identifier uniqueness
is instantaneous).</p>
<p>Note: Per-binding release fences (passed to <code>SetLayerImage</code>) are unaffected by this call.
They track the lifecycle of individual layer bindings, not the client's <code>image_id</code>.</p>
<p><code>image_id</code> must refer to a valid, unreleased Image.</p>



#### Request {#Flatland.ReleaseImage2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
</table>


### ReleaseImageImmediately2 {#Flatland.ReleaseImageImmediately2}

<p>Releases an <code>Image</code> immediately, bypassing <a class='link' href='#Flatland.Present'>Flatland.Present</a> and frame-retirement
gating. This is a privileged memory-eviction path for trusted clients.</p>
<h2>Preconditions</h2>
<p>Violating any precondition closes the channel with <a class='link' href='#FlatlandError.BAD_OPERATION'>FlatlandError.BAD_OPERATION</a>:</p>
<ul>
<li>The session must have been created via <a class='link' href='#TrustedFlatlandFactory'>TrustedFlatlandFactory</a> with
<a class='link' href='#TrustedFlatlandConfig.use_flatland2_api'>TrustedFlatlandConfig.use_flatland2_api</a> set to <code>true</code>.</li>
<li><code>image_id</code> must refer to a valid, unreleased <code>Image</code> created via
<a class='link' href='#Flatland2.CreateImage2'>Flatland2.CreateImage2</a> (not <code>0</code>, unknown, or already passed to
<a class='link' href='#Flatland2.ReleaseImage2'>Flatland2.ReleaseImage2</a> or <code>ReleaseImageImmediately2</code>).</li>
</ul>
<p>On success, <code>image_id</code> is freed for reuse immediately.</p>
<h2>Immediate resource teardown and client safety requirements</h2>
<p>Unlike <a class='link' href='#Flatland2.ReleaseImage2'>Flatland2.ReleaseImage2</a>, <code>ReleaseImageImmediately2</code> does not wait for a
<a class='link' href='#Flatland.Present'>Flatland.Present</a> or vsync retirement: Scenic immediately marks the image released,
drops its import token, and tears down its display-coordinator
(<code>fuchsia.hardware.display/Coordinator.ReleaseImage</code>) and Vulkan resources on Scenic's main
thread (once any in-flight asynchronous import finishes), even if a previously presented
scene still referenced the image.</p>
<p>Scenic does &#42;&#42;not&#42;&#42; verify that the image is off-screen before releasing it:</p>
<ul>
<li>Calling <code>ReleaseImageImmediately2</code> while the image is actively displayed on a powered-on
display immediately retires the image from the display coordinator's active hardware
configuration and drops its layer(s) from any subsequent Scenic frame without waiting for
a replacement frame from this session, causing visible flicker or missing content.</li>
<li><code>ReleaseImageImmediately2</code> <strong>does not wait</strong> for in-flight GPU composition or display
scanout to finish reading the underlying Sysmem buffer.</li>
</ul>
<p>Before calling <code>ReleaseImageImmediately2</code> (and before reclaiming, unpinning, or overwriting
the backing Sysmem buffer), the client <strong>must</strong> ensure the image is not actively displayed
or being read by an in-flight render or scanout, specifically either:</p>
<ol>
<li>The image was never presented in a visible layer stack, or</li>
<li>The client has already presented a scene that no longer displays the image (for example,
removing its layer(s) from the active <code>LayerStack</code> via <a class='link' href='#Flatland2.SetStackLayers'>Flatland2.SetStackLayers</a>,
switching <code>composition_mode</code> away from <a class='link' href='#CompositionMode.IMAGE'>CompositionMode.IMAGE</a>, or presenting a blank
scene before powering off the display) <strong>and</strong> waited for that replacement or blanking
<a class='link' href='#Flatland.Present'>Flatland.Present</a> to take effect (or powered off the display after blanking).</li>
</ol>
<h2>Layer unbinding and fence semantics</h2>
<ul>
<li>Every <code>Layer</code> in this session currently bound to <code>image_id</code> has its image binding
forcibly ended (equivalent to <a class='link' href='#Flatland2.ResetLayerImage'>Flatland2.ResetLayerImage</a>): all stored
<a class='link' href='#LayerProperties'>LayerProperties</a> (including <code>composition_mode</code>) remain intact, so a layer in
<a class='link' href='#CompositionMode.IMAGE'>CompositionMode.IMAGE</a> mode contributes nothing until its next
<a class='link' href='#Flatland2.SetLayerImage'>Flatland2.SetLayerImage</a>, and any un-waited <code>acquire_fence</code> on those bindings is
dropped so a subsequent <a class='link' href='#Flatland.Present'>Flatland.Present</a> will not block on it.</li>
<li>Each ended binding's <code>release_fence</code> is &#42;&#42;not&#42;&#42; signaled synchronously by
<code>ReleaseImageImmediately2</code>; it is staged to signal on the first frame retire after &#42;&#42;this
session's next <a class='link' href='#Flatland.Present'>Flatland.Present</a>&#42;&#42; (matching <a class='link' href='#Flatland2.ResetLayerImage'>Flatland2.ResetLayerImage</a>). Clients
must not block waiting on an evicted binding's <code>release_fence</code> before issuing their next
<a class='link' href='#Flatland.Present'>Flatland.Present</a> (for example, while the display is off).</li>
</ul>



#### Request {#Flatland.ReleaseImageImmediately2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
</table>


### ReleaseLayer {#Flatland.ReleaseLayer}

<p>Released Layers will be garbage collected by the system once they are no longer necessary
for rendering. For Layers, this means:</p>
<ul>
<li>the Layer is no longer referenced by any LayerStack, and</li>
<li>any pending rendering that references the Layer is complete.</li>
</ul>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland.ReleaseLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### ReleaseLayerStack {#Flatland.ReleaseLayerStack}

<p>Releases the layer stack with the specified <code>stack_id</code>.</p>



#### Request {#Flatland.ReleaseLayerStack_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
</table>


### ReleaseTransform {#Flatland.ReleaseTransform}

<p>Released Transforms will be garbage collected by the system once they are no longer
necessary for rendering. For Transforms, this means there is no path from any unreleased
Transform to the newly-released Transform.</p>
<p>Once released, the id immediately goes out of scope for future function calls and can be
reused when creating new Transforms.</p>
<p>It is an error to call functions with a released id (unless that id has been reused to
construct a new Transform).</p>



#### Request {#Flatland.ReleaseTransform_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
</table>


### ReleaseView {#Flatland.ReleaseView}

<p>Releases the View, which disconnects this Flatland session from its parent Viewport in
another Flatland session.</p>
<p>To clear the existing content from the screen without releasing the current View, use
SetRootTransform(0) instead.</p>
<p>Despite having a return type, this function is still feed-forward Like <a class='link' href='#CreateView'>CreateView</a> and
requires a call to <a class='link' href='#Present'>Present</a> to be executed. The ViewCreationToken will be returned after
the presented operations have been executed.</p>



#### Request {#Flatland.ReleaseView_Request}

&lt;EMPTY&gt;


### ReleaseViewport {#Flatland.ReleaseViewport}

<p>Releases a Viewport from the scene, even if the Viewport is still connected to a Transform.
Unlike other resources, Viewports are garbage collected by the system during the next
<a class='link' href='#Present'>Present</a> because a removed Viewport is guaranteed to provide no renderable content.</p>
<p>Use SetContent(transform_id, 0) to clean up references to released Viewports.</p>
<p>Despite having a return type, this function is still feed-forward like <a class='link' href='#CreateView'>CreateView</a> and
requires a call to <a class='link' href='#Present'>Present</a> to be executed. The ViewportCreationToken will be returned
after the presented operations have been executed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.ReleaseViewport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
</table>


#### Response {#Flatland.ReleaseViewport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
</table>

### ReleaseViewport2 {#Flatland.ReleaseViewport2}

<p>Releases a Viewport from the scene.</p>



#### Request {#Flatland.ReleaseViewport2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
</table>


#### Response {#Flatland.ReleaseViewport2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
</table>

### RemoveChild {#Flatland.RemoveChild}

<p>Removes a child Transform from a parent Transform.</p>



#### Request {#Flatland.RemoveChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
</table>


### ReplaceChildren {#Flatland.ReplaceChildren}

<p>Removes all child Transforms from a parent Transform and replaces them
with the new child transforms in <code>new_child_transform_ids</code>.  The caller
must ensure that all <code>TransformId</code> values in <code>new_child_transform_ids</code>
are valid and that there are no repetitions.  Sending a repeated
<code>TransformId</code> in <code>new_child_transform_ids</code> will result in session
closure.</p>



#### Request {#Flatland.ReplaceChildren_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parent_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>new_child_transform_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TransformId'>TransformId</a>&gt;:64</code>
            </td>
        </tr>
</table>


### ResetLayer {#Flatland.ResetLayer}

<p>Unbinds any Image bound to the layer and clears every stored <a class='link' href='#LayerProperties'>LayerProperties</a>
field, returning the layer to its freshly-created state (composition mode
<code>INVISIBLE</code>, all properties at their documented defaults). This is the only
operation which forgets stored layer properties.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland.ResetLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### ResetLayerImage {#Flatland.ResetLayerImage}

<p>Unbinds any Image bound to the layer while leaving all stored <a class='link' href='#LayerProperties'>LayerProperties</a>
(including <code>composition_mode</code>) intact.</p>
<p>Ending the binding drops any un-waited <code>acquire_fence</code> and schedules the binding's
<code>release_fence</code> to be signaled on the next frame retire (see <a class='link' href='#SetLayerImage'>SetLayerImage</a>).
Calling <code>ResetLayerImage</code> on a layer with no bound image is a no-op.</p>
<p>While no image is bound, a layer in <code>IMAGE</code> composition mode contributes nothing to
the frame (the same as a newly-created layer switched to <code>IMAGE</code> before its first
<a class='link' href='#SetLayerImage'>SetLayerImage</a>).</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland.ResetLayerImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### SetClipBoundary {#Flatland.SetClipBoundary}

<p>Sets the bounds, expressed in the local coordinate space of the transform, that
constrains the region that content attached to this transform can be rendered to.
If the content's area exceeds the clip bounds, the area outside the bounds will
not be rendered. These bounds are valid for all children of this transform node as
well, which includes nested Flatland sessions and their node hierarchies.
If a child transform attempts to set clip bounds larger than that of its parent,
it will be clipped to the parent's clip bounds. The default state is for a transform
to be unclipped, meaning it will not have any bounds placed on its render region.
The clip width/height must be positive. Negative values will result in an error.
Passing in an empty box to the |rect| parameter will remove the clip bounds.</p>



#### Request {#Flatland.SetClipBoundary_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rect</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Rect'>Rect</a>?</code>
            </td>
        </tr>
</table>


### SetContent {#Flatland.SetContent}

<p>Setting a piece of Content on a Transform makes that Content visible in the render tree as
long as the Transform is visible from the root Transform. The Content will be rendered
before, and therefore "behind", any Content attached to the descendants of the Transform.</p>
<p>Because each Transform can have, at most, a single piece of Content on it, calling this
function on a Transform that already has Content will replace that Content.</p>
<p>A Content may be set on more than one Transform.</p>
<p>Calling this function with a Content id of 0 will remove any Content currently on the
Transform.</p>
<p><code>content_id</code> must refer to a valid, unreleased Content object, or 0 to clear.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetContent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>content_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
</table>


### SetDebugName {#Flatland.SetDebugName}

<p>Set debug name of the current client that can be used by Flatland to print as a prefix to
logs to help client distinguish what is theirs. <a class='link' href='#name'>name</a> can be an arbitrary string, but the
current process name (see fsl::GetCurrentProcessName()) is a good default.</p>



#### Request {#Flatland.SetDebugName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
        </tr>
</table>


### SetHitRegions {#Flatland.SetHitRegions}

<p>Sets the interactive areas for a Transform. By default, Content is not interactive; hit
regions must be placed for a user to interact with the Content in a View. Because hit
regions are described in the Flatland protocol, a Flatland session can synchronize Content
and hit regions.</p>
<p>Each hit region is placed in the coordinate space of the owning Transform, and may or may
not interact with different types of hit testing, depending on its <a class='link' href='#HitTestInteraction'>HitTestInteraction</a>
type. When there are multiple hit regions that intersect with a hit test, the precedence
rules given below dictate which hit region has interacted with the hit test. Only Transforms
that transitively connect to the root Transform have their hit regions interact with a hit
test.</p>
<p>Calling this function replaces any previous values set on this Transform. To reset a
Transform to "no hit testing": send an empty vector with <a class='link' href='#SetHitRegions'>SetHitRegions</a>.</p>
<p>Note that root transforms get a default hit region installed by Flatland. For more details,
see the <a class='link' href='#SetRootTransform'>SetRootTransform</a> documentation.</p>
<p>Precedence rules
Within a Transform, if multiple hit regions overlap, the hit test examines each
intersecting hit region for a possible interaction. Thus, for a regular hit test R and an
accessibility hit test A, where R and A both intersect two hit regions D
(<a class='link' href='#HitTestInteraction.DEFAULT'>HitTestInteraction.DEFAULT</a>) and S (<a class='link' href='#HitTestInteraction.SEMANTICALLY_INVISIBLE'>HitTestInteraction.SEMANTICALLY_INVISIBLE</a>) on
the same Transform, (1) R interacts with both D and S, and (2) A only interacts with D.
Generally, hit regions that overlap in a single Transform can cause confusing behavior.</p>
<p>Within a View, for a given hit test, the front-most Transform's hit regions take
precedence over those behind. This follows the expected reverse "render order" of
Transforms (described in <a class='link' href='#CreateTransform'>CreateTransform</a>), where a user expects to interact with
Content that is visible, or front-most. For an accessibility hit test, if a Transform's
intersecting hit regions are all <a class='link' href='#HitTestInteraction.SEMANTICALLY_INVISIBLE'>HitTestInteraction.SEMANTICALLY_INVISIBLE</a>, that
Transform is skipped in favor of Transforms behind it in the same View.</p>
<p>Across Flatland sessions, for a given hit test, the front-most session's front-most
Transform's hit regions take precedence over those behind. This follows the expected
reverse "render order" of views, where a user expects to interact with the View that is
visible, or front-most. For example, if a child View owns Content that is rendered over
the parent View, the user expects to interact with the child's Content. For an
accessibility hit test, skipping a <a class='link' href='#HitTestInteraction.SEMANTICALLY_INVISIBLE'>HitTestInteraction.SEMANTICALLY_INVISIBLE</a> region on
a View can pass hits through to that same View and any Views embedded inside it, but never
to a parent or sibling View behind it.</p>



#### Request {#Flatland.SetHitRegions_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>regions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HitRegion'>HitRegion</a>&gt;:64</code>
            </td>
        </tr>
</table>


### SetImageBlendMode {#Flatland.SetImageBlendMode}

<p>Determines the blend function to use when rendering the content specified by
|image_id|. |image_id| must be a valid ContentId associated to a transform through
a call to |CreateImage| or |CreateFilledRect|. For details on the different blend functions
that are available, please refer to the BlendMode2 enum. If this function is not called,
the default blendmode is BlendMode2::REPLACE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span> <span class="fidl-attribute fidl-version">Added: 29</span></div>



#### Request {#Flatland.SetImageBlendMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>blend_mode</code></td>
            <td>
                <code><a class='link' href='#BlendMode2'>BlendMode2</a></code>
            </td>
        </tr>
</table>


### SetImageBlendingFunction {#Flatland.SetImageBlendingFunction}

<p>Determines the blend function to use when rendering the content specified by
|image_id|. |image_id| must be a valid ContentId associated to a transform through
a call to |CreateImage| or |CreateFilledRect|. For details on the different blend functions
that are available, please refer to the BlendMode enum. If this function is not called, then
the default blendmode is BlendMode::SRC.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetImageBlendingFunction_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>blend_mode</code></td>
            <td>
                <code><a class='link' href='#BlendMode'>BlendMode</a></code>
            </td>
        </tr>
</table>


### SetImageDestinationSize {#Flatland.SetImageDestinationSize}

<p>The content size for an Image is the size of the rectangle in the parent's logical
coordinate space that the image occupies. This combined with the global translation of the
transform it is attached to determines the size and location of where the content is
rendered on the display.</p>
<p>If this method is not called, the default image destination size is the width and height set
at ImageProperties from <a class='link' href='#CreateImage'>CreateImage</a>. The destination size will be affected by scaling if
<a class='link' href='#SetScale'>SetScale</a> is used on the attached Transform or its parents.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetImageDestinationSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
        </tr>
</table>


### SetImageFlip {#Flatland.SetImageFlip}

<p>Sets the image flip to be applied to a flatland image. This call must be performed after a
successful |CreateImage| call. If an invalid |image_id| is supplied, the channel will be
closed due to FlatlandError::BAD_OPERATION. This flip will be applied to the Image before
parent Transform Orientations. If this function is not called, then the default flip value
is ImageFlip::NONE.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetImageFlip_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>flip</code></td>
            <td>
                <code><a class='link' href='#ImageFlip'>ImageFlip</a></code>
            </td>
        </tr>
</table>


### SetImageOpacity {#Flatland.SetImageOpacity}

<p>Sets an opacity in linear space to be applied to a flatland image. Opacity values must
be in the range [0.0, 1.0].</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetImageOpacity_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>val</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


### SetImageSampleRegion {#Flatland.SetImageSampleRegion}

<p>This function is used to determine the region (in texel space) of an image that will be used
by Flatland when rendering. The image to be sampled is referenced by <a class='link' href='#image_id'>image_id</a> and the
sample region is specified by <a class='link' href='#rect'>rect</a> which itself is comprised of an origin point (x,y) as
well as a width and height, in unnormalized coordinates. It is illegal to call this function
on non-image content, or to sample a region outside of the texel space of the image. In
other words, the region specifed by <a class='link' href='#rect'>rect</a> must not exceed the ranges (0, image_width) and
(0, image_height). If (rect.x + rect.width &gt; image_width) or (rect.y + rect.height &gt;
image_height) or if any of the values are negative, this will result in an error.</p>
<p>If this method is not called, the default sample region is the rectangle with origin at
(0, 0) and width and height set at ImageProperties from <a class='link' href='#CreateImage'>CreateImage</a>.</p>
<p>Legacy floating-point tolerance: to tolerate minor precision errors when computing texel
bounds in floating point, Scenic clamps <code>rect.width</code> and <code>rect.height</code> downward when
<code>rect.x + rect.width - image_width</code> or <code>rect.y + rect.height - image_height</code> is in
<code>(0, 1e-3)</code>. Negative <code>x</code>, <code>y</code>, <code>width</code>, or <code>height</code> values (even within <code>1e-3</code> of <code>0</code>),
and right/bottom overshoot <code>&gt;= 1e-3</code>, are not clamped and close the connection with
<code>BAD_OPERATION</code>. Note when migrating to Flatland2 that <code>LayerProperties.sample_rect</code> does
not apply any epsilon clamping.</p>
<p><code>image_id</code> must refer to a valid, unreleased Image.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetImageSampleRegion_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>rect</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a></code>
            </td>
        </tr>
</table>


### SetInfiniteHitRegion {#Flatland.SetInfiniteHitRegion}

<p>Identical to <a class='link' href='#SetHitRegions'>SetHitRegions</a>, except the hit region associated with <a class='link' href='#transform_id'>transform_id</a>
covers an infinite region. The hit region is invariant against translation, scaling, and
orientation of the Transform.</p>
<p>An infinite hit region is still limited in extent by the View's clip boundary, just like a
finite hit region.</p>
<p>Calling this function replaces any previous values set on this Transform. To reset a
Transform to "no hit testing": send an empty vector with <a class='link' href='#SetHitRegions'>SetHitRegions</a>.</p>



#### Request {#Flatland.SetInfiniteHitRegion_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>hit_test</code></td>
            <td>
                <code><a class='link' href='#HitTestInteraction'>HitTestInteraction</a></code>
            </td>
        </tr>
</table>


### SetLayerImage {#Flatland.SetLayerImage}

<p>Associates an Image with the Layer.</p>
<p>The binding is legal in any composition mode, and is sticky: it survives composition
mode changes, and is replaced only by a later <a class='link' href='#SetLayerImage'>SetLayerImage</a> call (or cleared by
<a class='link' href='#ResetLayer'>ResetLayer</a>/<a class='link' href='#ResetLayerImage'>ResetLayerImage</a>). Rebinding the same <code>image_id</code> counts as a new
binding and signals an in-place content update. The image is displayed only while
the layer's composition mode is <code>IMAGE</code>.</p>
<p>The bound image must be large enough for the layer's stored <code>sample_rect</code>; this is
checked at <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>, not here. See
<a class='link' href='#LayerProperties.sample_rect'>LayerProperties.sample_rect</a>.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.
<code>image_id</code> must refer to a valid, unreleased Image.
<code>acquire_fence</code> is an optional fence that must be signaled before the image is displayed.
<code>release_fence</code> is an optional fence, signaled by Scenic when <em>this binding</em> no
longer references the image. It is per-binding, not per-image: an image bound to
several layers has one such fence per binding, and the image is safe to write only
once every one of them has signaled.</p>
<p>A binding is ended by:</p>
<ul>
<li>being superseded by a later <a class='link' href='#SetLayerImage'>SetLayerImage</a> on the same layer</li>
<li><a class='link' href='#ResetLayer'>ResetLayer</a> or <a class='link' href='#ResetLayerImage'>ResetLayerImage</a></li>
<li>the layer ref-count reaching zero, either via <a class='link' href='#ReleaseLayer'>ReleaseLayer</a> or by being released
by a layer stack</li>
<li>destruction of the session, which ends every binding it holds</li>
</ul>
<p>For a binding ended while the session is alive, Scenic signals at the first frame
retire after that point. Bindings that never reached the screen (e.g. one superseded
within a single batch, or one lost when several
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> calls are squashed into a single
frame) signal at that same retire rather than immediately. The signal is
therefore conservative by at most one frame; it is never early.</p>



#### Request {#Flatland.SetLayerImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>acquire_fence</code></td>
            <td>
                <code><a class='link' href='#WaitFence'>WaitFence</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>release_fence</code></td>
            <td>
                <code><a class='link' href='#SignalFence'>SignalFence</a>?</code>
            </td>
        </tr>
</table>


### SetLayerProperties {#Flatland.SetLayerProperties}

<p>Sets properties of the Layer.</p>
<p>The provided <code>properties</code> table is merged into the layer's stored properties: fields
which are unset in <code>properties</code> retain their previously stored values. Stored
properties are sticky; see <a class='link' href='#LayerProperties'>LayerProperties</a> for the full persistence semantics.</p>
<p>Values are stored as given; validation which depends on other state (notably
<code>sample_rect</code> against the bound image) happens at
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>. See <a class='link' href='#LayerProperties.sample_rect'>LayerProperties.sample_rect</a>.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland.SetLayerProperties_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LayerProperties'>LayerProperties</a></code>
            </td>
        </tr>
</table>


### SetOpacity {#Flatland.SetOpacity}

<p>Sets an opacity in linear space to be applied to a transform and its descendents,
which include other transforms and content. Opacity values must be in the range
of [0.0, 1.0], where 0.0 is completely transparent and 1.0 is completely opaque.
Attempting to call this function with values outside that range will result in
an error. A transform's opacity value is multiplied with that of its parent. This
effect works differently from group opacity. Using group opacity, child nodes are
rendered together first, and then have the parent's opacity applied as a post-effect.
Here, opacity is applied to each child individually. This may result in a very
different effect.</p>



#### Request {#Flatland.SetOpacity_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


### SetOrientation {#Flatland.SetOrientation}

<p>Sets the orientation on a Transform. The order of geometric attribute application is
addressed in the documentation for <a class='link' href='#SetTranslation'>SetTranslation</a>. In Flatland, the +X axis is
to the right and the +Y axis is down. There is no notion of a Z axis. CCW is defined
from the POV of the user, as if a skeuomorphoic clock is displayed on the screen.</p>



#### Request {#Flatland.SetOrientation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>orientation</code></td>
            <td>
                <code><a class='link' href='#Orientation'>Orientation</a></code>
            </td>
        </tr>
</table>


### SetRootTransform {#Flatland.SetRootTransform}

<p>Sets the Root Transform for the graph.</p>
<p>The sub-graph defined by the Root Transform and its children will be rendered as View
in the connected parent's Viewport (see <a class='link' href='#CreateView'>CreateView</a>). Any parents of the Root Transform
in this Graph will be ignored.</p>
<p>The Root Transform, and all children of the Root Transform, are kept alive if they are
released (see <a class='link' href='#ReleaseTransform'>ReleaseTransform</a> for more details).</p>
<p>There is only ever one Root. Since 0 is not a valid transform id (see <a class='link' href='#CreateTransform'>CreateTransform</a>),
calling SetRootTransform(0) clears the current Root, destroying any previously released
objects that are not referenced by the new root.</p>
<p>Note that every View has a clip boundary equivalent to its logical size. Anything outside
that clip boundary will not be rendered. Hence, the Root Transform has a useful coordinate
space of (0, 0) to (logical_size.width, logical_size.height), where (0, 0) is the upper left
corner.</p>
<p>Setting the root transform installs a full screen hit region on the root transform. Clients
may remove this hit region if they don't want users to be able to interact with the root
transform's content. For additional details on hit regions, see the <a class='link' href='#SetHitRegions'>SetHitRegions</a>
documentation.</p>
<p>Default hit region rules</p>
<p>A default hit region follows these rules:</p>
<ul>
<li>When <a class='link' href='#SetRootTransform'>SetRootTransform</a>(T) is called, T receives a maximal hit region, covering the
entire view.</li>
<li>If <a class='link' href='#SetHitRegions'>SetHitRegions</a> is called on T, either before or after <a class='link' href='#SetRootTransform'>SetRootTransform</a>(T),
then no default hit region is active and the client specified hit regions are used.</li>
<li>If a transform is no longer the root transform, i.e., <a class='link' href='#SetRootTransform'>SetRootTransform</a>(U) is
called, then the original transform no longer has its default hit region.</li>
<li>Clients can remove or modify the root transform's hit regions the same way they would
reset any other transform's hit regions, by calling <a class='link' href='#SetHitRegions'>SetHitRegions</a> with the appropriate
vector.</li>
</ul>



#### Request {#Flatland.SetRootTransform_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
</table>


### SetScale {#Flatland.SetScale}

<p>Sets the scale on a transform. The order of geometric attribute application is
addressed above. The (x,y) values in the VecF |scale| refer to the scale factor in the
x-axis (width) and y-axis (height) respectively. Scale values must be positive 32-bit
floating point values: https://en.wikipedia.org/wiki/Normal_number_%28computing%29</p>



#### Request {#Flatland.SetScale_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>scale</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#VecF'>VecF</a></code>
            </td>
        </tr>
</table>


### SetSolidFill {#Flatland.SetSolidFill}

<p>Defines the color and size of a filled rect. |rect_id| must refer to content that
was created via a call to CreateFilledRect. The color is not premultiplied. Color values
must be within the range [0,1] inclusive, and normal 32-bit
floating point values: https://en.wikipedia.org/wiki/Normal_number_%28computing%29. Values
that do not conform to these specifications will cause the channel to close.
The rectangle's top left corner will be at (0, 0) in its transform's coordinate space.
Hence, its bottom right corner will be at (size.width, size.height).</p>
<p><code>rect_id</code> must refer to a valid, unreleased filled rectangle.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetSolidFill_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>rect_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#ColorRgba'>ColorRgba</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
        </tr>
</table>


### SetStackLayers {#Flatland.SetStackLayers}

<p>Sets the layers in the stack. The order of layers in the vector determines their Z-order,
with the first element being the back-most and the last element being the front-most.</p>
<p><code>stack_id</code> must refer to a valid, unreleased LayerStack. Each element of <code>layers</code>
must refer to a valid, unreleased Layer. Duplicate layers within <code>layers</code> are
disallowed.</p>



#### Request {#Flatland.SetStackLayers_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>layers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LayerId'>LayerId</a>&gt;:32</code>
            </td>
        </tr>
</table>


### SetTransformContent {#Flatland.SetTransformContent}

<p>Sets (or clears) the content of a Transform.</p>
<p>The same content may be attached to more than one Transform; each attachment composites
that content again under its own Transform's matrix, clip, and opacity, so a single
LayerStack or Viewport can appear repeatedly in a scene without the client duplicating the
underlying resources.</p>
<p>A Transform's content can be cleared by not providing the optional <code>content</code>.</p>
<p>If <code>content</code> is set, it must refer to a valid, unreleased LayerStack or Viewport.
Unlike classic <a class='link' href='#Flatland.SetContent'>Flatland.SetContent</a>, a zero id does not clear the content.</p>



#### Request {#Flatland.SetTransformContent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>content</code></td>
            <td>
                <code><a class='link' href='#TransformContent'>TransformContent</a>?</code>
            </td>
        </tr>
</table>


### SetTranslation {#Flatland.SetTranslation}

<p>All Transform objects support all attributes.</p>
<p>Geometric attributes are applied in the following order:</p>
<ol>
<li>Scale (relative to the parent transform's coordinate space)</li>
<li>Orientation (relative to the parent transform's coordinate space)</li>
<li>Translation (relative to the parent transforms's coordinate space,
unaffected by scale applied to the current transform).</li>
<li>Clipping (relative to the current transform's coordinate space)</li>
</ol>
<p>The effects of each of these attributes are cumulative. This means the transform's position
in the view space, and its clip boundary, will be calculated based on that chain of
geometric attributes going up to the root transform.</p>
<p>For instance, in a nested hierarchy such as the following:
[Root-Transform -&gt; Transform1 -&gt; Transform2 -&gt; CurrentTransform]
If Transform1 is translated by [2,0] and Transform2 is translated by [0,1] then the
view-space position of CurrentTransform will be [2,1].</p>
<p>Sets the translation on a Transform. The order of geometric attribute application is
addressed above.</p>



#### Request {#Flatland.SetTranslation_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>translation</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Vec'>Vec</a></code>
            </td>
        </tr>
</table>


### SetViewportProperties {#Flatland.SetViewportProperties}

<p>Transforms are usually sufficient to change how Content is presented. Viewports, however,
have special properties that are not part of the Transform hierarchy. Those properties can
be set using this function.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>



#### Request {#Flatland.SetViewportProperties_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
</table>


### SetViewportProperties2 {#Flatland.SetViewportProperties2}

<p>Sets the properties of a Viewport.</p>



#### Request {#Flatland.SetViewportProperties2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
</table>


## Flatland2 {#Flatland2}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=327)*
<p>This protocol is composed into the "classic" <a class='link' href='#Flatland'>Flatland</a> protocol, and
cleans up some "warts" in the original design.</p>
<p>All methods defined in this protocol are ONLY available when Flatland2 is enabled
(e.g. via <a class='link' href='#TrustedFlatlandConfig.use_flatland2_api'>TrustedFlatlandConfig.use_flatland2_api</a>). Calling these methods
when Flatland2 is not enabled will result in a channel closure.</p>
<p>Broadly speaking, the "warts" involve properties that are set on images when they shouldn't be.
For example, it should be possible to display two copies of the same image side by side, with
one image flipped <code>LEFT_RIGHT</code> to reflect the other.  This is impossible in the classic Flatland
API, because the flip is a property of the image.  In Flatland2, the flip is a property of
the layer, and the client's goal is easily achieved with two layers with the same image and
different flips.</p>
<p>Certain "classic" Flatland methods are disabled/illegal when Flatland2 is enabled.
Eventually these methods will be removed; Flatland2 will be the standard way to display
images in Flatland.  Until then, this "opt in" approach provides clients with a convenient way
to migrate to this modernized API.  The disabled methods are:</p>
<ul>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateFilledRect'>Flatland.CreateFilledRect</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateImage'>Flatland.CreateImage</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateViewport'>Flatland.CreateViewport</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.ReleaseFilledRect'>Flatland.ReleaseFilledRect</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.ReleaseImage'>Flatland.ReleaseImage</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.ReleaseViewport'>Flatland.ReleaseViewport</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetContent'>Flatland.SetContent</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageBlendingFunction'>Flatland.SetImageBlendingFunction</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageBlendMode'>Flatland.SetImageBlendMode</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageDestinationSize'>Flatland.SetImageDestinationSize</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageFlip'>Flatland.SetImageFlip</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageOpacity'>Flatland.SetImageOpacity</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetSolidFill'>Flatland.SetSolidFill</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetImageSampleRegion'>Flatland.SetImageSampleRegion</a></li>
<li><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetViewportProperties'>Flatland.SetViewportProperties</a></li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateImage2 {#Flatland2.CreateImage2}

<p>Creates an Image resource.</p>
<p><code>image_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland2.CreateImage2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>import_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>vmo_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ImageProperties'>ImageProperties</a></code>
            </td>
        </tr>
</table>


### CreateLayer {#Flatland2.CreateLayer}

<p>A Layer is a type of <code>Content</code> that composites either a single <code>Image</code> or a solid
color. It separates visual properties (such as size, flip, opacity, and blending)
from the raw pixel data.</p>
<p>Unlike typical <code>Content</code> items which represent a static visual resource, a Layer is designed
to be a dynamic container for an image sequence. Typical usage involves setting the layer's
visual properties and image metadata infrequently, and then rapidly swapping the active
<code>Image</code> (e.g. on every frame) with another image of matching metadata.</p>
<p>This separation allows a single <code>Image</code> resource to be reused across multiple layers with
different visual configurations simultaneously.</p>
<p>To use a Layer:</p>
<ol>
<li>Create a <code>Layer</code> using <a class='link' href='#CreateLayer'>CreateLayer</a>.</li>
<li>Set properties on the <code>Layer</code> via <a class='link' href='#SetLayerProperties'>SetLayerProperties</a>, including the
composition mode.</li>
<li>For an image layer, associate an <code>Image</code> with the <code>Layer</code> via <a class='link' href='#SetLayerImage'>SetLayerImage</a>.</li>
<li>Add the <code>Layer</code> to a <code>LayerStack</code> via <a class='link' href='#SetStackLayers'>SetStackLayers</a>.</li>
<li>Set the <code>LayerStack</code> as the content of a node via <a class='link' href='#SetTransformContent'>SetTransformContent</a>.</li>
</ol>
<p><code>layer_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland2.CreateLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### CreateLayerStack {#Flatland2.CreateLayerStack}

<p>Creates a new layer stack with the specified <code>stack_id</code>.</p>
<p><code>stack_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland2.CreateLayerStack_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
</table>


### CreateViewport2 {#Flatland2.CreateViewport2}

<p>Creates a Viewport resource.</p>
<p><code>viewport_id</code> must satisfy the identifier rules documented on <a class='link' href='#LayerId'>LayerId</a>.</p>



#### Request {#Flatland2.CreateViewport2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_view_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChildViewWatcher'>ChildViewWatcher</a></code>
            </td>
        </tr>
</table>


### NotifyExpectedPresent {#Flatland2.NotifyExpectedPresent}

<p>Hints that upcoming presentations from this session are expected with
target <code>frame_interval</code>, and the first frame with such timing is
expected at <code>expected_present_time</code>.</p>
<p>Unlike scene-graph commands (which take effect at
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>), <code>NotifyExpectedPresent</code> is
an immediate advisory scheduling hint that may be sent ahead of
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> (for example, to wake up a
variable-refresh-rate display panel out of idle) or immediately before
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> when presentation cadence
changes.</p>
<p>Refer to <a class='link' href='#LayerProperties'>LayerProperties</a> for the general safety and performance
semantics of hints: Scenic may arbitrate or ignore hints across
concurrent sessions, and rendering correctness does not depend on them.</p>



#### Request {#Flatland2.NotifyExpectedPresent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Flatland2NotifyExpectedPresentRequest'>Flatland2NotifyExpectedPresentRequest</a></code>
            </td>
        </tr>
</table>


### ReleaseImage2 {#Flatland2.ReleaseImage2}

<p>Released Images will be garbage collected by the system once they are no longer necessary
for rendering. For Images, this means:</p>
<ul>
<li>the Image is no longer bound to any Layer, and</li>
<li>any pending rendering that references the Image is complete.</li>
</ul>
<p>The <code>image_id</code> value is freed for reuse immediately by the client (identifier uniqueness
is instantaneous).</p>
<p>Note: Per-binding release fences (passed to <code>SetLayerImage</code>) are unaffected by this call.
They track the lifecycle of individual layer bindings, not the client's <code>image_id</code>.</p>
<p><code>image_id</code> must refer to a valid, unreleased Image.</p>



#### Request {#Flatland2.ReleaseImage2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
</table>


### ReleaseLayer {#Flatland2.ReleaseLayer}

<p>Released Layers will be garbage collected by the system once they are no longer necessary
for rendering. For Layers, this means:</p>
<ul>
<li>the Layer is no longer referenced by any LayerStack, and</li>
<li>any pending rendering that references the Layer is complete.</li>
</ul>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland2.ReleaseLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### ReleaseLayerStack {#Flatland2.ReleaseLayerStack}

<p>Releases the layer stack with the specified <code>stack_id</code>.</p>



#### Request {#Flatland2.ReleaseLayerStack_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
</table>


### ReleaseViewport2 {#Flatland2.ReleaseViewport2}

<p>Releases a Viewport from the scene.</p>



#### Request {#Flatland2.ReleaseViewport2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
</table>


#### Response {#Flatland2.ReleaseViewport2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
</table>

### ResetLayer {#Flatland2.ResetLayer}

<p>Unbinds any Image bound to the layer and clears every stored <a class='link' href='#LayerProperties'>LayerProperties</a>
field, returning the layer to its freshly-created state (composition mode
<code>INVISIBLE</code>, all properties at their documented defaults). This is the only
operation which forgets stored layer properties.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland2.ResetLayer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### ResetLayerImage {#Flatland2.ResetLayerImage}

<p>Unbinds any Image bound to the layer while leaving all stored <a class='link' href='#LayerProperties'>LayerProperties</a>
(including <code>composition_mode</code>) intact.</p>
<p>Ending the binding drops any un-waited <code>acquire_fence</code> and schedules the binding's
<code>release_fence</code> to be signaled on the next frame retire (see <a class='link' href='#SetLayerImage'>SetLayerImage</a>).
Calling <code>ResetLayerImage</code> on a layer with no bound image is a no-op.</p>
<p>While no image is bound, a layer in <code>IMAGE</code> composition mode contributes nothing to
the frame (the same as a newly-created layer switched to <code>IMAGE</code> before its first
<a class='link' href='#SetLayerImage'>SetLayerImage</a>).</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland2.ResetLayerImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
</table>


### SetLayerImage {#Flatland2.SetLayerImage}

<p>Associates an Image with the Layer.</p>
<p>The binding is legal in any composition mode, and is sticky: it survives composition
mode changes, and is replaced only by a later <a class='link' href='#SetLayerImage'>SetLayerImage</a> call (or cleared by
<a class='link' href='#ResetLayer'>ResetLayer</a>/<a class='link' href='#ResetLayerImage'>ResetLayerImage</a>). Rebinding the same <code>image_id</code> counts as a new
binding and signals an in-place content update. The image is displayed only while
the layer's composition mode is <code>IMAGE</code>.</p>
<p>The bound image must be large enough for the layer's stored <code>sample_rect</code>; this is
checked at <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>, not here. See
<a class='link' href='#LayerProperties.sample_rect'>LayerProperties.sample_rect</a>.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.
<code>image_id</code> must refer to a valid, unreleased Image.
<code>acquire_fence</code> is an optional fence that must be signaled before the image is displayed.
<code>release_fence</code> is an optional fence, signaled by Scenic when <em>this binding</em> no
longer references the image. It is per-binding, not per-image: an image bound to
several layers has one such fence per binding, and the image is safe to write only
once every one of them has signaled.</p>
<p>A binding is ended by:</p>
<ul>
<li>being superseded by a later <a class='link' href='#SetLayerImage'>SetLayerImage</a> on the same layer</li>
<li><a class='link' href='#ResetLayer'>ResetLayer</a> or <a class='link' href='#ResetLayerImage'>ResetLayerImage</a></li>
<li>the layer ref-count reaching zero, either via <a class='link' href='#ReleaseLayer'>ReleaseLayer</a> or by being released
by a layer stack</li>
<li>destruction of the session, which ends every binding it holds</li>
</ul>
<p>For a binding ended while the session is alive, Scenic signals at the first frame
retire after that point. Bindings that never reached the screen (e.g. one superseded
within a single batch, or one lost when several
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> calls are squashed into a single
frame) signal at that same retire rather than immediately. The signal is
therefore conservative by at most one frame; it is never early.</p>



#### Request {#Flatland2.SetLayerImage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>acquire_fence</code></td>
            <td>
                <code><a class='link' href='#WaitFence'>WaitFence</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>release_fence</code></td>
            <td>
                <code><a class='link' href='#SignalFence'>SignalFence</a>?</code>
            </td>
        </tr>
</table>


### SetLayerProperties {#Flatland2.SetLayerProperties}

<p>Sets properties of the Layer.</p>
<p>The provided <code>properties</code> table is merged into the layer's stored properties: fields
which are unset in <code>properties</code> retain their previously stored values. Stored
properties are sticky; see <a class='link' href='#LayerProperties'>LayerProperties</a> for the full persistence semantics.</p>
<p>Values are stored as given; validation which depends on other state (notably
<code>sample_rect</code> against the bound image) happens at
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>. See <a class='link' href='#LayerProperties.sample_rect'>LayerProperties.sample_rect</a>.</p>
<p><code>layer_id</code> must refer to a valid, unreleased Layer.</p>



#### Request {#Flatland2.SetLayerProperties_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>layer_id</code></td>
            <td>
                <code><a class='link' href='#LayerId'>LayerId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LayerProperties'>LayerProperties</a></code>
            </td>
        </tr>
</table>


### SetStackLayers {#Flatland2.SetStackLayers}

<p>Sets the layers in the stack. The order of layers in the vector determines their Z-order,
with the first element being the back-most and the last element being the front-most.</p>
<p><code>stack_id</code> must refer to a valid, unreleased LayerStack. Each element of <code>layers</code>
must refer to a valid, unreleased Layer. Duplicate layers within <code>layers</code> are
disallowed.</p>



#### Request {#Flatland2.SetStackLayers_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stack_id</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>layers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LayerId'>LayerId</a>&gt;:32</code>
            </td>
        </tr>
</table>


### SetTransformContent {#Flatland2.SetTransformContent}

<p>Sets (or clears) the content of a Transform.</p>
<p>The same content may be attached to more than one Transform; each attachment composites
that content again under its own Transform's matrix, clip, and opacity, so a single
LayerStack or Viewport can appear repeatedly in a scene without the client duplicating the
underlying resources.</p>
<p>A Transform's content can be cleared by not providing the optional <code>content</code>.</p>
<p>If <code>content</code> is set, it must refer to a valid, unreleased LayerStack or Viewport.
Unlike classic <a class='link' href='#Flatland.SetContent'>Flatland.SetContent</a>, a zero id does not clear the content.</p>



#### Request {#Flatland2.SetTransformContent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>content</code></td>
            <td>
                <code><a class='link' href='#TransformContent'>TransformContent</a>?</code>
            </td>
        </tr>
</table>


### SetViewportProperties2 {#Flatland2.SetViewportProperties2}

<p>Sets the properties of a Viewport.</p>



#### Request {#Flatland2.SetViewportProperties2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>viewport_id</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ViewportProperties'>ViewportProperties</a></code>
            </td>
        </tr>
</table>


## FlatlandDisplay {#FlatlandDisplay}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=1150)*
<p>This API connects to the singleton "primary display", and allows a tree of Flatland content to
be attached underneath.  Only one FlatlandDisplay client connection is allowed at one time.</p>


### SetContent {#FlatlandDisplay.SetContent}




#### Request {#FlatlandDisplay.SetContent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewportCreationToken'>ViewportCreationToken</a></code>
            </td>
        </tr>
        <tr>
            <td><code>child_view_watcher</code></td>
            <td>
                <code>server_end:<a class='link' href='#ChildViewWatcher'>ChildViewWatcher</a></code>
            </td>
        </tr>
</table>


### SetDevicePixelRatio {#FlatlandDisplay.SetDevicePixelRatio}

<p>Sets the ratio of display's physical pixels to device independent pixels that should be used
for the tree of Flatland content that are attached to this display. See
<a class='link' href='#LayoutInfo.device_pixel_ratio'>LayoutInfo.device_pixel_ratio</a> for details.</p>
<p>The default value is (1.0, 1.0). The valid values are 1.0 and above.</p>



#### Request {#FlatlandDisplay.SetDevicePixelRatio_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_pixel_ratio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#VecF'>VecF</a></code>
            </td>
        </tr>
</table>


## FlatlandFactory {#FlatlandFactory}
*Defined in [fuchsia.ui.composition/flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland_factory.fidl;l=28)*
<p>Factory protocol for spawning regular (untrusted) Flatland sessions.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateFlatland {#FlatlandFactory.CreateFlatland}

<p>Creates a new Flatland session with the specified configuration.</p>
<p>Clients should optimistically assume connection success and immediately begin pipelining
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland'>Flatland</a> requests without waiting for this method to return.
If session creation fails, the <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#FlatlandFactory'>FlatlandFactory</a> server closes the
<code>Flatland</code> session channel and returns a <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#FlatlandFactoryError'>FlatlandFactoryError</a>.
Clients should asynchronously handle this failure and discard their <code>Flatland</code> client
endpoint.</p>
<h2>Error</h2>
<p>Returns a <code>FlatlandFactoryError</code> if the operation fails.</p>



#### Request {#FlatlandFactory.CreateFlatland_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Flatland'>Flatland</a></code>
            </td>
        </tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#FlatlandConfig'>FlatlandConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#FlatlandFactory.CreateFlatland_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FlatlandFactory_CreateFlatland_Result'>FlatlandFactory_CreateFlatland_Result</a></code>
            </td>
        </tr>
</table>

## ParentViewportWatcher {#ParentViewportWatcher}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=145)*
<p>A protocol that provides information about the parent Viewport attached to a Flatland session's
sole View.  Although Flatland sessions can have at most one view, it is possible to have
multiple ParentViewportWatchers during the brief transition period when replacing the session's
View with another, e.g. via <a class='link' href='#CreateView'>CreateView</a>.  During this period, certain updates may be
duplicated and sent to each ParentViewportWatcher connection.</p>
<p>A ParentViewportWatcher will remain connected as long as the corresponding parent Viewport
exists; the connection will also be closed if the parents's ViewportCreationToken is dropped
without using it to create a Viewport.</p>


### GetLayout {#ParentViewportWatcher.GetLayout}

<p>A hanging get for receiving layout information. Clients may receive layout information
before the ParentViewportWatcher operation has been presented. This allows children to
layout their content before their first call to <a class='link' href='#Present'>Present</a>. In transition cases where two
ParentViewportWatcher channels exist at the same time, both protocol sessions will be
receiving different layout information.</p>
<p>This hanging get will only fire when the LayoutInfo is different than the previously
returned LayoutInfo. Note that, since LayoutInfo is a table, only some fields may have
changed.</p>
<p>It is invalid to call <code>GetLayout</code> while a previous call is still pending. Doing so will
cause both this channel and the Flatland channel that handed out ParentViewportWatcher to be
closed.</p>



#### Request {#ParentViewportWatcher.GetLayout_Request}

&lt;EMPTY&gt;


#### Response {#ParentViewportWatcher.GetLayout_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#LayoutInfo'>LayoutInfo</a></code>
            </td>
        </tr>
</table>

### GetStatus {#ParentViewportWatcher.GetStatus}

<p>A hanging get for receiving the status of the parent Viewport. This provides global
connectivity information to the child.</p>
<p>This hanging get will only fire when the ParentViewportStatus is different than the
previously returned ParentViewportStatus.</p>
<p>It is invalid to call <code>GetStatus</code> while a previous call is still pending. Doing so will
cause both this channel and the Flatland channel that handed out ParentViewportWatcher to be
closed.</p>



#### Request {#ParentViewportWatcher.GetStatus_Request}

&lt;EMPTY&gt;


#### Response {#ParentViewportWatcher.GetStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#ParentViewportStatus'>ParentViewportStatus</a></code>
            </td>
        </tr>
</table>

## ScreenCapture {#ScreenCapture}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=75)*
<p>This protocol provides a low-level ScreenCapture API for clients to use.
ScreenCapture clients should familiarize themselves with the
<a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollection'>BufferCollection</a> and <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Allocator'>Allocator</a> protocols
as those are necessary to create the BufferCollections and images ScreenCapture uses.</p>


### Configure {#ScreenCapture.Configure}

<p>Clients should first use the Allocator protocol to register a
BufferCollection. This function will fail with BAD_OPERATION unless all clients of the
BufferCollection have set their constraints.</p>
<p>Afterwards, clients should create and configure the images that will
eventually be rendered to using this method. All the buffers in the
collection from 0 to (buffer_count-1) may be used for screen capture.</p>
<p>Clients are responsible for determining the rotation of the display,
and applying the corrective rotation. For instance, if the display is
mounted 90 degrees clockwise (the "top" is on the right, when looking
at the display), then the client should specify a 270 degree rotation
to account for it.</p>
<p>Similarly, the clients are responsible for specifying a buffer big
enough for the rotated image. If the buffer is too small, a best effort
attempt will be made to render the image.</p>
<p>Finally, clients request the server to render the current screen to the
shared buffers using <a class='link' href='#GetNextFrame'>GetNextFrame</a>.</p>
<p><a class='link' href='#Configure'>Configure</a> can be called again with a new BufferCollectionImportToken
if the client wishes to change any of the configuration settings. In
this case all the buffers from the previous call to <a class='link' href='#Configure'>Configure</a> will
be released.</p>



#### Request {#ScreenCapture.Configure_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenCaptureConfig'>ScreenCaptureConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#ScreenCapture.Configure_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenCapture_Configure_Result'>ScreenCapture_Configure_Result</a></code>
            </td>
        </tr>
</table>

### GetNextFrame {#ScreenCapture.GetNextFrame}

<p>Following a successful call to <a class='link' href='#Configure'>Configure</a>, clients can call
GetNextFrame. This will populate a buffer with the most recent frame.</p>
<p>Clients should wait on the zx::event they pass for successful
completion of the screenshot. It is not guaranteed that the screenshot
will be completed by the time this function returns.</p>
<p>The requested image will be in the BufferCollection that the client set
up in the VMO at the index specified by buffer_id.</p>
<p>When ScreenCapture is used to provide a stream, the rate that the
client calls GetNextFrame will drive the frame rate.</p>
<p>Errors:
BAD_OPERATION if Configure was not called, or not called successfully
MISSING_ARGS if a required argument is not present
BUFFER_FULL if all buffers in the BufferCollection are in use. In this case, ReleaseFrame
must be called to make a buffer available before this function can be called successfully.</p>



#### Request {#ScreenCapture.GetNextFrame_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GetNextFrameArgs'>GetNextFrameArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#ScreenCapture.GetNextFrame_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenCapture_GetNextFrame_Result'>ScreenCapture_GetNextFrame_Result</a></code>
            </td>
        </tr>
</table>

### ReleaseFrame {#ScreenCapture.ReleaseFrame}

<p>Once the client no longer needs an image, they can call ReleaseFrame on
the VMO index of the buffer so that the server can reuse it in the future.</p>



#### Request {#ScreenCapture.ReleaseFrame_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#ScreenCapture.ReleaseFrame_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenCapture_ReleaseFrame_Result'>ScreenCapture_ReleaseFrame_Result</a></code>
            </td>
        </tr>
</table>

## Screenshot {#Screenshot}
*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=24)*
<p>Collects the current graphical content of a display.</p>


### Take {#Screenshot.Take}

<p>Collects the current graphical content of a display in a specified buffer <code>format</code> in the
sRGB color space. Note that the sRGB color space is non-linear, meaning that unit tests
doing pixel equality checks making use of non-fully saturated colors should convert to a
linear color space.</p>
<p>See https://fuchsia.dev/fuchsia-src/concepts/ui/scenic/color_spaces for more information.</p>
<p>Screenshot is taken immediately, populated with the display's content from the most recent
VSYNC.</p>
<p>If the client calls <a class='link' href='#Take'>Take</a> a second time before a first <a class='link' href='#Take'>Take</a> call returns, the server
will close the Screenshot connection with a ZX_ERR_SHOULD_WAIT epitaph.</p>
<p>If capture fails due to an internal error, the server will close the Screenshot connection
with a ZX_ERR_INTERNAL epitaph.</p>



#### Request {#Screenshot.Take_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenshotTakeRequest'>ScreenshotTakeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Screenshot.Take_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenshotTakeResponse'>ScreenshotTakeResponse</a></code>
            </td>
        </tr>
</table>

### TakeFile {#Screenshot.TakeFile}

<p>Collects the current graphical content of a display in a specified buffer <code>format</code> in the
sRGB color space. Note that the sRGB color space is non-linear, meaning that unit tests
doing pixel equality checks making use of non-fully saturated colors should convert to a
linear color space.</p>
<p>TODO(https://fxbug.dev/42065844): Link to fuchsia.dev documentation when it's up.</p>
<p>Screenshot is taken immediately, populated with the display's content from the most recent
VSYNC.</p>
<p>If the client calls <a class='link' href='#TakeFile'>TakeFile</a> a second time before a first <a class='link' href='#TakeFile'>TakeFile</a> call returns,
the server will close the Screenshot connection with a ZX_ERR_SHOULD_WAIT epitaph.</p>
<p>If capture fails due to an internal error, the server will close the Screenshot connection
with a ZX_ERR_INTERNAL epitaph.</p>
<p>This call should be used if the client is on the host and does not support VMOs,
as is the case for ffx tools.</p>



#### Request {#Screenshot.TakeFile_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenshotTakeFileRequest'>ScreenshotTakeFileRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Screenshot.TakeFile_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ScreenshotTakeFileResponse'>ScreenshotTakeFileResponse</a></code>
            </td>
        </tr>
</table>

## TrustedFlatland {#TrustedFlatland}
*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=97)*
<p>A privileged protocol for trusted Flatland sessions that require special capabilities.</p>
<p>This protocol is composed into the [Flatland] protocol. Methods in this protocol
are only available if the Flatland session was created via [TrustedFlatlandFactory].</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### ReleaseImageImmediately2 {#TrustedFlatland.ReleaseImageImmediately2}

<p>Releases an <code>Image</code> immediately, bypassing <a class='link' href='#Flatland.Present'>Flatland.Present</a> and frame-retirement
gating. This is a privileged memory-eviction path for trusted clients.</p>
<h2>Preconditions</h2>
<p>Violating any precondition closes the channel with <a class='link' href='#FlatlandError.BAD_OPERATION'>FlatlandError.BAD_OPERATION</a>:</p>
<ul>
<li>The session must have been created via <a class='link' href='#TrustedFlatlandFactory'>TrustedFlatlandFactory</a> with
<a class='link' href='#TrustedFlatlandConfig.use_flatland2_api'>TrustedFlatlandConfig.use_flatland2_api</a> set to <code>true</code>.</li>
<li><code>image_id</code> must refer to a valid, unreleased <code>Image</code> created via
<a class='link' href='#Flatland2.CreateImage2'>Flatland2.CreateImage2</a> (not <code>0</code>, unknown, or already passed to
<a class='link' href='#Flatland2.ReleaseImage2'>Flatland2.ReleaseImage2</a> or <code>ReleaseImageImmediately2</code>).</li>
</ul>
<p>On success, <code>image_id</code> is freed for reuse immediately.</p>
<h2>Immediate resource teardown and client safety requirements</h2>
<p>Unlike <a class='link' href='#Flatland2.ReleaseImage2'>Flatland2.ReleaseImage2</a>, <code>ReleaseImageImmediately2</code> does not wait for a
<a class='link' href='#Flatland.Present'>Flatland.Present</a> or vsync retirement: Scenic immediately marks the image released,
drops its import token, and tears down its display-coordinator
(<code>fuchsia.hardware.display/Coordinator.ReleaseImage</code>) and Vulkan resources on Scenic's main
thread (once any in-flight asynchronous import finishes), even if a previously presented
scene still referenced the image.</p>
<p>Scenic does &#42;&#42;not&#42;&#42; verify that the image is off-screen before releasing it:</p>
<ul>
<li>Calling <code>ReleaseImageImmediately2</code> while the image is actively displayed on a powered-on
display immediately retires the image from the display coordinator's active hardware
configuration and drops its layer(s) from any subsequent Scenic frame without waiting for
a replacement frame from this session, causing visible flicker or missing content.</li>
<li><code>ReleaseImageImmediately2</code> <strong>does not wait</strong> for in-flight GPU composition or display
scanout to finish reading the underlying Sysmem buffer.</li>
</ul>
<p>Before calling <code>ReleaseImageImmediately2</code> (and before reclaiming, unpinning, or overwriting
the backing Sysmem buffer), the client <strong>must</strong> ensure the image is not actively displayed
or being read by an in-flight render or scanout, specifically either:</p>
<ol>
<li>The image was never presented in a visible layer stack, or</li>
<li>The client has already presented a scene that no longer displays the image (for example,
removing its layer(s) from the active <code>LayerStack</code> via <a class='link' href='#Flatland2.SetStackLayers'>Flatland2.SetStackLayers</a>,
switching <code>composition_mode</code> away from <a class='link' href='#CompositionMode.IMAGE'>CompositionMode.IMAGE</a>, or presenting a blank
scene before powering off the display) <strong>and</strong> waited for that replacement or blanking
<a class='link' href='#Flatland.Present'>Flatland.Present</a> to take effect (or powered off the display after blanking).</li>
</ol>
<h2>Layer unbinding and fence semantics</h2>
<ul>
<li>Every <code>Layer</code> in this session currently bound to <code>image_id</code> has its image binding
forcibly ended (equivalent to <a class='link' href='#Flatland2.ResetLayerImage'>Flatland2.ResetLayerImage</a>): all stored
<a class='link' href='#LayerProperties'>LayerProperties</a> (including <code>composition_mode</code>) remain intact, so a layer in
<a class='link' href='#CompositionMode.IMAGE'>CompositionMode.IMAGE</a> mode contributes nothing until its next
<a class='link' href='#Flatland2.SetLayerImage'>Flatland2.SetLayerImage</a>, and any un-waited <code>acquire_fence</code> on those bindings is
dropped so a subsequent <a class='link' href='#Flatland.Present'>Flatland.Present</a> will not block on it.</li>
<li>Each ended binding's <code>release_fence</code> is &#42;&#42;not&#42;&#42; signaled synchronously by
<code>ReleaseImageImmediately2</code>; it is staged to signal on the first frame retire after &#42;&#42;this
session's next <a class='link' href='#Flatland.Present'>Flatland.Present</a>&#42;&#42; (matching <a class='link' href='#Flatland2.ResetLayerImage'>Flatland2.ResetLayerImage</a>). Clients
must not block waiting on an evicted binding's <code>release_fence</code> before issuing their next
<a class='link' href='#Flatland.Present'>Flatland.Present</a> (for example, while the display is off).</li>
</ul>



#### Request {#TrustedFlatland.ReleaseImageImmediately2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ImageId'>ImageId</a></code>
            </td>
        </tr>
</table>


## TrustedFlatlandFactory {#TrustedFlatlandFactory}
*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=77)*
<p>A privileged factory for creating Flatland sessions with special configurations.</p>
<p>This protocol is intended for trusted clients that require fine-grained control over
Flatland's behavior for performance-critical applications. It is not intended for
general use. Misuse of this API can negatively impact system performance and stability.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### CreateFlatland {#TrustedFlatlandFactory.CreateFlatland}

<p>Creates a new Flatland session with the specified configuration.</p>
<h2>Error</h2>
<p>Returns a [TrustedFlatlandFactoryError] error if the operation fails.</p>



#### Request {#TrustedFlatlandFactory.CreateFlatland_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>server_end</code></td>
            <td>
                <code>server_end:<a class='link' href='#Flatland'>Flatland</a></code>
            </td>
        </tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#TrustedFlatlandConfig'>TrustedFlatlandConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#TrustedFlatlandFactory.CreateFlatland_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TrustedFlatlandFactory_CreateFlatland_Result'>TrustedFlatlandFactory_CreateFlatland_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Allocator_RegisterBufferCollection_Response  {#Allocator_RegisterBufferCollection_Response data-text="Allocator_RegisterBufferCollection_Response"}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=117)*

&lt;EMPTY&gt;

### BufferCollectionExportToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionExportToken data-text="BufferCollectionExportToken"}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=17)*
<p>A typed wrapper for an eventpair, representing the registry endpoint of a buffer collection.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BufferCollectionExportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BufferCollectionImportToken [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionImportToken data-text="BufferCollectionImportToken"}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=23)*
<p>A typed wrapper for an eventpair, representing the Image import endpoint of a buffer
collection.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BufferCollectionImportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ColorRgba  {#ColorRgba data-text="ColorRgba"}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=73)*
<p>Represents a color with alpha channel.
Values are unorm (i.e. the valid range is [0,1]), and are in linear color
space. They are not gamma-corrected nor premultiplied.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ColorRgba.red">
            <td><code>red</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.green">
            <td><code>green</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.blue">
            <td><code>blue</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ColorRgba.alpha">
            <td><code>alpha</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ContentId  {#ContentId data-text="ContentId"}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=268)*
<p>A user-defined identifier for a particular piece of Content. See Content creation functions
(e.g. <a class='link' href='#CreateViewport'>CreateViewport</a>, <a class='link' href='#CreateImage'>CreateImage</a>) for more information.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ContentId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlatlandFactory_CreateFlatland_Response  {#FlatlandFactory_CreateFlatland_Response data-text="FlatlandFactory_CreateFlatland_Response"}
*Defined in [fuchsia.ui.composition/flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland_factory.fidl;l=46)*

&lt;EMPTY&gt;

### HitRegion  {#HitRegion data-text="HitRegion"}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=449)*
<p>An interactive area of a View, placed in the coordinate space of a specific Transform.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HitRegion.region">
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a></code>
            </td>
            <td><p>The position and size of this hit region, in the coordinate space of the Transform that owns
this hit region.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HitRegion.hit_test">
            <td><code>hit_test</code></td>
            <td>
                <code><a class='link' href='#HitTestInteraction'>HitTestInteraction</a></code>
            </td>
            <td><p>The interaction behavior specified for this hit region.
To specify "no interaction at all", remove this hit region from the owning Transform.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ImageId  {#ImageId data-text="ImageId"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=41)*
<p>A user-defined identifier for a particular image created with <a class='link' href='#Flatland.CreateImage2'>Flatland.CreateImage2</a>.</p>
<p>Zero is never a valid <code>ImageId</code>; the shared identifier rules documented on
<a class='link' href='#LayerId'>LayerId</a> also apply.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ImageId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LayerId  {#LayerId data-text="LayerId"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=19)*
<p><strong>Zero identifiers</strong>: zero is never a valid identifier, for any of these types; each
<code>Create&#42;</code> method rejects it. Unlike the classic API (where, e.g., <a class='link' href='#Flatland.SetContent'>Flatland.SetContent</a>
accepts id 0 to clear a Transform's content), Flatland2 never uses a zero id to express
clearing; where clearing is possible, it is expressed by omitting an optional field
(see <a class='link' href='#Flatland.SetTransformContent'>Flatland.SetTransformContent</a>).</p>
<p>A user-defined identifier for a particular layer. See <a class='link' href='#Flatland.CreateLayer'>Flatland.CreateLayer</a> and
<a class='link' href='#Flatland.ReleaseLayer'>Flatland.ReleaseLayer</a> for more information.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LayerId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LayerStackId  {#LayerStackId data-text="LayerStackId"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=28)*
<p>A user-defined identifier for a particular layer stack created with <a class='link' href='#Flatland.CreateLayerStack'>Flatland.CreateLayerStack</a>.</p>
<p>Zero is never a valid <code>LayerStackId</code>; the shared identifier rules documented on
<a class='link' href='#LayerId'>LayerId</a> also apply.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LayerStackId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ScreenCapture_Configure_Response  {#ScreenCapture_Configure_Response data-text="ScreenCapture_Configure_Response"}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=101)*

&lt;EMPTY&gt;

### ScreenCapture_ReleaseFrame_Response  {#ScreenCapture_ReleaseFrame_Response data-text="ScreenCapture_ReleaseFrame_Response"}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=129)*

&lt;EMPTY&gt;

### TransformId  {#TransformId data-text="TransformId"}
*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=258)*
<p>A user-defined identifier for a particular transform. See <a class='link' href='#CreateTransform'>CreateTransform</a> and
<a class='link' href='#ReleaseTransform'>ReleaseTransform</a> for more information.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TransformId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TrustedFlatlandFactory_CreateFlatland_Response  {#TrustedFlatlandFactory_CreateFlatland_Response data-text="TrustedFlatlandFactory_CreateFlatland_Response"}
*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=89)*

&lt;EMPTY&gt;

### ViewportId  {#ViewportId data-text="ViewportId"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=50)*
<p>A user-defined identifier for a particular viewport created with <a class='link' href='#Flatland.CreateViewport2'>Flatland.CreateViewport2</a>.</p>
<p>Zero is never a valid <code>ViewportId</code>; the shared identifier rules documented on
<a class='link' href='#LayerId'>LayerId</a> also apply.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ViewportId.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BlendMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BlendMode data-text="BlendMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=40)*
<p>The set of possible blending functions to choose from when determining how an image should
be composited on top of other images.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BlendMode.SRC">
<td><h3 id="BlendMode.SRC" class="add-link hide-from-toc">SRC</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that the source pixels replace the destination pixels. In other words,
the source pixels are treated as opaque, regardless of what alpha values are set.</p>
</td>
        </tr>
        <tr id="BlendMode.SRC_OVER">
<td><h3 id="BlendMode.SRC_OVER" class="add-link hide-from-toc">SRC_OVER</h3></td>
            <td><code>2</code></td>
            <td><p>The source pixels are drawn over the destination pixels. The final pixel color
that is displayed is calculated as: C_src + (1.0 - alpha_src) &#42; C_dst).</p>
</td>
        </tr>
</table>

### BlendMode2 [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BlendMode2 data-text="BlendMode2"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=52)*
<p>The set of possible blending functions to choose from when determining how an image should
be composited on top of other images.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BlendMode2.REPLACE">
<td><h3 id="BlendMode2.REPLACE" class="add-link hide-from-toc">REPLACE</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that the source pixels replace the destination pixels: source pixel
values, including alpha, are written into the output as-is, without blending
against the destination. A source pixel with partial or zero alpha is stamped
into the output with that alpha intact; it is not treated as opaque.
(This describes the blend function itself; a layer's <code>opacity</code> can demote this
mode. See <a class='link' href='#LayerProperties.blend_mode'>LayerProperties.blend_mode</a>.)</p>
</td>
        </tr>
        <tr id="BlendMode2.PREMULTIPLIED_ALPHA">
<td><h3 id="BlendMode2.PREMULTIPLIED_ALPHA" class="add-link hide-from-toc">PREMULTIPLIED_ALPHA</h3></td>
            <td><code>2</code></td>
            <td><p>The source pixels are drawn over the destination pixels. The final pixel color
that is displayed is calculated as: C_src + (1.0 - alpha_src) &#42; C_dst.</p>
</td>
        </tr>
        <tr id="BlendMode2.STRAIGHT_ALPHA">
<td><h3 id="BlendMode2.STRAIGHT_ALPHA" class="add-link hide-from-toc">STRAIGHT_ALPHA</h3></td>
            <td><code>3</code></td>
            <td><p>The source pixels are drawn over the destination pixels. The final pixel color that is
displayed is calculated as: alpha_src &#42; C_src + (1.0 - alpha_src) &#42; C_dst.</p>
</td>
        </tr>
</table>

### ChildViewStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ChildViewStatus data-text="ChildViewStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=178)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChildViewStatus.CONTENT_HAS_PRESENTED">
<td><h3 id="ChildViewStatus.CONTENT_HAS_PRESENTED" class="add-link hide-from-toc">CONTENT_HAS_PRESENTED</h3></td>
            <td><code>1</code></td>
            <td><p>The underlying Flatland session has connected its View, called <a class='link' href='#Present'>Present</a>, and the
acquisition fences of the <a class='link' href='#Present'>Present</a> call have all be reached, indicating that it has some
content ready to be displayed, and NOT that the child content has actually been shown on the
screen (a common use case is for the parent to wait for the child content to be ready before
attaching the child to the global scene graph).</p>
</td>
        </tr>
</table>

### CompositionMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CompositionMode data-text="CompositionMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=75)*
<p>Selects what a Layer composites: an image, a solid color, or nothing at all.</p>
<p><code>INVISIBLE</code> is the freshly-created state. An <code>INVISIBLE</code> layer keeps its place in any
<code>LayerStack</code> which references it, but contributes nothing to the frame. Because layer
properties are sticky (see <a class='link' href='#LayerProperties'>LayerProperties</a>), passing through <code>INVISIBLE</code> and back
loses nothing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CompositionMode.INVISIBLE">
<td><h3 id="CompositionMode.INVISIBLE" class="add-link hide-from-toc">INVISIBLE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CompositionMode.IMAGE">
<td><h3 id="CompositionMode.IMAGE" class="add-link hide-from-toc">IMAGE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="CompositionMode.SOLID_COLOR">
<td><h3 id="CompositionMode.SOLID_COLOR" class="add-link hide-from-toc">SOLID_COLOR</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### FlatlandError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FlatlandError data-text="FlatlandError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=15)*
<p>The set of error codes returned in <a class='link' href='#OnError'>OnError</a>. Any error causes the Flatland channel to be
closed.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FlatlandError.BAD_OPERATION">
<td><h3 id="FlatlandError.BAD_OPERATION" class="add-link hide-from-toc">BAD_OPERATION</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that the parameters used in the function calls are invalid.</p>
</td>
        </tr>
        <tr id="FlatlandError.NO_PRESENTS_REMAINING">
<td><h3 id="FlatlandError.NO_PRESENTS_REMAINING" class="add-link hide-from-toc">NO_PRESENTS_REMAINING</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates that <code>additional_present_credits</code> field was not properly processed and the client
queued more <a class='link' href='#Present'>Present</a>s than allowed.</p>
</td>
        </tr>
        <tr id="FlatlandError.BAD_HANGING_GET">
<td><h3 id="FlatlandError.BAD_HANGING_GET" class="add-link hide-from-toc">BAD_HANGING_GET</h3></td>
            <td><code>3</code></td>
            <td><p>Indicates that the client has overwritten hanging gets in the protocols returned.</p>
</td>
        </tr>
</table>

### FlatlandFactoryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FlatlandFactoryError data-text="FlatlandFactoryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland_factory.fidl;l=16)*
<p>An error that can occur when using <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#FlatlandFactory.CreateFlatland'>FlatlandFactory.CreateFlatland</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FlatlandFactoryError.INVALID_ARGS">
<td><h3 id="FlatlandFactoryError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>Client provided an invalid configuration, so no Flatland session could be created.</p>
</td>
        </tr>
        <tr id="FlatlandFactoryError.INTERNAL">
<td><h3 id="FlatlandFactoryError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>2</code></td>
            <td><p>The server was unable to establish the Flatland session for an unspecified reason
that is not the client's fault.</p>
</td>
        </tr>
</table>

### HitTestInteraction [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HitTestInteraction data-text="HitTestInteraction"}
Type: <code>uint8</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=435)*
<p>The kind of hit test interaction expected for a hit region.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HitTestInteraction.DEFAULT">
<td><h3 id="HitTestInteraction.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>0</code></td>
            <td><p>The natural default behavior is for a hit region to interact with both regular hit testing
and accessibility hit testing.</p>
</td>
        </tr>
        <tr id="HitTestInteraction.SEMANTICALLY_INVISIBLE">
<td><h3 id="HitTestInteraction.SEMANTICALLY_INVISIBLE" class="add-link hide-from-toc">SEMANTICALLY_INVISIBLE</h3></td>
            <td><code>1</code></td>
            <td><p>Interacts with regular hit testing, but is skipped by accessibility hit testing so hits can
pass through to Transforms behind it in the same View and to any Views embedded inside that
View. Never passes accessibility hit tests through to a parent or sibling View behind that
View. Here, "semantics" refers to accessibility's semantic tree data, which describes UI
elements in a View.</p>
</td>
        </tr>
</table>

### ImageFlip [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ImageFlip data-text="ImageFlip"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=83)*
<p>The set of possible image flip functions to choose from when determining how the image texture
should be displayed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 33</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ImageFlip.NONE">
<td><h3 id="ImageFlip.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ImageFlip.LEFT_RIGHT">
<td><h3 id="ImageFlip.LEFT_RIGHT" class="add-link hide-from-toc">LEFT_RIGHT</h3></td>
            <td><code>1</code></td>
            <td><p>Let V be the vertical axis of reflection, positioned at width/2. Then each pixel's x
coordinate is reflected across V. The y coordinates remain constant. For instance:
|1234|                |4321|
|abcd|  would become  |dcba|</p>
</td>
        </tr>
        <tr id="ImageFlip.UP_DOWN">
<td><h3 id="ImageFlip.UP_DOWN" class="add-link hide-from-toc">UP_DOWN</h3></td>
            <td><code>2</code></td>
            <td><p>Let H be the horizontal axis of reflection, positioned at height/2. Then each pixel's y
coordinate is reflected across H. The x coordinates remain constant. For instance:
|1234|                |abcd|
|abcd|  would become  |1234|</p>
</td>
        </tr>
</table>

### Orientation [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Orientation data-text="Orientation"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=30)*
<p>In Flatland, the +X axis is to the right and +Y axis is down. There is no notion of a Z axis.
Due to the lack of a Z axis, there is no mathematical notion of "handedness" (either right or
left) with respect to rotation. Thus, we define a counter-clockwise rotation in the same way
as if a skeuomorphic clock were to be displayed on the screen, with the hands of said clock
moving in a CCW motion from the POV of the observer.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Orientation.CCW_0_DEGREES">
<td><h3 id="Orientation.CCW_0_DEGREES" class="add-link hide-from-toc">CCW_0_DEGREES</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Orientation.CCW_90_DEGREES">
<td><h3 id="Orientation.CCW_90_DEGREES" class="add-link hide-from-toc">CCW_90_DEGREES</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Orientation.CCW_180_DEGREES">
<td><h3 id="Orientation.CCW_180_DEGREES" class="add-link hide-from-toc">CCW_180_DEGREES</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="Orientation.CCW_270_DEGREES">
<td><h3 id="Orientation.CCW_270_DEGREES" class="add-link hide-from-toc">CCW_270_DEGREES</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### ParentViewportStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ParentViewportStatus data-text="ParentViewportStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=131)*
<p>ParentViewportWatchers will be informed when they are actively attached to a output display
(either directly, or through a chain of parent Viewports) and when they are not. Until they are
connected to a display, some pieces of information (such as pixel scale) may be unavailable.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ParentViewportStatus.CONNECTED_TO_DISPLAY">
<td><h3 id="ParentViewportStatus.CONNECTED_TO_DISPLAY" class="add-link hide-from-toc">CONNECTED_TO_DISPLAY</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ParentViewportStatus.DISCONNECTED_FROM_DISPLAY">
<td><h3 id="ParentViewportStatus.DISCONNECTED_FROM_DISPLAY" class="add-link hide-from-toc">DISCONNECTED_FROM_DISPLAY</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### RegisterBufferCollectionError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegisterBufferCollectionError data-text="RegisterBufferCollectionError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=12)*
<p>The set of error codes returned by Allocator::RegisterBufferCollection().</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegisterBufferCollectionError.BAD_OPERATION">
<td><h3 id="RegisterBufferCollectionError.BAD_OPERATION" class="add-link hide-from-toc">BAD_OPERATION</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### RegisterBufferCollectionUsage [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegisterBufferCollectionUsage data-text="RegisterBufferCollectionUsage"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=29)*
<p>The possible usages for registered buffer collection.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegisterBufferCollectionUsage.DEFAULT">
<td><h3 id="RegisterBufferCollectionUsage.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td><code>0</code></td>
            <td><p>DEFAULT means that the specified buffer collection will be used for
Flatland and gfx image creation.</p>
<p>See <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateImage'>Flatland.CreateImage</a> for more.</p>
</td>
        </tr>
        <tr id="RegisterBufferCollectionUsage.SCREENSHOT">
<td><h3 id="RegisterBufferCollectionUsage.SCREENSHOT" class="add-link hide-from-toc">SCREENSHOT</h3></td>
            <td><code>1</code></td>
            <td><p>SCREENSHOT means that the specified buffer collection will be used for
screenshotting purposes.</p>
</td>
        </tr>
</table>

### Rotation [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Rotation data-text="Rotation"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=34)*
<p>The rotation to be applied to the image.</p>
<p>If a given display is rotated, say, 270 degrees according to its
<code>display_info</code> config file, then applying the equal and opposite rotation,
<a class='link' href='#CW_270_DEGREES'>CW_270_DEGREES</a>, should cancel the display rotation leading to a
correctly rendered screenshot.</p>
<p>Clients should allocate an image according to the final dimensions they
ultimately want to use, i.e. after rotation. These would be identical
to the <code>width</code> and <code>height</code> values found in the <code>display_info</code> config file.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Rotation.CW_0_DEGREES">
<td><h3 id="Rotation.CW_0_DEGREES" class="add-link hide-from-toc">CW_0_DEGREES</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Rotation.CW_90_DEGREES">
<td><h3 id="Rotation.CW_90_DEGREES" class="add-link hide-from-toc">CW_90_DEGREES</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Rotation.CW_180_DEGREES">
<td><h3 id="Rotation.CW_180_DEGREES" class="add-link hide-from-toc">CW_180_DEGREES</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="Rotation.CW_270_DEGREES">
<td><h3 id="Rotation.CW_270_DEGREES" class="add-link hide-from-toc">CW_270_DEGREES</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### ScreenCaptureError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScreenCaptureError data-text="ScreenCaptureError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=10)*
<p>The possible errors from the ScreenCapture protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScreenCaptureError.MISSING_ARGS">
<td><h3 id="ScreenCaptureError.MISSING_ARGS" class="add-link hide-from-toc">MISSING_ARGS</h3></td>
            <td><code>1</code></td>
            <td><p>One or more required arguments are missing in the table argument.</p>
</td>
        </tr>
        <tr id="ScreenCaptureError.INVALID_ARGS">
<td><h3 id="ScreenCaptureError.INVALID_ARGS" class="add-link hide-from-toc">INVALID_ARGS</h3></td>
            <td><code>2</code></td>
            <td><p>One or more of the arguments was not valid.</p>
</td>
        </tr>
        <tr id="ScreenCaptureError.BAD_OPERATION">
<td><h3 id="ScreenCaptureError.BAD_OPERATION" class="add-link hide-from-toc">BAD_OPERATION</h3></td>
            <td><code>3</code></td>
            <td><p>A general error occurred during the method call.</p>
</td>
        </tr>
        <tr id="ScreenCaptureError.BUFFER_FULL">
<td><h3 id="ScreenCaptureError.BUFFER_FULL" class="add-link hide-from-toc">BUFFER_FULL</h3></td>
            <td><code>4</code></td>
            <td><p>Error that is returned if <a class='link' href='#GetNextFrame'>GetNextFrame</a> is called when all of the VMOs in the
BufferCollection have been rendered to. <a class='link' href='#ReleaseFrame'>ReleaseFrame</a> must be called before a
successful call to GetNextFrame can be made.</p>
</td>
        </tr>
</table>

### ScreenshotFormat [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScreenshotFormat data-text="ScreenshotFormat"}
Type: <code>uint8</code>

*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=11)*
<p>The different formats of Screenshot that can be requested.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScreenshotFormat.BGRA_RAW">
<td><h3 id="ScreenshotFormat.BGRA_RAW" class="add-link hide-from-toc">BGRA_RAW</h3></td>
            <td><code>0</code></td>
            <td><p>The default format, requesting a tightly packed pixel data with 32 bit BGRA pixels.</p>
</td>
        </tr>
        <tr id="ScreenshotFormat.RGBA_RAW">
<td><h3 id="ScreenshotFormat.RGBA_RAW" class="add-link hide-from-toc">RGBA_RAW</h3></td>
            <td><code>2</code></td>
            <td><p>Requests tightly packed pixel data with 32 bit RGBA pixels.</p>
</td>
        </tr>
        <tr id="ScreenshotFormat.PNG">
<td><h3 id="ScreenshotFormat.PNG" class="add-link hide-from-toc">PNG</h3></td>
            <td><code>1</code></td>
            <td><p>Requests tightly packed pixel data which is compressed into PNG format.</p>
</td>
        </tr>
</table>

### TrustedFlatlandFactoryError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TrustedFlatlandFactoryError data-text="TrustedFlatlandFactoryError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=64)*
<p>An error that can occur when using the [TrustedFlatlandFactory].</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TrustedFlatlandFactoryError.BAD_OPERATION">
<td><h3 id="TrustedFlatlandFactoryError.BAD_OPERATION" class="add-link hide-from-toc">BAD_OPERATION</h3></td>
            <td><code>1</code></td>
            <td><p>A general error occurred during the method call. This may happen if the configuration
is invalid or if the system is unable to create a new Flatland session.</p>
</td>
        </tr>
</table>


## **TABLES**

### Flatland2NotifyExpectedPresentRequest  {#Flatland2NotifyExpectedPresentRequest data-text="Flatland2NotifyExpectedPresentRequest"}


*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=556)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Flatland2NotifyExpectedPresentRequest.expected_present_time">
<td><h3 id="Flatland2NotifyExpectedPresentRequest.expected_present_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>expected_present_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#InstantMono'>InstantMono</a></code>
            </td>
            <td><p>Monotonic timestamp (<code>CLOCK_MONOTONIC</code>) when the next frame is
expected to be presented. When omitted or non-positive, the expected
presentation time is unspecified.</p>
</td>
        </tr>
        <tr id="Flatland2NotifyExpectedPresentRequest.frame_interval">
<td><h3 id="Flatland2NotifyExpectedPresentRequest.frame_interval" class="add-link hide-from-toc">2</h3></td>
            <td><code>frame_interval</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#DurationMono'>DurationMono</a></code>
            </td>
            <td><p>Expected monotonic interval between upcoming frames. When omitted or
non-positive, the cadence is unspecified or unchanged.</p>
</td>
        </tr>
</table>

### FlatlandConfig  {#FlatlandConfig data-text="FlatlandConfig"}


*Defined in [fuchsia.ui.composition/flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland_factory.fidl;l=8)*
<p>Configuration parameters for instantiating a regular Flatland session.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FlatlandConfig.use_flatland2">
<td><h3 id="FlatlandConfig.use_flatland2" class="add-link hide-from-toc">1</h3></td>
            <td><code>use_flatland2</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, opts the session into the Flatland2 API surface and layer data model.
Defaults to false.</p>
</td>
        </tr>
</table>

### FrameInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FrameInfo data-text="FrameInfo"}


*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=64)*
<p>Metadata about the frame rendered by <a class='link' href='#GetNextFrame'>GetNextFrame</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FrameInfo.buffer_id">
<td><h3 id="FrameInfo.buffer_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of the VMO where the requested frame has been rendered. Required.</p>
</td>
        </tr>
</table>

### GetNextFrameArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#GetNextFrameArgs data-text="GetNextFrameArgs"}


*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=58)*
<p>The arguments passed into the <a class='link' href='#GetNextFrame'>GetNextFrame</a> call. All fields are necessary.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GetNextFrameArgs.event">
<td><h3 id="GetNextFrameArgs.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The event that will signal when the requested frame has been rendered. Required.</p>
</td>
        </tr>
</table>

### ImageProperties  {#ImageProperties data-text="ImageProperties"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=251)*
<p>The properties of an Image as defined by the client. These properties determine how an Image
uses the backing BufferCollection. See <a class='link' href='#CreateImage'>CreateImage</a> for more information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ImageProperties.size">
<td><h3 id="ImageProperties.size" class="add-link hide-from-toc">1</h3></td>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The size of the Image in pixels.</p>
</td>
        </tr>
</table>

### LayerProperties  {#LayerProperties data-text="LayerProperties"}


*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=101)*
<p>Stateful properties associated with a Layer.</p>
<p>All fields are sticky: <a class='link' href='#SetLayerProperties'>SetLayerProperties</a> merges the provided table into the
layer's stored properties, and stored values persist across
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> cycles, <a class='link' href='#SetLayerImage'>SetLayerImage</a> calls,
<a class='link' href='#ResetLayerImage'>ResetLayerImage</a> calls, and composition mode changes. Fields not used by the
current composition mode keep their values, and take effect again when a mode that
uses them is re-entered. Nothing is cleared implicitly; <a class='link' href='#ResetLayer'>ResetLayer</a> is the only
operation that forgets stored properties.</p>
<p>&#42;&#42;Hints (Safety and Performance Semantics)&#42;&#42;:
Hints (such as <a class='link' href='#hint_damage_rects'>hint_damage_rects</a> and <a class='link' href='#hint_visible_rects'>hint_visible_rects</a>) are optional
optimization details provided by the client.</p>
<ul>
<li><strong>Ignorable by Design</strong>: The implementation is free to ignore these hints. If ignored,
rendering remains fully correct, though possibly less optimal.</li>
<li><strong>Correct Hints</strong>: Yield the identical visual result but may improve performance (e.g.,
by allowing composition shortcuts or partial updates).</li>
<li><strong>Incorrect Hints</strong>: May result in rendering artifacts, stale regions, or incorrect
pixels on the display, as the implementation might optimize based on false assumptions.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LayerProperties.display_rect">
<td><h3 id="LayerProperties.display_rect" class="add-link hide-from-toc">1</h3></td>
            <td><code>display_rect</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectU'>RectU</a></code>
            </td>
            <td><p>The rectangle where the layer content will be displayed in its local coordinate space.</p>
<p>For image layers, visual properties are applied in the following order:</p>
<ol>
<li><strong>Sample</strong>: The region specified by <code>sample_rect</code> is extracted from the image.</li>
<li><strong>Transform</strong>: The sampled region is flipped and rotated as specified by <code>transform</code>.</li>
<li><strong>Scale/Fit</strong>: Transformed content is implicitly scaled to fit the <code>display_rect</code>.</li>
</ol>
<p>Hardware image scaling is requested implicitly when the dimensions of the transformed
<code>sample_rect</code> differ from the extent of the <code>display_rect</code>. Not all display hardware supports
scaling, or may have limitations.</p>
<p>The dimensions of <code>display_rect</code> must account for image dimension changes caused by rotations
to avoid implicit scaling or distortion. For example, rotating a 600x300 pixel region
by 90 degrees would require specifying 300x600 dimensions here to maintain the aspect ratio.</p>
<p><strong>Note</strong>: This rectangle is specified in the local space of the LayerStack (or the Transform
the LayerStack is attached to). Any scaling applied by parent transforms in the Flatland scene
graph will further affect the final size on the physical display.</p>
<p>Default: (0,0,0,0). The layer will not be visible until a rectangle with non-zero
width and height is set.</p>
</td>
        </tr>
        <tr id="LayerProperties.opacity">
<td><h3 id="LayerProperties.opacity" class="add-link hide-from-toc">2</h3></td>
            <td><code>opacity</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The opacity of the layer, in the range [0..1].</p>
<p>Multiplies with opacity inherited from <code>Transform</code>s above the layer's <code>LayerStack</code>
(see <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.SetOpacity'>Flatland.SetOpacity</a>) to give the layer's <em>effective
opacity</em>. The layer renders as if its content's own alpha (image pixels' alpha, or
<code>color.alpha</code> for a solid-color layer) were scaled by the effective opacity; since
this requires blending, a <code>REPLACE</code> layer with effective opacity below 1.0 renders
as <code>PREMULTIPLIED_ALPHA</code> (see <a class='link' href='#blend_mode'>blend_mode</a>). A layer with effective opacity 0.0
is invisible.</p>
<p>Default: 1.0 (the content's own alpha applies unmodified).</p>
</td>
        </tr>
        <tr id="LayerProperties.blend_mode">
<td><h3 id="LayerProperties.blend_mode" class="add-link hide-from-toc">3</h3></td>
            <td><code>blend_mode</code></td>
            <td>
                <code><a class='link' href='#BlendMode2'>BlendMode2</a></code>
            </td>
            <td><p>The blend mode used to composite the layer over the content beneath it.</p>
<p><code>REPLACE</code> is honored only while the layer's effective opacity is 1.0 (see <a class='link' href='#opacity'>opacity</a>);
at lower effective opacity the layer renders as <code>PREMULTIPLIED_ALPHA</code>, so that opacity
always fades the layer. To write exact sub-unity alpha values into the output (e.g.
punching a hole for an underlay), author them in the content itself (the image's own
pixels, or <code>color.alpha</code> for a solid-color layer) and leave <code>opacity</code> at 1.0.</p>
<p><code>STRAIGHT_ALPHA</code> names a content <em>encoding</em>, and is meaningful for image
content. A solid-color layer's encoding is fixed by the API (<code>color</code> is straight
RGBA regardless of <code>blend_mode</code>), so for solid-color content <code>STRAIGHT_ALPHA</code> is
accepted and composites identically to <code>PREMULTIPLIED_ALPHA</code>.</p>
<p>Default: <code>BlendMode2.REPLACE</code>.</p>
</td>
        </tr>
        <tr id="LayerProperties.color">
<td><h3 id="LayerProperties.color" class="add-link hide-from-toc">4</h3></td>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#ColorRgba'>ColorRgba</a></code>
            </td>
            <td><p>The color to fill the layer with, as straight (non-premultiplied) RGBA regardless
of <code>blend_mode</code>. The compositor performs any conversion needed for rendering.</p>
<p>Default: opaque white (1.0, 1.0, 1.0, 1.0).</p>
</td>
        </tr>
        <tr id="LayerProperties.sample_rect">
<td><h3 id="LayerProperties.sample_rect" class="add-link hide-from-toc">5</h3></td>
            <td><code>sample_rect</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a></code>
            </td>
            <td><p>Describes the region inside the image to sample from, in unnormalized coordinates
(rect width/height match image width/height).</p>
<p>Default: (0,0,0,0), which is interpreted as the entire image region.  A client can
reset to the full image by setting this field to (0,0,0,0).</p>
<p>Must lie within the bounds of the bound image. This is checked during
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>, and only for layers whose
<code>composition_mode</code> is <code>IMAGE</code>, so the order of calls within a batch does not
matter: a rect and an image of matching size may be set in either order, and a
rect set while no image is bound (or while another mode is in effect) is stored
without complaint. A violation at <code>Present</code> closes the connection with
<code>BAD_OPERATION</code>.</p>
<p>Unlike <a class='link' href='#Flatland.SetImageSampleRegion'>Flatland.SetImageSampleRegion</a>, no <code>1e-3</code> tolerance is applied when
<code>x + width &gt; image_width</code> or <code>y + height &gt; image_height</code>. Clients computing texel
rects in floating point must clamp to <code>[0, image_size]</code> themselves (or pass
<code>(0, 0, 0, 0)</code> for the full image).</p>
</td>
        </tr>
        <tr id="LayerProperties.transform">
<td><h3 id="LayerProperties.transform" class="add-link hide-from-toc">6</h3></td>
            <td><code>transform</code></td>
            <td>
                <code><a class='link' href='#FlipThenRotate'>FlipThenRotate</a></code>
            </td>
            <td><p>Specifies image transform.</p>
<p>Default: No transformation (identity).</p>
</td>
        </tr>
        <tr id="LayerProperties.hint_damage_rects">
<td><h3 id="LayerProperties.hint_damage_rects" class="add-link hide-from-toc">7</h3></td>
            <td><code>hint_damage_rects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectU'>RectU</a>&gt;</code>
            </td>
            <td><p>A hint describing the region of the source image that has changed since the last frame,
matching Android HWC3 <code>LayerCommand.damage</code> semantics. Specified in the coordinate space
of the source image (buffer).</p>
<p>Semantics:</p>
<ul>
<li>Empty vector <code>[]</code>: the entire <code>sample_rect</code> is damaged (default).</li>
<li>Single all-zero rect <code>[{0, 0, 0, 0}]</code>: layer image contents are unchanged since the
previous frame.</li>
<li>Non-empty valid rects: only the listed sub-regions changed.</li>
</ul>
<p>Persistence and merging:</p>
<ul>
<li>Like all other <a class='link' href='#LayerProperties'>LayerProperties</a> fields, <code>hint_damage_rects</code> is sticky across
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a> cycles, <a class='link' href='#SetLayerImage'>SetLayerImage</a> calls,
<a class='link' href='#ResetLayerImage'>ResetLayerImage</a> calls, and composition mode changes; only <a class='link' href='#ResetLayer'>ResetLayer</a> resets it
to its default <code>[]</code>.</li>
<li>Within a single <code>Present</code> cycle, later <a class='link' href='#SetLayerProperties'>SetLayerProperties</a> calls specifying
<code>hint_damage_rects</code> overwrite earlier ones, and call order relative to <a class='link' href='#SetLayerImage'>SetLayerImage</a>
does not matter.</li>
<li>When <a class='link' href='#SetLayerImage'>SetLayerImage</a> is called without a companion <a class='link' href='#SetLayerProperties'>SetLayerProperties</a> specifying
<code>hint_damage_rects</code>, Scenic applies the layer's stored sticky <code>hint_damage_rects</code> to the
new image update (initially <code>[]</code> for full damage). Clients that previously set partial
damage or <code>[{0, 0, 0, 0}]</code> must explicitly update <code>hint_damage_rects</code> (e.g. to <code>[]</code> for
full damage) when a subsequent image update damages a different region.</li>
</ul>
<p>In-place updates and static layers:</p>
<ul>
<li>Specifying any non-sentinel <code>hint_damage_rects</code> (including <code>[]</code>) via
<a class='link' href='#SetLayerProperties'>SetLayerProperties</a> without <a class='link' href='#SetLayerImage'>SetLayerImage</a> signals an in-place content update on
the bound image. Rebinding the same <code>image_id</code> via <a class='link' href='#SetLayerImage'>SetLayerImage</a> also signals an
in-place content update.</li>
<li>Omitting <code>hint_damage_rects</code> without <a class='link' href='#SetLayerImage'>SetLayerImage</a> leaves the layer's content
static (the stored sticky <code>hint_damage_rects</code> is not re-applied without a content
update).</li>
<li>Combining <a class='link' href='#SetLayerImage'>SetLayerImage</a> with <code>[{0, 0, 0, 0}]</code> (either in the same <code>Present</code> cycle or
via a sticky stored <code>[{0, 0, 0, 0}]</code>) rebinds the image while hinting that its pixels are
unchanged.</li>
</ul>
<p>Default: Empty vector (interpreted as the entire sample rect being damaged).</p>
<p>Refer to <a class='link' href='#LayerProperties'>LayerProperties</a> for the general safety and performance semantics of hints.</p>
</td>
        </tr>
        <tr id="LayerProperties.hint_visible_rects">
<td><h3 id="LayerProperties.hint_visible_rects" class="add-link hide-from-toc">8</h3></td>
            <td><code>hint_visible_rects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectU'>RectU</a>&gt;</code>
            </td>
            <td><p>A hint describing the visible region of the layer on the screen.
Specified in the local coordinate space of the Layer (matching <code>display_rect</code>).</p>
<p>Default: Empty vector (interpreted as the entire <code>display_rect</code> being visible).</p>
<p>Refer to <a class='link' href='#LayerProperties'>LayerProperties</a> for the general safety and performance semantics of hints.</p>
</td>
        </tr>
        <tr id="LayerProperties.composition_mode">
<td><h3 id="LayerProperties.composition_mode" class="add-link hide-from-toc">9</h3></td>
            <td><code>composition_mode</code></td>
            <td>
                <code><a class='link' href='#CompositionMode'>CompositionMode</a></code>
            </td>
            <td><p>Selects which of the property groups above is in effect; see <a class='link' href='#CompositionMode'>CompositionMode</a>.</p>
<p>Default: <code>CompositionMode.INVISIBLE</code>.</p>
</td>
        </tr>
</table>

### LayoutInfo  {#LayoutInfo data-text="LayoutInfo"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=101)*
<p>The return type of <a class='link' href='#GetLayout'>GetLayout</a>. This table contains most of the information necessary
for a client to decide how to layout their content in a Flatland session. This data may be
provided to the client before the command that creates the View is presented, so that the
client may lay out content properly before their first call to <a class='link' href='#Present'>Present</a>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LayoutInfo.logical_size">
<td><h3 id="LayoutInfo.logical_size" class="add-link hide-from-toc">1</h3></td>
            <td><code>logical_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The layout size of a View in logical pixels, defined by the parent's call to
<a class='link' href='#SetViewportProperties'>SetViewportProperties</a>.</p>
<p>The logical size also serves as the clip boundary of the View. Anything outside the clip
boundary will not be rendered. Hence, the View's Root Transform has a useful coordinate
space of (0, 0) to (logical_size.width, logical_size.height).</p>
<p>Clients should re-layout their content when this value changes.</p>
</td>
        </tr>
        <tr id="LayoutInfo.device_pixel_ratio">
<td><h3 id="LayoutInfo.device_pixel_ratio" class="add-link hide-from-toc">3</h3></td>
            <td><code>device_pixel_ratio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#VecF'>VecF</a></code>
            </td>
            <td><p>The ratio of display's physical pixels to device independent pixels. Each logical pixel of a
View is displayed on-screen by one or more physical pixels, as determined by this scale.
Clients should not necessarily re-layout their content when this value changes, but
accommodate by reallocating their Image buffers to avoid sampling artifacts. The HiDPI-aware
client should allocate buffers that are sized (<code>logical_size</code>&#42;<code>device_pixel_ratio</code>).</p>
</td>
        </tr>
        <tr id="LayoutInfo.inset">
<td><h3 id="LayoutInfo.inset" class="add-link hide-from-toc">4</h3></td>
            <td><code>inset</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Inset'>Inset</a></code>
            </td>
            <td><p>The offsets between the edges and the visible rectangle of the View. The clients can assume
that the boundary region between the inset and the View edge is occluded, and should adjust
content layout to avoid this region. This inset is described in the view's logical
coordinate system. The HiDPI-aware clients should scale this by <code>device_pixel_ratio</code>.</p>
</td>
        </tr>
</table>

### OnNextFrameBeginValues  {#OnNextFrameBeginValues data-text="OnNextFrameBeginValues"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=378)*
<p>Fields that a client needs in order to produce its next frame, returned in
<a class='link' href='#OnNextFrameBegin'>OnNextFrameBegin</a>. Unless otherwise noted below, each field is guaranteed to be set and
contain valid information.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="OnNextFrameBeginValues.additional_present_credits">
<td><h3 id="OnNextFrameBeginValues.additional_present_credits" class="add-link hide-from-toc">1</h3></td>
            <td><code>additional_present_credits</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of <em>additional</em> <a class='link' href='#Present'>Present</a> calls allowed to the client so that they
can call <a class='link' href='#Present'>Present</a> further times. This is a delta in the present
credit budget, not the absolute number of present credits.</p>
<p>Omitted when the session skips present credits
(<a class='link' href='#TrustedFlatlandConfig.skips_present_credits'>TrustedFlatlandConfig.skips_present_credits</a>).</p>
</td>
        </tr>
        <tr id="OnNextFrameBeginValues.future_presentation_infos">
<td><h3 id="OnNextFrameBeginValues.future_presentation_infos" class="add-link hide-from-toc">2</h3></td>
            <td><code>future_presentation_infos</code></td>
            <td>
                <code><a class='link' href='#FuturePresentationInfos'>FuturePresentationInfos</a></code>
            </td>
            <td><p>Information about future presentation and latch times that a client may aim for
precise scheduling behavior.</p>
</td>
        </tr>
</table>

### PresentArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PresentArgs data-text="PresentArgs"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=279)*
<p>Arguments passed into <a class='link' href='#Present'>Present</a>. All arguments are optional, and if an
argument is omitted Flatland will use a reasonable default, specified below.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PresentArgs.requested_presentation_time">
<td><h3 id="PresentArgs.requested_presentation_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>requested_presentation_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p><code>requested_presentation_time</code> specifies the time on or after which the client would like the
enqueued operations to take visible effect (light up pixels on the screen), expressed in
nanoseconds in the <code>CLOCK_MONOTONIC</code> timebase.</p>
<p>The default <code>requested_presentation_time</code> is 0.</p>
<p>Using a <code>requested_presentation_time</code> in the present or past (such as 0) schedules enqueued
operations to take visible effect as soon as possible, during the next frame to be prepared.</p>
<p>Using a <code>requested_presentation_time</code> in the future schedules the enqueued operations to
take visible effect on or as closely as possible after the stated time, but no earlier.</p>
<p>Each rendered frame has a target presentation time. This is when Flatland aims to have the
frame presented to the user. Before rendering a frame, Flatland applies all
enqueued operations associated with all squashable calls to <a class='link' href='#Present'>Present</a> whose
<code>requested_presentation_time</code> is on or before the frame's target presentation time.</p>
</td>
        </tr>
        <tr id="PresentArgs.acquire_fences">
<td><h3 id="PresentArgs.acquire_fences" class="add-link hide-from-toc">2</h3></td>
            <td><code>acquire_fences</code></td>
            <td>
                <code>vector&lt;handle&lt;event&gt;&gt;:16</code>
            </td>
            <td><p>Flatland will wait until all of a Flatland session's <code>acquire_fences</code> are ready before it
will execute the presented commands. Not signaling <code>acquire_fences</code> will block the current
<a class='link' href='#Present'>Present</a> as well as the following ones even if their <code>acquire_fences</code> are signaled.</p>
<p>The default <code>acquire_fences</code> value is the empty vector.</p>
</td>
        </tr>
        <tr id="PresentArgs.release_fences">
<td><h3 id="PresentArgs.release_fences" class="add-link hide-from-toc">3</h3></td>
            <td><code>release_fences</code></td>
            <td>
                <code>vector&lt;handle&lt;event&gt;&gt;:16</code>
            </td>
            <td><p>Flatland will signal all <code>release_fences</code> when it is safe to reuse resources which no longer
appear in the local scene graph at the time of the current <a class='link' href='#Present'>Present</a>.  At the latest, this
will happen when the local scene graph (checkpointed at this <a class='link' href='#Present'>Present</a>) has been
integrated into the global scene graph, and the global scene has been displayed on screen.</p>
<p>(Under some circumstances, the fences may be signaled earlier, but clients do not need to
worry about this: the fences will only be signaled when it is safe to reuse the associated
resources).</p>
<p>These fences are intended to manage the reuse of shared memory resources such as sysmem
buffers.  For example, it is undesirable for the client to render into an image which is
currently displayed on screen, because this may result in graphical artifacts such as
tearing.</p>
<p>It is up to the client to maintain the mapping between each fence and the resources which
will become reusable when the fence is signaled.  A common strategy is to keep track of
resources which were used by the previous <a class='link' href='#Present'>Present</a> but are no longer used by the current
<a class='link' href='#Present'>Present</a>.  For example, if an image is removed from the scene by the current <a class='link' href='#Present'>Present</a>,
the client would insert a fence here.  When the fence is later signaled, the client knows
that it is safe to render into the image and insert it into the local scene graph in a
subsequent <a class='link' href='#Present'>Present</a>.</p>
<p>If an error occurs, Flatland may close the channel without signaling these fences.  Clients
may immediately release shared buffers, but they should not immediately modify such buffers,
because they may still be displayed on screen.  There is currently no good signal available
to the client about when it is safe to reuse shared buffers.</p>
<p>The default <code>release_fences</code> value is the empty vector.</p>
</td>
        </tr>
        <tr id="PresentArgs.unsquashable">
<td><h3 id="PresentArgs.unsquashable" class="add-link hide-from-toc">4</h3></td>
            <td><code>unsquashable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>unsquashable</code> is true, then the update is guaranteed to be uniquely shown for at
least one vsync interval.</p>
<p>If <code>unsquashable</code> is false, then the update can be combined with those that come after
it.</p>
<p>If absent, <code>unsquashable</code> is false.</p>
</td>
        </tr>
        <tr id="PresentArgs.present_fences">
<td><h3 id="PresentArgs.present_fences" class="add-link hide-from-toc">7</h3></td>
            <td><code>present_fences</code></td>
            <td>
                <code>vector&lt;handle&lt;counter&gt;&gt;:16</code>
            </td>
            <td><p>Flatland will signal all <code>present_fences</code> when the frame corresponding to this <code>Present</code>
is reported as displayed by the display hardware.  Additionally, each fence will have the
monotonic timestamp of the corresponding vsync written into it.</p>
<p>The default <code>present_fences</code> value is the empty vector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="PresentArgs.release_counters">
<td><h3 id="PresentArgs.release_counters" class="add-link hide-from-toc">8</h3></td>
            <td><code>release_counters</code></td>
            <td>
                <code>vector&lt;handle&lt;counter&gt;&gt;:16</code>
            </td>
            <td><p>Flatland will signal all <code>release_counters</code> when it is safe to reuse resources which no
longer appear in the local scene graph at the time of the current <code>Present</code> (i.e. resources
from the previous present). This is similar to <code>release_fences</code> but by using counters
instead of events, counters hold the monotonic timestamp of when resources became safe for
reuse. The event based <code>release_fences</code> can be used simultaneously with <code>release_counters</code>
for resources that don't care about this timestamp.</p>
<p>The default <code>release_counters</code> value is the empty vector.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### RegisterBufferCollectionArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RegisterBufferCollectionArgs data-text="RegisterBufferCollectionArgs"}


*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=54)*
<p>The table of arguments for <a class='link' href='#RegisterBufferCollection'>RegisterBufferCollection</a>. Note that some
fields below are REQUIRED.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegisterBufferCollectionArgs.export_token">
<td><h3 id="RegisterBufferCollectionArgs.export_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>export_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a></code>
            </td>
            <td><p>Clients can send <a class='link' href='#export_token'>export_token</a> to register buffer collections with Allocator to be used
later in <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland'>Flatland</a> instances or other Scenic APIs, such as
Screenshot.</p>
<p>For example, by passing a <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a> containing the matching peer of
<a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a>, they can create image resources via
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateImage'>Flatland.CreateImage</a>.</p>
<p>Clients should wait for the response before using <code>import_token</code>.</p>
<p>This field is REQUIRED.</p>
</td>
        </tr>
        <tr id="RegisterBufferCollectionArgs.buffer_collection_token">
<td><h3 id="RegisterBufferCollectionArgs.buffer_collection_token" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_collection_token</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span> <span class="fidl-attribute fidl-version">Deprecated: 25</span> <span class="fidl-attribute fidl-version">Added: 7</span></div>
</td>
        </tr>
        <tr id="RegisterBufferCollectionArgs.usage">
<td><h3 id="RegisterBufferCollectionArgs.usage" class="add-link hide-from-toc">3</h3></td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionUsage'>RegisterBufferCollectionUsage</a></code>
            </td>
            <td><p>The client can register a buffer collection for various uses, each
coming with their own unique constraints.</p>
<p>This field is OPTIONAL. If <code>usage</code> is omitted it will be treated as if
it has the DEFAULT option.</p>
<h1>Deprecation</h1>
<p>This arg is deprecated at API version 9 with addition of |usages|.</p>
<p>If both the <code>usages</code> and <code>usage</code> fields are set, <code>usages</code> takes precedence and <code>usage</code> is
ignored.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 9</span></div>
</td>
        </tr>
        <tr id="RegisterBufferCollectionArgs.usages">
<td><h3 id="RegisterBufferCollectionArgs.usages" class="add-link hide-from-toc">4</h3></td>
            <td><code>usages</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionUsages'>RegisterBufferCollectionUsages</a></code>
            </td>
            <td><p>The client can register a buffer collection for various uses and has the ability to
combine usages if multiple are needed.</p>
<p>This field is OPTIONAL. If <code>usages</code> is omitted it will be treated as if
it has only the DEFAULT option.</p>
</td>
        </tr>
        <tr id="RegisterBufferCollectionArgs.buffer_collection_token2">
<td><h3 id="RegisterBufferCollectionArgs.buffer_collection_token2" class="add-link hide-from-toc">5</h3></td>
            <td><code>buffer_collection_token2</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td><p>Flatland participates in the allocation of buffers by setting constraints on the
BufferCollection referenced by <code>buffer_collection_token2</code> (or <code>buffer_collection_token</code>
prior to its removal). It will not block on buffers being allocated until the client creates
content using the BufferCollection.</p>
<p>The buffer collection registered with <code>export_token</code> is available and kept alive as long
as the client holds a valid <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>. They will be garbage collected
when all <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>s are closed and all the associated Image resources
are released.</p>
<p><code>buffer_collection_token2</code> must be set (or prior to <code>buffer_collection_token</code> removal,
exactly one of <code>buffer_collection_token2</code> or <code>buffer_collection_token</code> must be set).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>
</td>
        </tr>
</table>

### ScreenCaptureConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenCaptureConfig data-text="ScreenCaptureConfig"}


*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=42)*
<p>The arguments passed into the <a class='link' href='#Configure'>Configure</a> call. Note that not all fields are necessary.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenCaptureConfig.import_token">
<td><h3 id="ScreenCaptureConfig.import_token" class="add-link hide-from-toc">1</h3></td>
            <td><code>import_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a></code>
            </td>
            <td><p>The import token referencing a BufferCollection registered with
Allocator. Required.</p>
</td>
        </tr>
        <tr id="ScreenCaptureConfig.size">
<td><h3 id="ScreenCaptureConfig.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The size of the image in pixels. Required.</p>
</td>
        </tr>
        <tr id="ScreenCaptureConfig.buffer_count">
<td><h3 id="ScreenCaptureConfig.buffer_count" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffer_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of buffers in the BufferCollection. Required.</p>
</td>
        </tr>
        <tr id="ScreenCaptureConfig.rotation">
<td><h3 id="ScreenCaptureConfig.rotation" class="add-link hide-from-toc">4</h3></td>
            <td><code>rotation</code></td>
            <td>
                <code><a class='link' href='#Rotation'>Rotation</a></code>
            </td>
            <td><p>The rotation to be applied to the stream of images. Optional; if absent no rotation is
applied.</p>
</td>
        </tr>
</table>

### ScreenshotTakeFileRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenshotTakeFileRequest data-text="ScreenshotTakeFileRequest"}


*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=77)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenshotTakeFileRequest.format">
<td><h3 id="ScreenshotTakeFileRequest.format" class="add-link hide-from-toc">1</h3></td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#ScreenshotFormat'>ScreenshotFormat</a></code>
            </td>
            <td><p>Format of the requested screenshot.</p>
</td>
        </tr>
</table>

### ScreenshotTakeFileResponse [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenshotTakeFileResponse data-text="ScreenshotTakeFileResponse"}


*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=80)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenshotTakeFileResponse.file">
<td><h3 id="ScreenshotTakeFileResponse.file" class="add-link hide-from-toc">1</h3></td>
            <td><code>file</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
            <td><p>|fuchsia.io.File| channel used to read the generated screenshot file data.
The server side of the channel is stored on the device until ZX_CHANNEL_PEER_CLOSED
is detected.</p>
<p>Basic usage: After the client recieves the client end of the file channel,
to avoid memory pile-ups, it should finish reading the data
before calling <a class='link' href='#TakeFile'>TakeFile</a> again. When finished reading,
the client should call <a class='link' href='#Close'>Close</a> on the |fuchsia.io.File| channel, this will release
the memory allocated on the server side.</p>
</td>
        </tr>
        <tr id="ScreenshotTakeFileResponse.size">
<td><h3 id="ScreenshotTakeFileResponse.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Size of the screenshot in pixels.</p>
</td>
        </tr>
</table>

### ScreenshotTakeRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenshotTakeRequest data-text="ScreenshotTakeRequest"}


*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=40)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenshotTakeRequest.format">
<td><h3 id="ScreenshotTakeRequest.format" class="add-link hide-from-toc">1</h3></td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#ScreenshotFormat'>ScreenshotFormat</a></code>
            </td>
            <td><p>Format of the requested screenshot.</p>
</td>
        </tr>
</table>

### ScreenshotTakeResponse [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenshotTakeResponse data-text="ScreenshotTakeResponse"}


*Defined in [fuchsia.ui.composition/screenshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screenshot.fidl;l=43)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenshotTakeResponse.vmo">
<td><h3 id="ScreenshotTakeResponse.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>CPU mappable read-only VMO that contains screenshot data. The server owns the VMO and
may reuse for the next <a class='link' href='#Take'>Take</a>. The VMO is guaranteed to be accessible after mapping.
In some allocations, VMO::read() might not be available, i.e. on emulator.</p>
<p>Basic usage: After the client receives a VMO handle, to ensure data stability, it should
finish reading the VMO before calling <a class='link' href='#Take'>Take</a> again. When finished reading, the client
should drop the VMO handle.</p>
<p>Advanced usage: To edit the data, or to persist it beyond the next <a class='link' href='#Take'>Take</a> call, the
client should copy the data to a private VMO.</p>
</td>
        </tr>
        <tr id="ScreenshotTakeResponse.size">
<td><h3 id="ScreenshotTakeResponse.size" class="add-link hide-from-toc">2</h3></td>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Size of the screenshot in pixels.</p>
</td>
        </tr>
</table>

### TrustedFlatlandConfig [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TrustedFlatlandConfig data-text="TrustedFlatlandConfig"}


*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=10)*
<p>All arguments are optional; default values will be provided if they are absent.
By default, the resulting Flatland will behave identically to connecting
to the [Flatland] service instead of connecting via the factory.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TrustedFlatlandConfig.schedule_asap">
<td><h3 id="TrustedFlatlandConfig.schedule_asap" class="add-link hide-from-toc">1</h3></td>
            <td><code>schedule_asap</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true and the [PresentArgs.requested_presentation_time] passed to [Flatland.Present] is
set to 0 or less than or equal to the nearest presentation time, a frame will be scheduled
to be presented as soon as all acquire fences are signaled, instead of waiting for other
clients to present within the same vsync. This allows the caller to decide when to wake up
for preparing a frame.</p>
<p>If [requested_presentation_time] is set to a value greater than the nearest presentation
time, this flag will have no effect and the wakeup time decision will be made by the
scheduler.</p>
<p>If absent, <code>schedule_asap</code> is false.</p>
</td>
        </tr>
        <tr id="TrustedFlatlandConfig.pass_acquire_fences">
<td><h3 id="TrustedFlatlandConfig.pass_acquire_fences" class="add-link hide-from-toc">2</h3></td>
            <td><code>pass_acquire_fences</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, Scenic should pass acquire fences to the drivers for composition HW, instead of
waiting for them on CPU. This can improve performance by reducing CPU overhead.</p>
<p>If absent, <code>pass_acquire_fences</code> is false.</p>
</td>
        </tr>
        <tr id="TrustedFlatlandConfig.skips_present_credits">
<td><h3 id="TrustedFlatlandConfig.skips_present_credits" class="add-link hide-from-toc">3</h3></td>
            <td><code>skips_present_credits</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, Scenic skips present-credit checking for <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.Present'>Flatland.Present</a>
calls, allowing the client to rely on its own flow control system.</p>
<p><a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.OnNextFrameBegin'>Flatland.OnNextFrameBegin</a> events are still sent (with
<code>future_presentation_infos</code> populated and <code>additional_present_credits</code> omitted) unless
<code>skips_on_next_frame_begin</code> is also true.</p>
<p>If absent, <code>skips_present_credits</code> is false.</p>
</td>
        </tr>
        <tr id="TrustedFlatlandConfig.skips_on_frame_presented">
<td><h3 id="TrustedFlatlandConfig.skips_on_frame_presented" class="add-link hide-from-toc">4</h3></td>
            <td><code>skips_on_frame_presented</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the client will not receive [Flatland.OnFramePresented] events.</p>
<p>If absent, <code>skips_on_frame_presented</code> is false.</p>
</td>
        </tr>
        <tr id="TrustedFlatlandConfig.use_flatland2_api">
<td><h3 id="TrustedFlatlandConfig.use_flatland2_api" class="add-link hide-from-toc">5</h3></td>
            <td><code>use_flatland2_api</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, clients may use the <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland2'>Flatland2</a> protocol, which is
composed into the "classic" <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland'>Flatland</a> protocol.</p>
<p>Note: some "classic" Flatland methods are disabled when Flatland2 is enabled; see the
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland2'>Flatland2</a> documentation for details.</p>
<p>If absent, <code>use_flatland2_api</code> is false.</p>
</td>
        </tr>
        <tr id="TrustedFlatlandConfig.skips_on_next_frame_begin">
<td><h3 id="TrustedFlatlandConfig.skips_on_next_frame_begin" class="add-link hide-from-toc">6</h3></td>
            <td><code>skips_on_next_frame_begin</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the client will not receive <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.OnNextFrameBegin'>Flatland.OnNextFrameBegin</a>
events.</p>
<p>Must only be true when <code>skips_present_credits</code> is also true; otherwise
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#TrustedFlatlandFactory.CreateFlatland'>TrustedFlatlandFactory.CreateFlatland</a> returns
<a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#TrustedFlatlandFactoryError.BAD_OPERATION'>TrustedFlatlandFactoryError.BAD_OPERATION</a>.</p>
<p>If absent, <code>skips_on_next_frame_begin</code> is false.</p>
</td>
        </tr>
</table>

### ViewBoundProtocols [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ViewBoundProtocols data-text="ViewBoundProtocols"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=393)*
<p>The protocol endpoints bound to a Flatland ViewCreationToken. These protocols operate on the
View that ViewCreationToken created in the Flatland session.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ViewBoundProtocols.view_ref_focused">
<td><h3 id="ViewBoundProtocols.view_ref_focused" class="add-link hide-from-toc">1</h3></td>
            <td><code>view_ref_focused</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRefFocused'>ViewRefFocused</a></code>
            </td>
            <td><p>Learn when a View gains focus.</p>
<p>Server-bound ViewRef. The <a class='link' href='#view_ref_focused'>view_ref_focused</a> client does not specify the ViewRef
explicitly; instead, the server implementation uses the ViewRef used in View creation for
reporting focus movement on/off this View.</p>
</td>
        </tr>
        <tr id="ViewBoundProtocols.view_focuser">
<td><h3 id="ViewBoundProtocols.view_focuser" class="add-link hide-from-toc">2</h3></td>
            <td><code>view_focuser</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#Focuser'>Focuser</a></code>
            </td>
            <td><p>Enable a View to request focus transfer to a child (target) View.</p>
<p>Server-bound ViewRef. The <a class='link' href='#view_focuser'>view_focuser</a> client does not specify the "requester" ViewRef
explicitly, only the "target" ViewRef. Instead, the server implementation uses the ViewRef
used in View creation as the "requester" ViewRef.</p>
</td>
        </tr>
        <tr id="ViewBoundProtocols.touch_source">
<td><h3 id="ViewBoundProtocols.touch_source" class="add-link hide-from-toc">3</h3></td>
            <td><code>touch_source</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#TouchSource'>TouchSource</a></code>
            </td>
            <td><p>Receive touch events that are associated with a View.
Mutually exclusive with <code>touch_source_v2</code>. Providing both will result in
a <code>FlatlandError.BAD_OPERATION</code> error and channel closure.</p>
</td>
        </tr>
        <tr id="ViewBoundProtocols.mouse_source">
<td><h3 id="ViewBoundProtocols.mouse_source" class="add-link hide-from-toc">4</h3></td>
            <td><code>mouse_source</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseSource'>MouseSource</a></code>
            </td>
            <td><p>Receive mouse events that are associated with a View.
Mutually exclusive with <code>mouse_source_v2</code>. Providing both will result in
a <code>FlatlandError.BAD_OPERATION</code> error and channel closure.</p>
</td>
        </tr>
        <tr id="ViewBoundProtocols.touch_source_v2">
<td><h3 id="ViewBoundProtocols.touch_source_v2" class="add-link hide-from-toc">5</h3></td>
            <td><code>touch_source_v2</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#TouchSourceV2'>TouchSourceV2</a></code>
            </td>
            <td><p>Receive touch events that are associated with a View.
Mutually exclusive with <code>touch_source</code>. Providing both will result in
a <code>FlatlandError.BAD_OPERATION</code> error and channel closure.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
        <tr id="ViewBoundProtocols.mouse_source_v2">
<td><h3 id="ViewBoundProtocols.mouse_source_v2" class="add-link hide-from-toc">6</h3></td>
            <td><code>mouse_source_v2</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseSourceV2'>MouseSourceV2</a></code>
            </td>
            <td><p>Receive mouse events that are associated with a View.
Mutually exclusive with <code>mouse_source</code>. Providing both will result in
a <code>FlatlandError.BAD_OPERATION</code> error and channel closure.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
</table>

### ViewportProperties  {#ViewportProperties data-text="ViewportProperties"}


*Defined in [fuchsia.ui.composition/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=239)*
<p>The properties of a Viewport as defined by the parent. This data, along with the set of attached
Transforms, will be used to compute the LayoutInfo for the View of the Viewport.
<code>ViewportProperties</code> must have <code>logical_size</code> set at least once. This is the initial size that
will drive the layout of the child.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ViewportProperties.logical_size">
<td><h3 id="ViewportProperties.logical_size" class="add-link hide-from-toc">1</h3></td>
            <td><code>logical_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The size of the Viewport in logical pixels. This maps directly to the logical_size field in
LayoutInfo. The valid logical_size must have positive X and Y components.</p>
</td>
        </tr>
        <tr id="ViewportProperties.inset">
<td><h3 id="ViewportProperties.inset" class="add-link hide-from-toc">2</h3></td>
            <td><code>inset</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Inset'>Inset</a></code>
            </td>
            <td><p>The offsets between the edges and the visible rectangle of the Viewport. This maps directly
to the <code>inset</code> field in LayoutInfo. The valid inset must have all components greater than or
equal to 0.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Allocator_RegisterBufferCollection_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Allocator_RegisterBufferCollection_Result data-text="Allocator_RegisterBufferCollection_Result"}
*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=117)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocator_RegisterBufferCollection_Result.response">
<td><h3 id="Allocator_RegisterBufferCollection_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Response'>Allocator_RegisterBufferCollection_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Allocator_RegisterBufferCollection_Result.err">
<td><h3 id="Allocator_RegisterBufferCollection_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionError'>RegisterBufferCollectionError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### FlatlandFactory_CreateFlatland_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FlatlandFactory_CreateFlatland_Result data-text="FlatlandFactory_CreateFlatland_Result"}
*Defined in [fuchsia.ui.composition/flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland_factory.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FlatlandFactory_CreateFlatland_Result.response">
<td><h3 id="FlatlandFactory_CreateFlatland_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FlatlandFactory_CreateFlatland_Response'>FlatlandFactory_CreateFlatland_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FlatlandFactory_CreateFlatland_Result.err">
<td><h3 id="FlatlandFactory_CreateFlatland_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FlatlandFactoryError'>FlatlandFactoryError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ScreenCapture_Configure_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScreenCapture_Configure_Result data-text="ScreenCapture_Configure_Result"}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenCapture_Configure_Result.response">
<td><h3 id="ScreenCapture_Configure_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ScreenCapture_Configure_Response'>ScreenCapture_Configure_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScreenCapture_Configure_Result.err">
<td><h3 id="ScreenCapture_Configure_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ScreenCaptureError'>ScreenCaptureError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ScreenCapture_GetNextFrame_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ScreenCapture_GetNextFrame_Result data-text="ScreenCapture_GetNextFrame_Result"}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=123)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenCapture_GetNextFrame_Result.response">
<td><h3 id="ScreenCapture_GetNextFrame_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FrameInfo'>FrameInfo</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScreenCapture_GetNextFrame_Result.err">
<td><h3 id="ScreenCapture_GetNextFrame_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ScreenCaptureError'>ScreenCaptureError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ScreenCapture_ReleaseFrame_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ScreenCapture_ReleaseFrame_Result data-text="ScreenCapture_ReleaseFrame_Result"}
*Defined in [fuchsia.ui.composition/screen_capture.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/screen_capture.fidl;l=129)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ScreenCapture_ReleaseFrame_Result.response">
<td><h3 id="ScreenCapture_ReleaseFrame_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ScreenCapture_ReleaseFrame_Response'>ScreenCapture_ReleaseFrame_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ScreenCapture_ReleaseFrame_Result.err">
<td><h3 id="ScreenCapture_ReleaseFrame_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ScreenCaptureError'>ScreenCaptureError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SignalFence [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#SignalFence data-text="SignalFence"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=285)*
<p>A fence that will be signaled by Scenic when some condition becomes true.
For more details, refer to the method the fence appears in.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalFence.basic">
<td><h3 id="SignalFence.basic" class="add-link hide-from-toc">1</h3></td>
            <td><code>basic</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td><p>A basic handle (e.g., EVENT or EVENTPAIR).</p>
</td>
        </tr>
        <tr id="SignalFence.timestamp">
<td><h3 id="SignalFence.timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code>handle&lt;counter&gt;</code>
            </td>
            <td><p>Before Scenic signals the fence, it will write the timestamp of
the corresponding event into the counter.</p>
</td>
        </tr>
</table>

### TransformContent [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TransformContent data-text="TransformContent"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=266)*
<p>Content that can be attached to a Transform when Flatland2 is enabled.</p>
<p>This union defines the types of content that can be attached to a Transform
using <a class='link' href='#Flatland.SetTransformContent'>Flatland.SetTransformContent</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TransformContent.layer_stack">
<td><h3 id="TransformContent.layer_stack" class="add-link hide-from-toc">1</h3></td>
            <td><code>layer_stack</code></td>
            <td>
                <code><a class='link' href='#LayerStackId'>LayerStackId</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TransformContent.viewport">
<td><h3 id="TransformContent.viewport" class="add-link hide-from-toc">2</h3></td>
            <td><code>viewport</code></td>
            <td>
                <code><a class='link' href='#ViewportId'>ViewportId</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TrustedFlatlandFactory_CreateFlatland_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TrustedFlatlandFactory_CreateFlatland_Result data-text="TrustedFlatlandFactory_CreateFlatland_Result"}
*Defined in [fuchsia.ui.composition/trusted_flatland_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/trusted_flatland_factory.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TrustedFlatlandFactory_CreateFlatland_Result.response">
<td><h3 id="TrustedFlatlandFactory_CreateFlatland_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TrustedFlatlandFactory_CreateFlatland_Response'>TrustedFlatlandFactory_CreateFlatland_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TrustedFlatlandFactory_CreateFlatland_Result.err">
<td><h3 id="TrustedFlatlandFactory_CreateFlatland_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TrustedFlatlandFactoryError'>TrustedFlatlandFactoryError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### WaitFence [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#WaitFence data-text="WaitFence"}
*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=274)*
<p>A fence that will be signaled when the associated resource is ready for Scenic to use.
For context-specific usage info, refer to the method the fence appears in.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="WaitFence.basic">
<td><h3 id="WaitFence.basic" class="add-link hide-from-toc">1</h3></td>
            <td><code>basic</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td><p>A basic handle (e.g., EVENT or EVENTPAIR).</p>
</td>
        </tr>
        <tr id="WaitFence.timestamp">
<td><h3 id="WaitFence.timestamp" class="add-link hide-from-toc">2</h3></td>
            <td><code>timestamp</code></td>
            <td>
                <code>handle&lt;counter&gt;</code>
            </td>
            <td><p>At the time the fence is signalled, the timestamp of the
corresponding event will have been written into the counter.</p>
</td>
        </tr>
</table>


## **BITS**

### FlipThenRotate [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FlipThenRotate data-text="FlipThenRotate"}
Type: <code>uint8</code>

*Defined in [fuchsia.ui.composition/flatland2.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=57)*
<p>Bitset which supports all permutations of flips and rotations.  Flips (if any) are performed
first, followed by rotation (if any).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FlipThenRotate.FLIP_H">
<td><h3 id="FlipThenRotate.FLIP_H" class="add-link hide-from-toc">FLIP_H</h3></td>
            <td>1</td>
            <td><p>Flip the image horizontally (across the Y-axis).</p>
</td>
        </tr>
        <tr id="FlipThenRotate.FLIP_V">
<td><h3 id="FlipThenRotate.FLIP_V" class="add-link hide-from-toc">FLIP_V</h3></td>
            <td>2</td>
            <td><p>Flip the image vertically (across the X-axis).</p>
</td>
        </tr>
        <tr id="FlipThenRotate.ROTATE_90">
<td><h3 id="FlipThenRotate.ROTATE_90" class="add-link hide-from-toc">ROTATE_90</h3></td>
            <td>4</td>
            <td><p>Rotate the image 90 degrees clockwise.</p>
</td>
        </tr>
</table>

### RegisterBufferCollectionUsages [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegisterBufferCollectionUsages data-text="RegisterBufferCollectionUsages"}
Type: <code>uint16</code>

*Defined in [fuchsia.ui.composition/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/allocator.fidl;l=42)*
<p>The possible usages for a registered buffer collection. Can be a combination of options.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegisterBufferCollectionUsages.DEFAULT">
<td><h3 id="RegisterBufferCollectionUsages.DEFAULT" class="add-link hide-from-toc">DEFAULT</h3></td>
            <td>1</td>
            <td><p>The specified buffer collection can be used for Flatland and GFX image creation.</p>
<p>See <a class='link' href='../fuchsia.ui.composition/'>fuchsia.ui.composition</a>/<a class='link' href='../fuchsia.ui.composition/#Flatland.CreateImage'>Flatland.CreateImage</a> for more.</p>
</td>
        </tr>
        <tr id="RegisterBufferCollectionUsages.SCREENSHOT">
<td><h3 id="RegisterBufferCollectionUsages.SCREENSHOT" class="add-link hide-from-toc">SCREENSHOT</h3></td>
            <td>2</td>
            <td><p>The specified buffer collection can be used for screenshotting purposes.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_ACQUIRE_RELEASE_FENCE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=275">MAX_ACQUIRE_RELEASE_FENCE_COUNT</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_CHILD_TRANSFORMS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=264">MAX_CHILD_TRANSFORMS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>int32</code></td>
            <td><p>A maximum of 64 child transforms is enough for the expected usage of these APIs. Callers may
beyond this limit using <a class='link' href='#AddChild'>AddChild</a>.</p>
</td>
        </tr>
        <tr id="MAX_HIT_REGION_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=432">MAX_HIT_REGION_COUNT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>int32</code></td>
            <td><p>A maximum of 64 hit regions is enough for the expected usage of these APIs.</p>
</td>
        </tr>
        <tr id="MAX_PRESENT_ARGS_FENCE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=273">MAX_PRESENT_ARGS_FENCE_COUNT</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_STACK_LAYERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland2.fidl;l=34">MAX_STACK_LAYERS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>int32</code></td>
            <td><p>A maximum of 32 layers per stack is enough for the expected usage of these APIs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FuturePresentationInfos">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.composition/flatland.fidl;l=373">FuturePresentationInfos</a></td>
            <td>
                <code>vector</code>[<code>8</code>]</td>
            <td><p>A user-defined identifier for future presentation info. A maximum of 8
future presentation counts is enough for the current usage of these APIs.</p>
</td>
        </tr>
</table>
