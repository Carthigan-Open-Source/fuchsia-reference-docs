<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.observation



## **PROTOCOLS**

## Geometry {#Geometry}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=45)*

<p>A method of obtaining view tree snapshots for a particular view, the &quot;context
view&quot;, and its child views, if any. The returned data is a sequence of
snapshots during the period of observation, which starts at the prior
Watch() call's <a class='link' href='#epoch_end'>epoch_end</a> (or zx.time 0), and ending at the current
<a class='link' href='#epoch_end'>epoch_end</a>. The timebase is ZX_CLOCK_MONOTONIC.</p>
<p>Usage note. With this protocol, a client can watch for changes to the view
tree over which it has authority. For example, if a client owns view A, then
A serves as the context view for A's subtree (i.e., a &quot;root view&quot;), where A
is a parent of view B, and B is a parent of view C. The client can then
observe key lifecycle events in all of A, B, and C, such as newly connected
views, changes to view position and size, etc. In doing so, a client can
gate its actions on changes to the view tree, in a reliable and ergonomic
manner. For example, a client can wait for a descendant view C to become
connected before requesting a focus transfer to C.</p>
<p>Configuration: The context view is determined outside of this protocol.</p>
<p>Frequency: A snapshot is issued at most once per frame, but for relatively
static content, can be issued at a slower rate.</p>
<p>Issuance: If the context view is disconnected from a display, no
frames are issued on behalf of the context view, and a Watch() call will
sit quietly.</p>
<p>Lifecycle: The server endpoint is closed when the context view dies.</p>


### Watch {#Geometry.Watch}

<p>A method of obtaining view tree snapshots for a particular view.</p>
<p>This call is formulated as a &quot;hanging get&quot; pattern: the client asks for
a set of recent snapshots, and receives them via the callback. This
pull-based approach ensures that clients consume events at their own
pace; events don't clog up the channel in an unbounded manner.</p>
<p>Flow control. The caller is allowed at most one in-flight |Watch| call
at a time; it is a logical error to have concurrent calls to |Watch|.
Non-compliance results in channel closure.</p>
<p>Client pacing. The server will dispatch snapshots to the caller on a
lossless, best-effort basis, but the caller must allocate enough time to
keep up with new snapshots. If Error.BUFFER_OVERFLOW is returned, the
client may try again.</p>


#### Request {#Geometry.Watch_Request}
&lt;EMPTY&gt;


#### Response {#Geometry.Watch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Geometry_Watch_Result'>Geometry_Watch_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AlignedExtent  {#AlignedExtent data-text="AlignedExtent"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=96)*

<p>A view's bounding box, described in the view's own coordinate system.
Concretely, |AlignedExtent| describes the minimal and maximal points of a
view's bounding box, which is rectangular and axis-aligned.</p>
<p>Note: For describing a view's bounding box in another view's coordinate
system, see |RotatableExtent|.</p>
<p>The origin is min.
The size is: (abs(max.x - min.x), abs(max.y - min.y)).</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AlignedExtent.min">
            <td><code>min</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#PointF'>PointF</a></code>
            </td>
            <td><p>The minimal position of the view's bounding box.</p>

</td>
            <td>No default</td>
        </tr><tr id="AlignedExtent.max">
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#PointF'>PointF</a></code>
            </td>
            <td><p>The maximal position of the view's bounding box.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Child  {#Child data-text="Child"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=167)*

<p>The direct descendants of a view.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Child.view_ref_koid">
            <td><code>view_ref_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>The child view's identifier.</p>

</td>
            <td>No default</td>
        </tr><tr id="Child.extent_in_parent">
            <td><code>extent_in_parent</code></td>
            <td>
                <code><a class='link' href='#RotatableExtent'>RotatableExtent</a></code>
            </td>
            <td><p>The space occupied within the parent view's coordinate system.
It does NOT describe the child view's logical size.</p>

</td>
            <td>No default</td>
        </tr><tr id="Child.index_in_parent">
            <td><code>index_in_parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The position of this |Child| in the parent |ViewDescriptor|'s |children|
