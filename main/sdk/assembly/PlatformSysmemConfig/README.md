# PlatformSysmemConfig

Platform configuration options for sysmem. This config exists in both board and platform configs, to allow board config to override static defaults, and to allow platform config to override board config.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="protected_memory_size">
            <td><code>protected_memory_size</code></td>
            <td><code><a class='link' href="../MemorySize">MemorySize</code></td>
            <td>Overrides the board-driver-specified size for sysmem&#x27;s default protected memory pool. The default value is 0 if not set by board or platform config.</td>
            <td></td>
        </tr>
        <tr id="contiguous_memory_size">
            <td><code>contiguous_memory_size</code></td>
            <td><code><a class='link' href="../MemorySize">MemorySize</code></td>
            <td>Overrides the board-driver-specified size for sysmem&#x27;s contiguous memory pool. The default value is 5% if not set by board or platform config.</td>
            <td></td>
        </tr>
        <tr id="contiguous_guard_pages_unused">
            <td><code>contiguous_guard_pages_unused</code></td>
            <td><code>[bool]</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
