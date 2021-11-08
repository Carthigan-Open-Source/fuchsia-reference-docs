<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.memory



## **PROTOCOLS**

## Debugger {#Debugger}
*Defined in [fuchsia.memory/monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory/monitor.fidl;l=59)*

<p>Interface used to debug the singleton memory_monitor instance.</p>


### SignalMemoryPressure {#Debugger.SignalMemoryPressure}

<p>Signals registered watchers of the fuchsia.memorypressure service with
the specified memory pressure level. Intended for debugging only. Does
not affect the real memory pressure level on the system, or trigger any
kernel memory reclamation tasks.</p>


#### Request {#Debugger.SignalMemoryPressure_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.memorypressure/'>fuchsia.memorypressure</a>/<a class='link' href='../fuchsia.memorypressure/#Level'>Level</a></code>
            </td>
        </tr></table>



## Monitor {#Monitor}
*Defined in [fuchsia.memory/monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory/monitor.fidl;l=10)*

<p>Interface used to register for memory notifications.</p>


### Watch {#Monitor.Watch}



#### Request {#Monitor.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#Watcher'>Watcher</a></code>
            </td>
        </tr></table>



## Watcher {#Watcher}
*Defined in [fuchsia.memory/monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory/monitor.fidl;l=51)*

<p>A watcher for memory changes</p>


### OnChange {#Watcher.OnChange}



#### Request {#Watcher.OnChange_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stats</code></td>
            <td>
                <code><a class='link' href='#Stats'>Stats</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Stats  {#Stats data-text="Stats"}
*Defined in [fuchsia.memory/monitor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory/monitor.fidl;l=16)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Stats.total_bytes">
            <td><code>total_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total amount of physical memory available to the system.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.free_bytes">
            <td><code>free_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of unallocated memory.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.wired_bytes">
            <td><code>wired_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of memory reserved by and mapped into the kernel for reasons
not covered by other fields in this struct. Typically for readonly data
like the ram disk and kernel image, and for early-boot dynamic memory.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.total_heap_bytes">
            <td><code>total_heap_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of memory allocated to the kernel heap.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.free_heap_bytes">
            <td><code>free_heap_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The portion of <code>total_heap_bytes</code> that is not in use.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.vmo_bytes">
            <td><code>vmo_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of memory committed to VMOs, both kernel and user.
A superset of all userspace memory.
Does not include certain VMOs that fall under <code>wired_bytes</code>.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.mmu_overhead_bytes">
            <td><code>mmu_overhead_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of memory used for architecture-specific MMU metadata
like page tables.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.ipc_bytes">
            <td><code>ipc_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The amount of memory in use by IPC.</p>

</td>
            <td>No default</td>
        </tr><tr id="Stats.other_bytes">
            <td><code>other_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Non-free memory that isn't accounted for in any other field.</p>

</td>
            <td>No default</td>
        </tr>
</table>













