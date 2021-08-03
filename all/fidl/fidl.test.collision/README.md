<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.collision



## **PROTOCOLS**

## NameCollision {#NameCollision}
*Defined in [fidl.test.collision/collision.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/collision.test.fidl;l=6)*



## ReturnsCollision {#ReturnsCollision}
*Defined in [fidl.test.collision/collision.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/collision.test.fidl;l=16)*



### NameCollision {#ReturnsCollision.NameCollision}



#### Request {#ReturnsCollision.NameCollision_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReturnsCollision.NameCollision_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collision</code></td>
            <td>
                <code><a class='link' href='#NameCollision'>NameCollision</a></code>
            </td>
        </tr></table>

### NullableUnionCollision {#ReturnsCollision.NullableUnionCollision}



#### Request {#ReturnsCollision.NullableUnionCollision_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collision</code></td>
            <td>
                <code><a class='link' href='#NullableUnionCollision'>NullableUnionCollision</a>?</code>
            </td>
        </tr></table>


#### Response {#ReturnsCollision.NullableUnionCollision_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### UnionCollision {#ReturnsCollision.UnionCollision}



#### Request {#ReturnsCollision.UnionCollision_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>collision</code></td>
            <td>
                <code><a class='link' href='#UnionCollision'>UnionCollision</a></code>
            </td>
        </tr></table>


#### Response {#ReturnsCollision.UnionCollision_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**







## **UNIONS**

### NullableUnionCollision [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#NullableUnionCollision data-text="NullableUnionCollision"}
*Defined in [fidl.test.collision/collision.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/collision.test.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NullableUnionCollision.foo">
            <td><code>foo</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### UnionCollision [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UnionCollision data-text="UnionCollision"}
*Defined in [fidl.test.collision/collision.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/testing/fidl/collision.test.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UnionCollision.foo">
            <td><code>foo</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







