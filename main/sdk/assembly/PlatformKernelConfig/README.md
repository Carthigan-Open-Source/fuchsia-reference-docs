# PlatformKernelConfig

Platform configuration options for the kernel area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="page_scanner">
            <td><code>page_scanner</code></td>
            <td><code><a class='link' href="../PageScannerConfig">PageScannerConfig</code></td>
            <td>Configurations related to page scanner behavior.</td>
            <td></td>
        </tr>
        <tr id="oom_behavior">
            <td><code>oom_behavior</code></td>
            <td><code><a class='link' href="../OOMBehavior">OOMBehavior</code></td>
            <td>What should happen if the device runs out-of-memory.</td>
            <td></td>
        </tr>
        <tr id="oom">
            <td><code>oom</code></td>
            <td><code><a class='link' href="../OomConfig">OomConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="memory_reclamation_strategy">
            <td><code>memory_reclamation_strategy</code></td>
            <td><code><a class='link' href="../MemoryReclamationStrategy">MemoryReclamationStrategy</code></td>
            <td>Configuration for the kernel memory reclamation strategy.</td>
            <td></td>
        </tr>
        <tr id="memory_limit_mb">
            <td><code>memory_limit_mb</code></td>
            <td><code>uint64</code></td>
            <td>Upper-bound in megabytes for the system memory. It simulates a system with less physical memory than it actually has.</td>
            <td></td>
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
        <tr id="ktrace">
            <td><code>ktrace</code></td>
            <td><code><a class='link' href="../KtraceConfig">KtraceConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="cprng">
            <td><code>cprng</code></td>
            <td><code><a class='link' href="../CprngConfig">CprngConfig</code></td>
            <td>Configures cprng related behaviors</td>
            <td></td>
        </tr>
        <tr id="continuous_eviction">
            <td><code>continuous_eviction</code></td>
            <td><code>bool</code></td>
            <td>Configures kernel eviction to run continually in the background to try and keep the system out of memory pressure, as opposed to triggering one-shot eviction only at memory pressure level transitions. Enables the `kernel_evict_continuous` assembly input bundle.</td>
            <td></td>
        </tr>
        <tr id="aslr_entropy_bits">
            <td><code>aslr_entropy_bits</code></td>
            <td><code>uint8</code></td>
            <td>For address spaces that use ASLR this controls the number of bits of entropy in the randomization. Higher entropy results in a sparser address space and uses more memory for page tables. Valid values range from 0-36. Default value is 30.</td>
            <td></td>
        </tr>
</table>
