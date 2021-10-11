<link rel="stylesheet" href="../style.css" />

[TOC]

# benchmarkfidlstructtree





## **STRUCTS**

### StructTree1  {#StructTree1 data-text="StructTree1"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=9)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree1.a">
            <td><code>a</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree1.b">
            <td><code>b</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree2  {#StructTree2 data-text="StructTree2"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=14)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree2.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree1'>StructTree1</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree2.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree1'>StructTree1</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree3  {#StructTree3 data-text="StructTree3"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=19)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree3.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree2'>StructTree2</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree3.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree2'>StructTree2</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree4  {#StructTree4 data-text="StructTree4"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=24)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree4.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree3'>StructTree3</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree4.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree3'>StructTree3</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree5  {#StructTree5 data-text="StructTree5"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=29)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree5.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree4'>StructTree4</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree5.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree4'>StructTree4</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree6  {#StructTree6 data-text="StructTree6"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=34)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree6.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree5'>StructTree5</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree6.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree5'>StructTree5</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree7  {#StructTree7 data-text="StructTree7"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=39)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree7.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree6'>StructTree6</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree7.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree6'>StructTree6</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructTree8  {#StructTree8 data-text="StructTree8"}
*Defined in [benchmarkfidlstructtree/benchmarkfidlstructtree_struct_tree.gen.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlstructtree_struct_tree.gen.test.fidl;l=44)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructTree8.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#StructTree7'>StructTree7</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructTree8.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#StructTree7'>StructTree7</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













