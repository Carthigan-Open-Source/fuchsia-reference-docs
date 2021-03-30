[TOC]

# fuchsia.ui.pointer.augment

<p>These augmentation protocols represent powerful introspection capabilities
into the view hierarchy, and must be individually routed to specific target
components. Most clients should not have access to these protocols. Some
commonalities:</p>
<ul>
<li>Theory of operation. These augmentation protocols accept a standard
protocol endpoint and return an augmented protocol endpoint. In case of
error, the original endpoint is returned.</li>
<li>View hierarchy scope. The reach of the augmented protocols are inherently
bound to the original protocols they augment. That is, if the original
protocol has power over only one view, the augmented protocol gives access
to only that view.</li>
<li>Security warning. These protocols enable a form of clickjacking! While the
view hierarchy prevents clickjacking of arbitrary views, care must be
taken to route these augmentation protocols to the intended view's
component.</li>
<li>Security guarantees. These protocols offer Confidentiality, Integrity, and
Availability of the augmented data to authorized components. That is,
non-authorized components cannot snoop on this data, modify its contents,
or prevent its dispatch to authorized components.</li>
<li>Append semantics. Each augmentation provides augmentation-specific data to
the protocol's regular event, but otherwise is not intended to modify the
original protocol's basic functionality.</li>
<li>Synchronicity. The augmentation-specific data is synchronous with the
original protocol's data.</li>
<li>API evolution. Server-side can introduce new methods to these protocols,
and new fields to these tables, without breaking existing clients of the
original or augmented protocol. For example, <a class='link' href='#MouseEventWithGlobalMouse'>MouseEventWithGlobalMouse</a>
can be extended without consequences for
<a class='link' href='#fuchsia.ui.pointer.MouseEvent'>fuchsia.ui.pointer.MouseEvent</a>.</li>
<li>API evolution. When clients require substantially different augmentation,
new augmentation protocols representing those capabilities can (and
should) be introduced. For example, if one client of <a class='link' href='#GlobalMouse'>GlobalMouse</a>
requires additional fields that are really about view-local hit data, it
would be reasonable to mint a new augmentation.</li>
</ul>

## **PROTOCOLS**

## GlobalMouse {#GlobalMouse}
*Defined in [fuchsia.ui.pointer.augment/augment.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer.augment/augment.fidl;l=62)*

<p>A method for a client to receive view-global visibility for mouse behavior.</p>
<ul>
<li>The augmented data are scoped to the view of the client.</li>
</ul>

### Upgrade {#fuchsia.ui.pointer.augment/GlobalMouse.Upgrade}

<p>An exchange from an <code>original</code> mouse protocol endpoint to an <code>augmented</code>
mouse protocol endpoint. If successful, <code>error</code> is empty, <code>original</code> is
consumed, and <code>augmented</code> is returned for the client's use. Otherwise,
the <code>error</code> carries back <code>original</code> for the client's use, and
<code>augmented</code> is null.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>original</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseSource'>MouseSource</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>augmented</code></td>
            <td>
                <code><a class='link' href='#MouseSourceWithGlobalMouse'>MouseSourceWithGlobalMouse</a>?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ErrorForGlobalMouse'>ErrorForGlobalMouse</a>?</code>
            </td>
        </tr></table>

## MouseSourceWithGlobalMouse {#MouseSourceWithGlobalMouse}
*Defined in [fuchsia.ui.pointer.augment/augment.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer.augment/augment.fidl;l=75)*

<p>Like <a class='link' href='#fuchsia.ui.pointer.MouseSource'>fuchsia.ui.pointer.MouseSource</a>, but with additional information
about the global position of mouse events, and otherwise identical in
operation. See <a class='link' href='#fuchsia.ui.pointer.MouseSource'>fuchsia.ui.pointer.MouseSource</a> for regular usage
information.</p>

### Watch {#fuchsia.ui.pointer.augment/MouseSourceWithGlobalMouse.Watch}

<p>Identical usage to <a class='link' href='#fuchsia.ui.pointer.MouseSource.Watch'>fuchsia.ui.pointer.MouseSource.Watch</a>, but with
augmented data.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MouseEventWithGlobalMouse'>MouseEventWithGlobalMouse</a>&gt;[128]</code>
            </td>
        </tr></table>



## **STRUCTS**

### ErrorForGlobalMouse {#ErrorForGlobalMouse}
*Defined in [fuchsia.ui.pointer.augment/augment.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer.augment/augment.fidl;l=52)*

<p>Abnormal return for global mouse.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorForGlobalMouse.error_reason">
            <td><code>error_reason</code></td>
            <td>
                <code><a class='link' href='#ErrorReason'>ErrorReason</a></code>
            </td>
            <td><p>Abnormal reason for return.</p>
</td>
            <td>No default</td>
        </tr><tr id="ErrorForGlobalMouse.original">
            <td><code>original</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseSource'>MouseSource</a></code>
            </td>
            <td><p>Original protocol endpoint for client use.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ErrorReason {#ErrorReason}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.pointer.augment/augment.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer.augment/augment.fidl;l=44)*

<p>Abnormal conditions for augmentation protocols.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorReason.DENIED">
            <td><code>DENIED</code></td>
            <td><code>1</code></td>
            <td><p>The augmentation attempt was denied.</p>
</td>
        </tr></table>



## **TABLES**

### MouseEventWithGlobalMouse {#MouseEventWithGlobalMouse}


*Defined in [fuchsia.ui.pointer.augment/augment.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ui.pointer.augment/augment.fidl;l=84)*

<p>An augmentation of <a class='link' href='#fuchsia.ui.pointer.MouseEvent'>fuchsia.ui.pointer.MouseEvent</a> to provide view-global
visibility for mouse behavior.</p>
<ul>
<li>The augmented data are scoped to the view of the client.</li>
</ul>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MouseEventWithGlobalMouse.mouse_event">
            <td>1</td>
            <td><code>mouse_event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseEvent'>MouseEvent</a></code>
            </td>
            <td><p>Identical usage to <a class='link' href='#fuchsia.ui.pointer.MouseEvent'>fuchsia.ui.pointer.MouseEvent</a>. In particular, if
the client's view is obscured, <code>mouse_event</code> will be empty.</p>
</td>
        </tr><tr id="MouseEventWithGlobalMouse.global_position">
            <td>2</td>
            <td><code>global_position</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MousePointerSample'>MousePointerSample</a></code>
            </td>
            <td><p>Augmented data that describes the position of a <code>mouse_event</code> within the
client's view, regardless of obscuring or latching.</p>
</td>
        </tr><tr id="MouseEventWithGlobalMouse.global_stream_info">
            <td>3</td>
            <td><code>global_stream_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.pointer/'>fuchsia.ui.pointer</a>/<a class='link' href='../fuchsia.ui.pointer/#MouseEventStreamInfo'>MouseEventStreamInfo</a></code>
            </td>
            <td><p>Augmented data that describes when the mouse stream enters or exits
the client's view.</p>
</td>
        </tr></table>









