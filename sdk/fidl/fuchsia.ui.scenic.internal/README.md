[TOC]

# fuchsia.ui.scenic.internal


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=27)*


### RegisterBufferCollection {#fuchsia.ui.scenic.internal/Allocator.RegisterBufferCollection}

<p>A BufferCollection is a set of VMOs created by Sysmem and shared by a number of
participants, one of which is the Flatland Renderer. Some content, such as Images, use a
BufferCollection as their backing memory.</p>
<p>Clients can send <code>export_token</code> to register buffer collections with Allocator to be used
later in <a class='link' href='#Flatland'>Flatland</a> instances or other Scenic APIs. For
example, by passing a <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a> containing the matching peer of
<a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a>, they can create image resources via
<a class='link' href='#Flatland.CreateImage'>Flatland.CreateImage</a>. Clients should wait for the response
before using <code>export_token</code>.</p>
<p>Flatland participates in the allocation of buffers by setting constraints on the
BufferCollection referenced by <code>buffer_collection_token</code>. It will not block on buffers
being allocated until the client creates content using the BufferCollection.</p>
<p>The buffer collection registered with <code>export_token</code> is available and kept alive as long
as the client holds a valid <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>. They will be garbage collected
when all <a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a>s are closed and all the associated Image resources
are released.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>export_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionExportToken'>BufferCollectionExportToken</a></code>
            </td>
        </tr><tr>
            <td><code>buffer_collection_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Result'>Allocator_RegisterBufferCollection_Result</a></code>
            </td>
        </tr></table>

## ContentLink {#ContentLink}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=87)*

<p>A protocol that provides information about a particular Link to the parent client. Flatland
instances may contain any number of ContentLinks, each of which may or may not be attached to
the Root Transform. Each ContentLink has its own protocol instance.</p>

### GetStatus {#fuchsia.ui.scenic.internal/ContentLink.GetStatus}

<p>A hanging get for receiving the status of a Link. This provides information to the parent,
such as whether or not the child has successfully presented content through this Link.</p>
<p>This hanging get will only fire when the ContentLinkStatus is different than the previously
returned ContentLinkStatus.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#ContentLinkStatus'>ContentLinkStatus</a></code>
            </td>
        </tr></table>

## Flatland {#Flatland}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=195)*

<p>Each Flatland instance contains a Graph, which consists of a set of objects, and the
relationships between those objects. The client can specify a subset of those objects
(specifically, the directed acyclic graph starting at the root transform) to be presented as
content to some kind of output -- usually, a display.</p>
<p>Flatland Graphs are both hierarchical, and distributed. Graphs from different Flatland instances
may be linked together, allowing multiple processes to be involved in authoring content for a
particular output.</p>
<p>All functions in this protocol are feed-forward. The operations they represent are not fully
executed until Present() is called.</p>

### AddChild {#fuchsia.ui.scenic.internal/Flatland.AddChild}

<p>Adds a child Transform to a parent Transform. The new child Transform, and any Content
attached to it or its children, will be rendered on top of the parent's Content, as well as
any previously added children.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>parent_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr><tr>
            <td><code>child_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### ClearGraph {#fuchsia.ui.scenic.internal/Flatland.ClearGraph}

<p>This function will reset all state on this interface. This includes destroying all existing
Links without returning the associated Token to the caller.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### CreateImage {#fuchsia.ui.scenic.internal/Flatland.CreateImage}

<p>An Image is a bitmap backed by a specific VMO in a BufferCollection.</p>
<p>Image creation requires an allocated BufferCollection registered with Allocator. This
function will fail unless all clients of the specified BufferCollection have set their
constraints.</p>
<p>The Image must reference a valid VMO index and must have ImageProperties that fall within
the constraints specified by the backing BufferCollection (i.e. width and height within a
valid range, accepted pixel format, etc.)</p>
<p>Zero is not a valid Image id. All other values are valid, assuming they are not already in
use for another piece of Content (see ReleaseImage() for more details).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr><tr>
            <td><code>import_token</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionImportToken'>BufferCollectionImportToken</a></code>
            </td>
        </tr><tr>
            <td><code>vmo_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#ImageProperties'>ImageProperties</a></code>
            </td>
        </tr></table>



