# FireConfig

Diagnostics configuration options for Sampler FIRE projects.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="project_templates">
            <td><code>project_templates</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td>FIRE project templates.</td>
            <td></td>
        </tr>
        <tr id="component_configs">
            <td><code>component_configs</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td>Component configuration files containing mapping from component attribution
to Cobalt metric ID.</td>
            <td></td>
        </tr>
</table>