field.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Geometry_Watch_Response  {#Geometry_Watch_Response data-text="Geometry_Watch_Response"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=61)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Geometry_Watch_Response.epoch_end">
            <td><code>epoch_end</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Geometry_Watch_Response.updates">
            <td><code>updates</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ViewTreeSnapshot'>ViewTreeSnapshot</a>&gt;[512]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Layout  {#Layout data-text="Layout"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=152)*

<p>Geometric data of a view.</p>
<p>Note that these are server-side values, and some graphics APIs do not have
consistency guarantees with UI clients around when these values &quot;take
effect&quot;. I.e., the UI client may need to be directly queried to learn what
values they are currently using. However, UI clients are expected to use
these values &quot;immediately&quot;, within a few frames.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Layout.extent">
            <td><code>extent</code></td>
            <td>
                <code><a class='link' href='#AlignedExtent'>AlignedExtent</a></code>
            </td>
            <td><p>The minimal and maximal points of a view's bounding box, in the
coordinate system of that view.</p>

</td>
            <td>No default</td>
        </tr><tr id="Layout.pixel_scale">
            <td><code>pixel_scale</code></td>
            <td>
                <code><a class='link' href='#PixelScale'>PixelScale</a></code>
            </td>
            <td><p>The conversion ratio from physical pixels (of a display) to logical pixels
(of the coordinate system of the view).</p>

</td>
            <td>No default</td>
        </tr><tr id="Layout.inset">
            <td><code>inset</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#InsetF'>InsetF</a></code>
            </td>
            <td><p>The offset data for the view's bounding box, in the coordinate system of
that view.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### RotatableExtent  {#RotatableExtent data-text="RotatableExtent"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=124)*

<p>A view bounding box, described in another view's coordinate system.
Concretely, |RotatableExtent| describes the origin, size, and rotation angle
about the origin, for a view's bounding box.</p>
<p>Note: For describing a view's bounding box in the view's own coordinate
system, see |AlignedExtent|.</p>
<p>We use &quot;V&quot; to refer to the view being described, and &quot;W&quot; to refer to the
view where V is being described.</p>
<p>Note that while |angle| can be arbitrary, typical usage is axis aligned.
To find the bounding box of V in W in clockwise order, starting with
|origin|, where |angle| is 0, 90, 180, or 270, and using o=origin, w=width,
h=height, a=angle:
a=  0: (o.x, o.y), (o.x + w, o.y), (o.x + w, o.y + h), (o.x, o.y + h)
a= 90: (o.x, o.y), (o.x, o.y - w), (o.x + h, o.y - w), (o.x + h, o.y)
a=180: (o.x, o.y), (o.x - w, o.y), (o.x - w, o.y - h), (o.x, o.y - h)
a=270: (o.x, o.y), (o.x, o.y + w), (o.x - h, o.y + w), (o.x - h, o.y)
A formula based on sin a and cos a is readily obtained, but floating point
computation may give only approximate results.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RotatableExtent.origin">
            <td><code>origin</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#PointF'>PointF</a></code>
            </td>
            <td><p>The origin point of V's bounding box, in W's coordinate system.</p>

</td>
            <td>No default</td>
        </tr><tr id="RotatableExtent.width">
            <td><code>width</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The width of V's bounding box (along the direction where V's x axis
increases), in W's coordinate system.</p>

</td>
            <td>No default</td>
        </tr><tr id="RotatableExtent.height">
            <td><code>height</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The height of V's bounding box (along the direction where V's y axis
increases), in W's coordinate system.</p>

</td>
            <td>No default</td>
        </tr><tr id="RotatableExtent.angle">
            <td><code>angle</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The clockwise rotation about the origin, in degrees.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=14)*

<p>A description of abnormal conditions.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.BUFFER_OVERFLOW">
            <td><code>BUFFER_OVERFLOW</code></td>
            <td><code>1</code></td>
            <td><p>The number of snapshots exceeded BUFFER_SIZE; pending data is discarded.</p>

</td>
        </tr></table>



## **TABLES**

### ViewDescriptor  {#ViewDescriptor data-text="ViewDescriptor"}


*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=181)*

<p>Data for a particular view: identifier, position, and children.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ViewDescriptor.view_ref_koid">
            <td>1</td>
            <td><code>view_ref_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td><p>This view's fuchsia.ui.views.ViewRef koid.</p>