### CreateLink {#fuchsia.ui.scenic.internal/Flatland.CreateLink}

<p>A Link is a connection between the objects authored in this Graph, and the objects in
another process. The parent process has control over how the linked Content is integrated
into their Graph through this Link object, and the object's associated Link properties.</p>
<p><code>LinkProperties</code> must have logical_size set. This is the initial size that will drive the
layout of the child. The logical_size is also used as the default Content size, but
subsequent changes to the logical_size will have no effect on the Content size.</p>
<p>The logical_size must have positive X and Y components.</p>
<p>Zero is not a valid Link id. All other values are valid, assuming they are not already
in use for another piece of Content (see ReleaseLink() for more details).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>link_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#ContentLinkToken'>ContentLinkToken</a></code>
            </td>
        </tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LinkProperties'>LinkProperties</a></code>
            </td>
        </tr><tr>
            <td><code>content_link</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ContentLink'>ContentLink</a>&gt;</code>
            </td>
        </tr></table>



### CreateTransform {#fuchsia.ui.scenic.internal/Flatland.CreateTransform}

<p>Creates a new Transform node. Transforms are a hierarchical piece of a Flatland graph. They
can have children, and can reference Content. A sub-graph represented by a Transform and its
descendants can be rendered to a display.</p>
<p>Transforms are kept alive, even when released, as long as they are children of either an
unreleased Transform, or the Root Transform.</p>
<p>Each Transform can have a single piece of attached Content. Common types of Content include
bitmaps, asynchronous streams of images, and links to Transforms in other processes.</p>
<p>Transforms have attributes. Child Transforms inherit the combined attributes of their
parents. Content attached to a Transform is also affected by that Transform's attributes.</p>
<p>When a sub-graph of Transforms is rendered, Content will be rendered back-to-front, starting
with the Content on the root transform, and continuing recursively through all of its child
Transforms in the order the children were added. See AddChild() for more information.</p>
<p>Zero is not a valid transform id. All other values are valid, assuming they are not already
in use (see ReleaseTransform() for more details).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### LinkToParent {#fuchsia.ui.scenic.internal/Flatland.LinkToParent}

<p>A Link is a connection between the objects authored in this Graph, and the objects in
the Graph of another process. The parent process has control over how the linked content is
integrated into their Graph.</p>
<p>A link is formed by creating an event pair, passing one end to the parent (which calls
CreateLink()) and the other end to the child (which calls LinkToParent()).</p>
<p>Only nodes connected to the Root Transform in this Flatland instance will be rendered as
part of the parent's Graph.</p>
<p>Calling LinkToParent() a second time will disconnect the Root Transform from the existing
parent's Graph, and attach it to a new parent's Graph.</p>
<p>This function is feed-forward, meaning that the Root Transform will not be attached to the
parent Graph until Present() is called. However, Clients will receive information through
their GraphLinkListener (e.g., LayoutInfo) immediately after calling this function, even if
they have not called Present() or SetRoot(). This allows clients to wait for layout
information from their parent before calling Present(), if they wish.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#GraphLinkToken'>GraphLinkToken</a></code>
            </td>
        </tr><tr>
            <td><code>graph_link</code></td>
            <td>
                <code>request&lt;<a class='link' href='#GraphLink'>GraphLink</a>&gt;</code>
            </td>
        </tr></table>



### OnFramePresented {#fuchsia.ui.scenic.internal/Flatland.OnFramePresented}

