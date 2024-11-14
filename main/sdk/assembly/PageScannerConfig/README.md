# PageScannerConfig

Configurations related to page scanner behavior.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="zero_page_scans_per_second">
            <td><code>zero_page_scans_per_second</code></td>
            <td><code><a class='link' href="../ZeroPageScanCount">ZeroPageScanCount</code></td>
            <td>This option configures the maximal number of candidate pages the zero page scanner will consider every second.

The page scanner must be running for this option to have any effect. It can be enabled at boot unless `disable_at_boot` is set to True.</td>
            <td>default</td>
        </tr>
        <tr id="page_table_eviction_policy">
            <td><code>page_table_eviction_policy</code></td>
            <td><code><a class='link' href="../PagetableEvictionPolicy">PagetableEvictionPolicy</code></td>
            <td>Sets the reclamation policy for user page tables that are not accessed.</td>
            <td>always</td>
        </tr>
        <tr id="disable_eviction">
            <td><code>disable_eviction</code></td>
            <td><code>bool</code></td>
            <td>When set, disable the page scanner to evict user pager backed pages. Eviction can reduce memory usage and prevent out of memory scenarios, but removes some timing predictability from system behavior.</td>
            <td></td>
        </tr>
        <tr id="disable_at_boot">
            <td><code>disable_at_boot</code></td>
            <td><code>bool</code></td>
            <td>This option causes the kernels active memory scanner to be initially disabled on startup if the value is true. You can also enable and disable it using the kernel console. If you disable the scanner, you can have additional system predictability since it removes time based and background memory eviction.

Every action the scanner performs can be individually configured and disabled. If all actions are disabled then enabling the scanner has no effect.</td>
            <td></td>
        </tr>
</table>
