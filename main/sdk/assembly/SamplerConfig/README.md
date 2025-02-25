# SamplerConfig

Diagnostics configuration options for the sampler configuration area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="project_configs">
            <td><code>project_configs</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td>The metrics configs to pass to sampler.</td>
            <td></td>
        </tr>
        <tr id="metrics_configs">
            <td><code>metrics_configs</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="fire_configs">
            <td><code>fire_configs</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="fire">
            <td><code>fire</code></td>
            <td><code><a class='link' href="../FireConfig">FireConfig</code></td>
            <td>The FIRE config to pass to sampler.</td>
            <td>\[object]</td>
        </tr>
</table>