<p>This event is fired whenever a set of one or more <a class='link' href='#Present'>Present</a>s are
presented simultaneously, and are therefore no longer in flight.
TODO(fxbug.dev/63305): remove <code>num_presents_allowed</code> from this event.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>frame_presented_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.scenic.scheduling/'>fuchsia.scenic.scheduling</a>/<a class='link' href='../fuchsia.scenic.scheduling/#FramePresentedInfo'>FramePresentedInfo</a></code>
            </td>
        </tr></table>

### OnPresentProcessed {#fuchsia.ui.scenic.internal/Flatland.OnPresentProcessed}

<p>This event is fired when clients should expect minimal resource
contention. Clients may use the timing of this event to begin their
rendering work, using the information returned to inform their
scheduling decsisions.</p>
<ul>
<li>response <code>present_tokens</code> the number of present tokens returned to the
client so that the client can call <a class='link' href='#Present'>Present</a> further times.</li>
<li>response <code>future_presentation_infos</code> information about future
presentation and latch times.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>present_tokens</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>future_presentation_infos</code></td>
            <td>
                <code><a class='link' href='#FuturePresentationInfos'>FuturePresentationInfos</a></code>
            </td>
        </tr></table>

### Present {#fuchsia.ui.scenic.internal/Flatland.Present}

<p>Complete execution of all feed-forward operations.</p>
<p>If executing an operation produces an error (e.g., CreateTransform(0)),
<a class='link' href='#Present'>Present</a>() will; return an error. Operations that produce errors are
ignored. Future operations are still executed.</p>
<p>The client may only call <a class='link' href='#Present'>Present</a> when they have a non-zero number
of &quot;present tokens&quot;, which are tracked by the server. The server may
increment the counter when it fires the <a class='link' href='#OnPresentProcessed'>OnPresentProcessed</a> event, which
informs the client when it receives additional tokens. Each <a class='link' href='#Present'>Present</a>
call uses one &quot;present token&quot; and decrements the server count by one. If
the client calls <a class='link' href='#Present'>Present</a> when no tokens remain, it will return
<code>NO_PRESENTS_REMAINING</code>.</p>
<p>The client should assume that prior to receiving any <a class='link' href='#OnPresentProcessed'>OnPresentProcessed</a>
events, they have one present token.</p>
<p>Every <a class='link' href='#Present'>Present</a> call results in one <a class='link' href='#OnPresentProcessed'>OnPresentProcessed</a> event, and one
<a class='link' href='#OnFramePresented'>OnFramePresented</a> event, typically in that order.</p>
<p>When the commands flushed by <a class='link' href='#Present'>Present</a> make it to display, an
<a class='link' href='#OnFramePresented'>OnFramePresented</a> event is fired. This event includes information
pertaining to all <a class='link' href='#Present'>Present</a>s that had content that were part of that
frame.</p>
<p>See <a class='link' href='#PresentArgs'>PresentArgs</a> documentation above for
more detailed information on what arguments are passed in and their
role.</p>
<p>TODO(fxbug.dev/36166): <a class='link' href='#Present'>Present</a> should stop execution, and kill the
channel, when irrecoverable errors are detected.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#PresentArgs'>PresentArgs</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Flatland_Present_Result'>Flatland_Present_Result</a></code>
            </td>
        </tr></table>

### ReleaseImage {#fuchsia.ui.scenic.internal/Flatland.ReleaseImage}

<p>Released Images will be garbage collected by the system once they are no longer necessary
for rendering. For Images, this means the Image is no longer attached to any Transform and
any pending rendering that references the Image is complete.</p>
<p>Use SetImageOnTransform(transform_id, 0) to clean up references to released Images.</p>
<p>Once released, the id immediately goes out of scope for future function calls and can be
reused when creating new Images.</p>
<p>It is an error to call functions with a released id (unless that id has been reused to
construct a new Image).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr></table>



### ReleaseLink {#fuchsia.ui.scenic.internal/Flatland.ReleaseLink}