</td>
        </tr><tr id="ViewDescriptor.extent_in_context">
            <td>2</td>
            <td><code>extent_in_context</code></td>
            <td>
                <code><a class='link' href='#RotatableExtent'>RotatableExtent</a></code>
            </td>
            <td><p>This view's extent, in the context view's coordinate system.</p>
<p>This describes the &quot;ground truth&quot; position of this view within the context
view, regardless of view tree depth, or specific layout state of
intermediate views.</p>
<p>Limitations. It does NOT describe whether the view is &quot;visible&quot; (e.g.,
whether the view has opacity applied, or is not occluded by another view),
and it does NOT describe whether the view is &quot;hittable&quot; (e.g., whether the
view is positioned fully inside of every ancestor view's bounding box).</p>

</td>
        </tr><tr id="ViewDescriptor.layout">
            <td>3</td>
            <td><code>layout</code></td>
            <td>
                <code><a class='link' href='#Layout'>Layout</a></code>
            </td>
            <td><p>This view's origin, size, pixel scale, and inset data, in the view's own
coordinate system.</p>
<p>Limitations. Data consistency between server and client depend on the
specific graphics API. Some APIs provide weak consistency, where the
server-side data (this data) and the client-side data (in the view's UI
client) are allowed to diverge for some time.</p>

</td>
        </tr><tr id="ViewDescriptor.children">
            <td>4</td>
            <td><code>children</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Child'>Child</a>&gt;[1024]</code>
            </td>
            <td><p>The identity, position, and size of each child view. Position and size are
described by the extent of the child view within the parent view's
coordinate system.</p>
<p>The view tree topology is reliable. A child placed here is equivalent to
the parent view receiving a &quot;child view connected&quot; signal.</p>
<p>Limitations. A child's extent is described in the parent view's coordinate
system, which is subject to weak consistency (depending on the graphics
API). That is, when a parent view has a change in size or metrics, the
context view may observe a &quot;jump&quot; as the parent view incorporates those
data. In such cases, a new ViewTreeSnapshot is issued to describe the
change in position, relative to the context view.</p>

</td>
        </tr></table>

### ViewTreeSnapshot  {#ViewTreeSnapshot data-text="ViewTreeSnapshot"}


*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=68)*

<p>A description of the context view and its descendant views, if any.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ViewTreeSnapshot.time">
            <td>1</td>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>When the snapshot was taken.</p>

</td>
        </tr><tr id="ViewTreeSnapshot.views">
            <td>2</td>
            <td><code>views</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ViewDescriptor'>ViewDescriptor</a>&gt;[1024]</code>
            </td>
            <td><p>The context view (at element 0) and a complete list of its descendant views.</p>
<p>If MAX_VIEW_COUNT is exceeded, this field is left empty. Instead, a best
effort description of the view tree, starting from the context view, is
laid out in <code>incomplete</code>.</p>

</td>
        </tr><tr id="ViewTreeSnapshot.incomplete">
            <td>3</td>
            <td><code>incomplete</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ViewDescriptor'>ViewDescriptor</a>&gt;[1024]</code>
            </td>
            <td><p>The context view (at element 0) and an incomplete list of its descendant
views.  Undiscerning clients may log an error, ignore this field, and
continue receiving snapshots until the view tree can be described
completely. Discerning clients may try to make sense of the world with
incomplete data.</p>

</td>
        </tr></table>



## **UNIONS**

### Geometry_Watch_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Geometry_Watch_Result data-text="Geometry_Watch_Result"}
*Defined in [fuchsia.ui.observation/geometry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Geometry_Watch_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Geometry_Watch_Response'>Geometry_Watch_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Geometry_Watch_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BUFFER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=10">BUFFER_SIZE</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VIEW_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=11">MAX_VIEW_COUNT</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PixelScale">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.observation/geometry.fidl;l=143">PixelScale</a></td>
            <td>
                <code>array</code>[<code>2</code>]</td>
            <td><p>The ratio from physical pixels (of a display) to logical pixels (of the
coordinate system of a view).</p>
<ul>
<li>The values are placed in (x, y) order.</li>
</ul>

</td>
        </tr></table>

