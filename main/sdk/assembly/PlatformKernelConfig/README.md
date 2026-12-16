# PlatformKernelConfig

Platform configuration options for the kernel area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="serial">
            <td><code>serial</code></td>
            <td><code><a class='link' href="../KernelSerialConfig">KernelSerialConfig</code></td>
            <td>Whether the kernel has a debug serial console. Overrides the board's serial
configuration when set to `disabled`.</td>
            <td></td>
        </tr>
        <tr id="scheduler_enable_new_wakeup_accounting">
            <td><code>scheduler_enable_new_wakeup_accounting</code></td>
            <td><code>bool</code></td>
            <td>Disable emulation of the previous thread wakeup accounting behavior when
unified bookkeeping is enabled. The previous wakeup behavior makes it
less likely that a newly woken thread will preempt a currently running
thread. This behavior is less fair to newly woken threads than the new
behavior implemented by unified bookkeeping, but is desirable because it
makes latent race conditions less likely to cause problems.</td>
            <td></td>
        </tr>
        <tr id="page_scanner">
            <td><code>page_scanner</code></td>
            <td><code><a class='link' href="../PageScannerConfig">PageScannerConfig</code></td>
            <td>Configurations related to page scanner behavior.</td>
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
            <td>Upper-bound in megabytes for the system memory.
It simulates a system with less physical memory than it actually has.</td>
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
        <tr id="jitterentropy_ml">
            <td><code>jitterentropy_ml</code></td>
            <td><code>uint32</code></td>
            <td>Sets the "memory loops" parameter for jitterentropy. When jitterentropy is
performing memory operations (to increase variation in CPU timing), this
controls how many times the memory access routine is repeated. This parameter
is only used when `kernel.jitterentropy.raw` is true. If the value of this
parameter is `0` or if `kernel.jitterentropy.raw` is `false`, then
jitterentropy chooses the number of loops is a random-ish way.

Please tune to specific CPU prior to setting and provide validation data like
entropy rating to associated CL (similar process to go/fuchsia-per-device:jitter)</td>
            <td></td>
        </tr>
        <tr id="jitterentropy_ll">
            <td><code>jitterentropy_ll</code></td>
            <td><code>uint32</code></td>
            <td>Sets the "LFSR loops" parameter for jitterentropy. When
jitterentropy is performing CPU-intensive LFSR operations (to increase variation
in CPU timing), this controls how many times the LFSR routine is repeated.  This
parameter is only used when `kernel.jitterentropy.raw` is true. If the value of
this parameter is `0` or if `kernel.jitterentropy.raw` is `false`, then
jitterentropy chooses the number of loops is a random-ish way.

Please tune to specific CPU prior to setting and provide validation data like
entropy rating to associated CL (similar process to go/fuchsia-per-device:jitter)</td>
            <td></td>
        </tr>
        <tr id="jitterentropy_entropy_per_1000_bytes">
            <td><code>jitterentropy_entropy_per_1000_bytes</code></td>
            <td><code>uint32</code></td>
            <td>Sets the "entropy per 1000 bytes" parameter for jitterentropy. This is an
estimate of how many bits of entropy are collected for every 1000 bytes of
output from the collector.

The value is calculated as:
0.1 (safety factor) * <entropy bit per byte> * 1000

Please tune to specific CPU prior to setting and provide validation data like
entropy rating to associated CL (similar process to go/fuchsia-per-device:jitter)</td>
            <td></td>
        </tr>
        <tr id="jitterentropy_bs">
            <td><code>jitterentropy_bs</code></td>
            <td><code>uint32</code></td>
            <td>Sets the "memory block size" parameter for jitterentropy. When jitterentropy is
performing memory operations (to increase variation in CPU timing), the memory
will be accessed in blocks of this size.

Please tune to specific CPU prior to setting and provide validation data like
entropy rating to associated CL (similar process to go/fuchsia-per-device:jitter)</td>
            <td></td>
        </tr>
        <tr id="jitterentropy_bc">
            <td><code>jitterentropy_bc</code></td>
            <td><code>uint32</code></td>
            <td>Sets the "memory block count" parameter for jitterentropy. When jitterentropy
is performing memory operations (to increase variation in CPU timing), this
controls how many blocks (of size `kernel.jitterentropy.bs`) are accessed.

Please tune to specific CPU prior to setting and provide validation data like
entropy rating to associated CL (similar process to go/fuchsia-per-device:jitter)</td>
            <td></td>
        </tr>
        <tr id="include_args_forwarder">
            <td><code>include_args_forwarder</code></td>
            <td><code>bool</code></td>
            <td>Whether to include the `kernel-args-forwarder` component on `embeddable`
products so userspace components (such as `console-launcher`) receive
boot arguments as structured config capabilities. Always included on
`bootstrap`, `utility`, and `standard` feature set levels.</td>
            <td></td>
        </tr>
        <tr id="heap">
            <td><code>heap</code></td>
            <td><code><a class='link' href="../HeapConfig">HeapConfig</code></td>
            <td>Configurations related to the kernel heap.</td>
            <td></td>
        </tr>
        <tr id="cprng">
            <td><code>cprng</code></td>
            <td><code><a class='link' href="../CprngConfig">CprngConfig</code></td>
            <td>Configures cprng related behaviors</td>
            <td></td>
        </tr>
        <tr id="aslr_entropy_bits">
            <td><code>aslr_entropy_bits</code></td>
            <td><code>uint8</code></td>
            <td>For address spaces that use ASLR this controls the number of bits of
entropy in the randomization. Higher entropy results in a sparser
address space and uses more memory for page tables. Valid values range
from 0-36. Default value is 30.</td>
            <td></td>
        </tr>
</table>