<p>Releasing a Link removes the attached sub-Graph from the scene, even if the Link is still
connected to a Transform. Unlike other resources, Links are garbage collected by the system
during the next Present() because a released Link is guaranteed to provide no renderable
content.</p>
<p>Use SetLinkOnTransform(transform_id, 0) to clean up references to deleted Links.</p>
<p>Despite having a return type, this function is still feed-forward like LinkToParent() and
requires a call to Present() to be executed. The ContentLinkToken will be returned after the
presented operations have been executed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>link_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tokid</code></td>
            <td>
                <code><a class='link' href='#ContentLinkToken'>ContentLinkToken</a></code>
            </td>
        </tr></table>

### ReleaseTransform {#fuchsia.ui.scenic.internal/Flatland.ReleaseTransform}

<p>Released Transforms will be garbage collected by the system once they are no longer
necessary for rendering. For Transforms, this means there is no path from any unreleased
Transform to the newly-released Transform.</p>
<p>Once released, the id immediately goes out of scope for future function calls and can be
reused when creating new Transforms.</p>
<p>It is an error to call functions with a released id (unless that id has been reused to
construct a new Transform).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### RemoveChild {#fuchsia.ui.scenic.internal/Flatland.RemoveChild}

<p>Removes a child Transform from a parent Transform.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>parent_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr><tr>
            <td><code>child_transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### SetContentOnTransform {#fuchsia.ui.scenic.internal/Flatland.SetContentOnTransform}

<p>Setting a piece of Content on a Transform makes that Content visible in the render tree as
long as the Transform is visible from the root Transform. The Content will be rendered
before, and therefore &quot;behind&quot;, any Content attached to the descendants of the Transform.</p>
<p>Because each Transform can have, at most, a single piece of Content on it, calling this
function on a Transform that already has Content will replace that Content.</p>
<p>Calling this function with a Content id of 0 will remove any Content currently on the
Transform.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>content_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr><tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### SetLinkProperties {#fuchsia.ui.scenic.internal/Flatland.SetLinkProperties}

<p>Transforms are usually sufficient to change how Content is presented. Links, however, have
special properties that are not part of the Transform hierarchy. Those properties can be set
using this function.</p>
<p>The logical_size must have positive X and Y components.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>link_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#LinkProperties'>LinkProperties</a></code>
            </td>
        </tr></table>



### SetLinkSize {#fuchsia.ui.scenic.internal/Flatland.SetLinkSize}

<p>The Content size for a Link is the size of the rectangle in the parent's space that the
Link occupies. This effectively applies a scale to the Link Content equal to the ratio from
its Content size to its logical_size.</p>
<p>The Link Content size must have positive X and Y components.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>link_id</code></td>
            <td>
                <code><a class='link' href='#ContentId'>ContentId</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
        </tr></table>



### SetOrientation {#fuchsia.ui.scenic.internal/Flatland.SetOrientation}

<p>Sets the orientation on a Transform. The order of geometric attribute application is
addressed in the documentation for SetTranslation().</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr><tr>
            <td><code>orientation</code></td>
            <td>
                <code><a class='link' href='#Orientation'>Orientation</a></code>
            </td>
        </tr></table>



### SetRootTransform {#fuchsia.ui.scenic.internal/Flatland.SetRootTransform}

<p>Sets the Root Transform for the graph.</p>
<p>The sub-graph defined by the Root Transform and its children will be rendered as Content
in the linked parent Graph (see LinkToParent()). Any parents of the Root Transform in this
Graph will be ignored.</p>
<p>The Root Transform, and all children of the Root Transform, are kept alive if they are
released (see ReleaseTransform() for more details).</p>
<p>There is only ever one Root. Since 0 is not a valid transform id (see CreateTransform()),
calling SetRootTransform(0) clears the current Root, destroying any previously released
objects that are not referenced by the new root.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr></table>



### SetScale {#fuchsia.ui.scenic.internal/Flatland.SetScale}

