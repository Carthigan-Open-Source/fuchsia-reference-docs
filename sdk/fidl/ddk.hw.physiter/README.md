[TOC]

# ddk.hw.physiter




## **STRUCTS**

### SgEntry {#SgEntry}
*Defined in [ddk.hw.physiter/phys-iter.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/ddk.hw.physiter/phys-iter.banjo;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SgEntry.length">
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













