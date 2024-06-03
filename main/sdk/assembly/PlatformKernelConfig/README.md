# PlatformKernelConfig

Platform configuration options for the kernel area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="sysmem_protected_memory_size">
            <td><code>sysmem_protected_memory_size</code></td>
            <td><code><a class='link' href="../MemorySize">MemorySize</code></td>
            <td>Overrides the board-driver-specified size for sysmem&#x27;s default protected memory pool. Default value is 5%.</td>
            <td></td>
        </tr>
        <tr id="sysmem_contiguous_memory_size">
            <td><code>sysmem_contiguous_memory_size</code></td>
            <td><code><a class='link' href="../MemorySize">MemorySize</code></td>
            <td>Overrides the board-driver-specified size for sysmem&#x27;s contiguous memory pool. Default value is 0.</td>
            <td></td>
        </tr>
        <tr id="oom_behavior">
            <td><code>oom_behavior</code></td>
            <td><code><a class='link' href="../OOMBehavior">OOMBehavior</code></td>
            <td></td>
            <td>[object]</td>
        </tr>
        <tr id="memory_compression">
            <td><code>memory_compression</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="lru_memory_compression">
            <td><code>lru_memory_compression</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="continuous_eviction">
            <td><code>continuous_eviction</code></td>
            <td><code>bool</code></td>
            <td>Configures kernel eviction to run continually in the background to try and keep the system out of memory pressure, as opposed to triggering one-shot eviction only at memory pressure level transitions. Enables the &#x60;kernel_evict_continuous&#x60; assembly input bundle.</td>
            <td></td>
        </tr>
        <tr id="aslr_entropy_bits">
            <td><code>aslr_entropy_bits</code></td>
            <td><code>uint8</code></td>
            <td>For address spaces that use ASLR this controls the number of bits of entropy in the randomization. Higher entropy results in a sparser address space and uses more memory for page tables. Valid values range from 0-36. Default value is 30.</td>
            <td></td>
        </tr>
</table>
