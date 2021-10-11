<link rel="stylesheet" href="../style.css" />

[TOC]

# ddk.hw.physiter





## **STRUCTS**

### SgEntry  {#SgEntry data-text="SgEntry"}
*Defined in [ddk.hw.physiter/phys-iter.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/ddk.hw.physiter/phys-iter.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SgEntry.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>length starting at the scatter gather entry offset, must be non zero</p>

</td>
            <td>No default</td>
        </tr><tr id="SgEntry.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>offset relative to the buffer's vmo_offset</p>

</td>
            <td>No default</td>
        </tr>
</table>