<p>Sets the scale on a Transform. The order of geometric attribute application is addressed
in the documentation for SetTranslation().</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr><tr>
            <td><code>scale</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
        </tr></table>



### SetTranslation {#fuchsia.ui.scenic.internal/Flatland.SetTranslation}

<p>All Transform objects support all attributes.</p>
<p>Geometric attributes are applied in the following order:</p>
<ol>
<li>Translation (relative to the parent's coordinate space)</li>
<li>Orientation (around the new origin as defined by the translation)</li>
<li>Scale (relative to the new rotated origin)</li>
<li>Crop (in the scaled coordinate space)</li>
</ol>
<p>Sets the translation on a Transform. The order of geometric attribute application is
addressed above.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transform_id</code></td>
            <td>
                <code><a class='link' href='#TransformId'>TransformId</a></code>
            </td>
        </tr><tr>
            <td><code>translation</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
        </tr></table>



### UnlinkFromParent {#fuchsia.ui.scenic.internal/Flatland.UnlinkFromParent}

<p>Disconnects this Graph from its parent Graph and returns the GraphLinkToken used to
establish the link. This token can then be used to establish a new link with the Parent
graph.</p>
<p>To clear the existing content from the screen without unlinking the current Graph, use
SetRootTransform(0) instead.</p>
<p>Despite having a return type, this function is still feed-forward Like LinkToParent() and
requires a call to Present() to be executed. The GraphLinkToken will be returned after the
presented operations have been executed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#GraphLinkToken'>GraphLinkToken</a></code>
            </td>
        </tr></table>

## GraphLink {#GraphLink}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=57)*

<p>A protocol that provides information about a particular Link to the child client. Each Flatland
instance may only specify a single root transform, so other objects in the graph can only be
children of a single GraphLink. However, more than one GraphLink protocol may be active at a
time for a particular Flatland instance. Specifically, when a Flatland instance is transitioning
from using one Link to another, each Link will have a separate protocol instance, and more than
one protocol may receive certain updates.</p>

### GetLayout {#fuchsia.ui.scenic.internal/GraphLink.GetLayout}

<p>A hanging get for receiving layout information. Clients may receive layout information
before the GraphLink operation has been presented. This allows children to layout their
content before their first call to Present(). In transition cases where two GraphLink
channels exist at the same time, both protocol instances will be receiving different layout
information.</p>
<p>This hanging get will only fire when the LayoutInfo is different than the previously
returned LayoutInfo. Note that, since LayoutInfo is a table, only some fields may have
changed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#LayoutInfo'>LayoutInfo</a></code>
            </td>
        </tr></table>

### GetStatus {#fuchsia.ui.scenic.internal/GraphLink.GetStatus}

<p>A hanging get for receiving the status of the Link. This provides global connectivity
information to the child.</p>
<p>This hanging get will only fire when the GraphLinkStatus is different than the previously
returned GraphLinkStatus.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#GraphLinkStatus'>GraphLinkStatus</a></code>
            </td>
        </tr></table>

## Snapshot {#Snapshot}
*Defined in [fuchsia.ui.scenic.internal/snapshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/snapshot.fidl;l=20)*

<p>Defines an internal interface to take snapshots of the entire scene graph. This
is only to be used by trusted clients.</p>

### TakeSnapshot {#fuchsia.ui.scenic.internal/Snapshot.TakeSnapshot}

<p>Takes a snapshot of the entire scene-graph, starting with the first
compositor found. A separate buffer is returned for each compositor,
with an empty array being returned if no compositors were found at all.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>snapshots</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnapshotResult'>SnapshotResult</a>&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### Allocator_RegisterBufferCollection_Response {#Allocator_RegisterBufferCollection_Response}
*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BufferCollectionExportToken {#BufferCollectionExportToken}
*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=16)*

<p>A typed wrapper for an eventpair, representing the registry endpoint of a buffer collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionExportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BufferCollectionImportToken {#BufferCollectionImportToken}
*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=22)*

<p>A typed wrapper for an eventpair, representing the Image import endpoint of a buffer
collection.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BufferCollectionImportToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ContentLinkToken {#ContentLinkToken}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=102)*

<p>A typed wrapper for an eventpair, representing the parent endpoint of a Link.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ContentLinkToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Flatland_Present_Response {#Flatland_Present_Response}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=227)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### GraphLinkToken {#GraphLinkToken}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=97)*

<p>A typed wrapper for an eventpair, representing the child endpoint of a Link.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GraphLinkToken.value">
            <td><code>value</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SnapshotResult {#SnapshotResult}
*Defined in [fuchsia.ui.scenic.internal/snapshot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/snapshot.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SnapshotResult.success">
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SnapshotResult.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vec2 {#Vec2}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Vec2.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Vec2.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ContentLinkStatus {#ContentLinkStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ContentLinkStatus.CONTENT_HAS_PRESENTED">
            <td><code>CONTENT_HAS_PRESENTED</code></td>
            <td><code>0</code></td>
            <td><p>The underlying Graph has connected its Link, called Present(), and the acquisition fences
of the Present() call have all be reached, indicating that it has some content ready to be
displayed.</p>
</td>
        </tr></table>

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.BAD_OPERATION">
            <td><code>BAD_OPERATION</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Error.NO_PRESENTS_REMAINING">
            <td><code>NO_PRESENTS_REMAINING</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### GraphLinkStatus {#GraphLinkStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=46)*

<p>GraphLinks will be informed when they are actively attached to a output display (either
directly, or through a chain of parent links) and when they are not. Until they are connected to
a display, some pieces of information (such as pixel scale) may be unavailable.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GraphLinkStatus.CONNECTED_TO_DISPLAY">
            <td><code>CONNECTED_TO_DISPLAY</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="GraphLinkStatus.DISCONNECTED_FROM_DISPLAY">
            <td><code>DISCONNECTED_FROM_DISPLAY</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### Orientation {#Orientation}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Orientation.CCW_0_DEGREES">
            <td><code>CCW_0_DEGREES</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Orientation.CCW_90_DEGREES">
            <td><code>CCW_90_DEGREES</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Orientation.CCW_180_DEGREES">
            <td><code>CCW_180_DEGREES</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Orientation.CCW_270_DEGREES">
            <td><code>CCW_270_DEGREES</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### RegisterBufferCollectionError {#RegisterBufferCollectionError}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterBufferCollectionError.BAD_OPERATION">
            <td><code>BAD_OPERATION</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ImageProperties {#ImageProperties}


*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=116)*

<p>The properties of an Image as defined by the client. These properties determine how an Image
uses the backing BufferCollection. See CreateImage() for more information.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ImageProperties.width">
            <td>1</td>
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The width of the Image in pixels.</p>
</td>
        </tr><tr id="ImageProperties.height">
            <td>2</td>
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The height of the Image in pixels.</p>
</td>
        </tr></table>

### LayoutInfo {#LayoutInfo}


*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=33)*

<p>The return type of GraphLink::GetLayout(). This table contains most of the information necessary
for a client to decide how to layout their content in a Flatland instance. This data may be
provided to the client before the command that creates the Link is presented, so that the client
may lay out content properly before their first call to Present().</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LayoutInfo.logical_size">
            <td>1</td>
            <td><code>logical_size</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
            <td><p>The layout size of a Graph in logical pixels, defined by the parent's call to
SetLinkProperties(). Clients should re-layout their content when this value changes.</p>
</td>
        </tr><tr id="LayoutInfo.pixel_scale">
            <td>2</td>
            <td><code>pixel_scale</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
            <td><p>The ratio from physical display pixels to logical pixels, defined by the sizes and scale
transforms of the parent. Clients should not necessarily re-layout their content when this
value changes.</p>
</td>
        </tr></table>

### LinkProperties {#LinkProperties}


*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=108)*

<p>The properties of a Link as defined by the parent. This data, along with the set of attached
Transforms, will be used to compute the LayoutInfo for the child of the Link.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LinkProperties.logical_size">
            <td>1</td>
            <td><code>logical_size</code></td>
            <td>
                <code><a class='link' href='#Vec2'>Vec2</a></code>
            </td>
            <td><p>The size of the Link in logical pixels. This maps directly to the logical_size field in
LayoutInfo.</p>
</td>
        </tr></table>

### PresentArgs {#PresentArgs}


*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=136)*

<p>Arguments passed into Present(). All arguments are optional, and if an
argument is omitted Flatland will use a reasonable default, specified below.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PresentArgs.requested_presentation_time">
            <td>1</td>
            <td><code>requested_presentation_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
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
enqueued operations associated with all squashable calls to Present() whose
<code>requested_presentation_time</code> is on or before the frame's target presentation time.</p>
</td>
        </tr><tr id="PresentArgs.acquire_fences">
            <td>2</td>
            <td><code>acquire_fences</code></td>
            <td>
                <code>vector&lt;event&gt;[16]</code>
            </td>
            <td><p>Flatland will wait until all of a session's <code>acquire_fences</code> are ready before it will
execute the presented commands.</p>
<p>The default <code>acquire_fences</code> value is the empty vector.</p>
</td>
        </tr><tr id="PresentArgs.release_fences">
            <td>3</td>
            <td><code>release_fences</code></td>
            <td>
                <code>vector&lt;event&gt;[16]</code>
            </td>
            <td><p>Flatland will signal all <code>release_fences</code> when the resources and shared buffers from this
Present() are no longer in use. Callers should not modify shared resources, such as
BufferCollections, until after these fences are signaled.</p>
<p>If an error occurrs, release fences are not necessarily fired as Flatland can close the
client's instance at any point.</p>
<p>The default <code>release_fences</code> value is the empty vector.</p>
</td>
        </tr><tr id="PresentArgs.squashable">
            <td>4</td>
            <td><code>squashable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If <code>squashable</code> is true, then an update can be combined with those that
come after it. If <code>squashable</code> is false, then the update is guaranteed
to be shown for at least one vsync interval.</p>
<p>The default <code>squashable</code> value is true.</p>
</td>
        </tr></table>



## **UNIONS**

### Allocator_RegisterBufferCollection_Result {#Allocator_RegisterBufferCollection_Result}
*Defined in [fuchsia.ui.scenic.internal/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/allocator.fidl;l=49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Allocator_RegisterBufferCollection_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_RegisterBufferCollection_Response'>Allocator_RegisterBufferCollection_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Allocator_RegisterBufferCollection_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegisterBufferCollectionError'>RegisterBufferCollectionError</a></code>
            </td>
            <td></td>
        </tr></table>

### Flatland_Present_Result {#Flatland_Present_Result}
*Defined in [fuchsia.ui.scenic.internal/flatland.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=227)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Flatland_Present_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Flatland_Present_Response'>Flatland_Present_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Flatland_Present_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACQUIRE_RELEASE_FENCE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=132">MAX_ACQUIRE_RELEASE_FENCE_COUNT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ContentId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=129">ContentId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A user-defined identifier for a particular piece of Content. See Content creation functions
(e.g. CreateLink(), CreateImage()) for more information.</p>
</td>
        </tr><tr id="FuturePresentationInfos">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=181">FuturePresentationInfos</a></td>
            <td>
                <code>vector</code>[<code>8</code>]</td>
            <td><p>A user-defined identifier for future presentation info. A maximum of 8
future presentation counts is enough for the current usage of these APIs.</p>
</td>
        </tr><tr id="TransformId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.scenic.internal/flatland.fidl;l=125">TransformId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A user-defined identifier for a particular transform. See CreateTransform() and
ReleaseTransform() for more information.</p>
</td>
        </tr></table>

