<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.order6





## **STRUCTS**

### Bar  {#Bar data-text="Bar"}
*Defined in [banjo.examples.order6/order6.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/order6.test.fidl;l=15)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Bar.two">
            <td><code>two</code></td>
            <td>
                <code><a class='link' href='../banjo.examples.order7/'>banjo.examples.order7</a>/<a class='link' href='../banjo.examples.order7/#Two'>Two</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Bar.value">
            <td><code>value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Random [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Random}
Type: <code>int8</code>

*Defined in [banjo.examples.order6/order6.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/order6.test.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Random.ONE">
            <td><code>ONE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Random.TWO">
            <td><code>TWO</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="Random.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Foo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Foo data-text="Foo"}
*Defined in [banjo.examples.order6/order6.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/order6.test.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Foo.code">
            <td>1</td>
            <td><code>code</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="Foo.one">
            <td>2</td>
            <td><code>one</code></td>
            <td>
                <code><a class='link' href='../banjo.examples.order7/'>banjo.examples.order7</a>/<a class='link' href='../banjo.examples.order7/#One'>One</a></code>
            </td>
            <td>
</td>
        </tr></table>







