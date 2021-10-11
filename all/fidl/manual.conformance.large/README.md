<link rel="stylesheet" href="../style.css" />

[TOC]

# manual.conformance.large









## **TABLES**

### LargeTable  {#LargeTable data-text="LargeTable"}


*Defined in [manual.conformance.large/large.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/conformance/large.test.fidl;l=8)*

<p>A table with a large field <a class='link' href='#filler'>filler</a> which causes envelopes of the
subsequent tables to cross over 64 KiB.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="LargeTable.filler">
            <td>1</td>
            <td><code>filler</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="LargeTable.overflow">
            <td>2</td>
            <td><code>overflow</code></td>
            <td>
                <code><a class='link' href='#Overflow'>Overflow</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Overflow  {#Overflow data-text="Overflow"}


*Defined in [manual.conformance.large/large.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/conformance/large.test.fidl;l=10)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Overflow.placeholder">
            <td>1</td>
            <td><code>placeholder</code></td>
            <td>
                <code>uint8[100]</code>
            </td>
            <td>
</td>
        </tr></table>









