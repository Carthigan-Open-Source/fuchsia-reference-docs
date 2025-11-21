# HeapConfig

Configurations related to the kernel heap.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="max_size_mb">
            <td><code>max_size_mb</code></td>
            <td><code>uint64</code></td>
            <td>Maximum size of the virtual kernel heap (if enabled).</td>
            <td></td>
        </tr>
        <tr id="enable_virtually_managed">
            <td><code>enable_virtually_managed</code></td>
            <td><code>bool</code></td>
            <td>Enable the use of a virtually managed kernel heap instead of one managed directly out of the physmap.</td>
            <td></td>
        </tr>
</table>
