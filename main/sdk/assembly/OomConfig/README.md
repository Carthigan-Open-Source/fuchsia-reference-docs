# OomConfig

no description

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="warning_mb">
            <td><code>warning_mb</code></td>
            <td><code>uint32</code></td>
            <td>This option specifies the free-memory threshold at which the
out-of-memory (OOM) thread will trigger a warning memory pressure event,
signaling that processes should slow down memory allocations.</td>
            <td></td>
        </tr>
        <tr id="out_of_memory_mb">
            <td><code>out_of_memory_mb</code></td>
            <td><code>uint32</code></td>
            <td>This option specifies the free-memory threshold at which the
out-of-memory (OOM) thread will trigger an out-of-memory event and begin
killing processes, or rebooting the system.</td>
            <td></td>
        </tr>
        <tr id="imminent_oom_delta_mb">
            <td><code>imminent_oom_delta_mb</code></td>
            <td><code>uint32</code></td>
            <td>Delta (in MiB) above OOM level at which the Imminent-OOM event is signaled.</td>
            <td></td>
        </tr>
        <tr id="hysteresis_seconds">
            <td><code>hysteresis_seconds</code></td>
            <td><code>uint32</code></td>
            <td>Hysteresis interval (in seconds) between memory pressure state transitions.</td>
            <td></td>
        </tr>
        <tr id="experimental_expand_memory_stall">
            <td><code>experimental_expand_memory_stall</code></td>
            <td><code>bool</code></td>
            <td>(Experimental) If true, enable expanded memory stall metrics.</td>
            <td></td>
        </tr>
        <tr id="eviction_delta_at_oom_mb">
            <td><code>eviction_delta_at_oom_mb</code></td>
            <td><code>uint32</code></td>
            <td>The granularity (in MiB) of synchronous kernel eviction to avoid OOM.</td>
            <td></td>
        </tr>
        <tr id="eviction_delay_ms">
            <td><code>eviction_delay_ms</code></td>
            <td><code>uint32</code></td>
            <td>Delay (in ms) before kernel eviction is triggered under memory pressure.</td>
            <td></td>
        </tr>
        <tr id="evict_with_min_target">
            <td><code>evict_with_min_target</code></td>
            <td><code>bool</code></td>
            <td>Whether kernel eviction also tries to free a minimum amount in addition
to meeting a free memory target.</td>
            <td></td>
        </tr>
        <tr id="evict_continuous">
            <td><code>evict_continuous</code></td>
            <td><code>bool</code></td>
            <td>This option configures kernel eviction to run continually in the
background to try and keep the system out of memory pressure, as opposed
to triggering one-shot eviction only at memory pressure level
transitions.</td>
            <td></td>
        </tr>
        <tr id="evict_at_warning">
            <td><code>evict_at_warning</code></td>
            <td><code>bool</code></td>
            <td>Triggers kernel eviction when free memory falls below warning_mb,
as opposed to the default of triggering eviction when free memory falls
below critical_mb.</td>
            <td></td>
        </tr>
        <tr id="debounce_mb">
            <td><code>debounce_mb</code></td>
            <td><code>uint32</code></td>
            <td>Memory pressure state is changed only if free memory is debounce_mb outside of that state.</td>
            <td></td>
        </tr>
        <tr id="critical_mb">
            <td><code>critical_mb</code></td>
            <td><code>uint32</code></td>
            <td>This option specifies the free-memory threshold at which the
out-of-memory (OOM) thread will trigger a critical memory pressure
event, signaling that processes should free up memory.</td>
            <td></td>
        </tr>
        <tr id="behavior">
            <td><code>behavior</code></td>
            <td><code><a class='link' href="../OOMBehavior">OOMBehavior</code></td>
            <td>What should happen if the device runs out-of-memory.</td>
            <td></td>
        </tr>
</table>
