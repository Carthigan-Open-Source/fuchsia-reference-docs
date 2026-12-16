<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ui.gfx

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>



## **STRUCTS**

### BoundingBox  {#BoundingBox data-text="BoundingBox"}
*Defined in [fuchsia.ui.gfx/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.gfx/types.fidl;l=31)*
<p>Represents an axis-aligned bounding box.</p>
<p>If any of the dimensions has a negative extent (e.g. max.x &lt; min.x) then the
bounding box is treated as empty. It is valid for a client to define an
empty bounding box.</p>
<p>An "empty bounding box" is one that does not admit a point inhabitant.
Note that a zero-volume, zero-area bounding box (e.g., a point like
(0,0,0)-(0,0,0), or a line like (0,0,0)-(1,0,0)) is thus not empty.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="BoundingBox.min">
            <td><code>min</code></td>
            <td>
                <code><a class='link' href='#vec3'>vec3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="BoundingBox.max">
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='#vec3'>vec3</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Matrix4Value  {#Matrix4Value data-text="Matrix4Value"}
*Defined in [fuchsia.ui.gfx/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.gfx/types.fidl;l=43)*
<p>A value that is specified explicitly by <code>value</code> if <code>variable_id</code> is zero,
or is the value produced by the resource identified by <code>variable_id</code>, e.g.
an animation or expression.  In the latter case, the value produced by the
resource must be a vec4, and <code>value</code> is ignored.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span> <span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Matrix4Value.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#mat4'>mat4</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Matrix4Value.variable_id">
            <td><code>variable_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### mat4  {#mat4 data-text="mat4"}
*Defined in [fuchsia.ui.gfx/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.gfx/types.fidl;l=17)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="mat4.matrix">
            <td><code>matrix</code></td>
            <td>
                <code>array&lt;float32,&nbsp;16&gt;</code>
            </td>
            <td><p>Column major order.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### vec2  {#vec2 data-text="vec2"}
*Defined in [fuchsia.ui.gfx/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.gfx/types.fidl;l=6)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="vec2.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="vec2.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### vec3  {#vec3 data-text="vec3"}
*Defined in [fuchsia.ui.gfx/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.gfx/types.fidl;l=11)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="vec3.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="vec3.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="vec3.z">
            <td><code>z</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>






