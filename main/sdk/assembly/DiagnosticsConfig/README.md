# DiagnosticsConfig

Diagnostics configuration options for the diagnostics area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="storage_stall_watchdog_enabled">
            <td><code>storage_stall_watchdog_enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether the debug storage stall watchdog may be armed on non-user builds. Gates the
`fuchsia.diagnostics.StorageStallWatchdogEnabled` config capability. Only takes effect if
the board provides the `fuchsia::storage_stall_watchdog` feature and the build type is not
`user`. Products can set this to false to disable the watchdog.
Defaults to 'true'.</td>
            <td></td>
        </tr>
        <tr id="sampler">
            <td><code>sampler</code></td>
            <td><code><a class='link' href="../SamplerConfig">SamplerConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="persistence">
            <td><code>persistence</code></td>
            <td><code><a class='link' href="../PersistenceConfig">PersistenceConfig</code></td>
            <td>Defines whether or not the Persistence component should skip its update check.

This is a privacy and security sensitive setting that is rarely used and always
set to false on user builds.</td>
            <td></td>
        </tr>
        <tr id="persist_logs">
            <td><code>persist_logs</code></td>
            <td><code>bool</code></td>
            <td>Whether to persist rotated system logs to reclaimable cache storage.
Only supported on the `standard` feature set level.
Defaults to 'false'.</td>
            <td></td>
        </tr>
        <tr id="no_console">
            <td><code>no_console</code></td>
            <td><code>bool</code></td>
            <td>Disable the console.</td>
            <td></td>
        </tr>
        <tr id="memory_monitor">
            <td><code>memory_monitor</code></td>
            <td><code><a class='link' href="../MemoryMonitorConfig">MemoryMonitorConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="component_log_initial_interests">
            <td><code>component_log_initial_interests</code></td>
            <td><code>vector</code></td>
            <td>The set of log levels components will receive as their initial interest.</td>
            <td></td>
        </tr>
        <tr id="archivist_pipelines">
            <td><code>archivist_pipelines</code></td>
            <td><code>vector</code></td>
            <td>The set of pipeline config files to supply to archivist.</td>
            <td></td>
        </tr>
        <tr id="archivist">
            <td><code>archivist</code></td>
            <td><code><a class='link' href="../ArchivistConfig">ArchivistConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="additional_serial_log_components">
            <td><code>additional_serial_log_components</code></td>
            <td><code>vector</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="additional_denied_serial_log_components">
            <td><code>additional_denied_serial_log_components</code></td>
            <td><code>vector</code></td>
            <td>Additional set of entries to be incorporated into a deny list for logs
being forwarded to the serial port.

Entries in this list take precedence over those in `additional_serial_log_components`.</td>
            <td></td>
        </tr>
</table>
