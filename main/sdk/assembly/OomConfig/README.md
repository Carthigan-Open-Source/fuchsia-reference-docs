# OomConfig

no description

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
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
            <td>Whether kernel eviction also tries to free a minimum amount in addition to meeting a free memory target.</td>
            <td></td>
        </tr>
</table>
