# PersistedLogsConfig

Configuration options for persisted system logs across reboots.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="total_size_kib">
            <td><code>total_size_kib</code></td>
            <td><code>uint32</code></td>
            <td>The total size of persisted system logs in KiB. Must be at least 128.

If `max_previous_boots` is greater than 1, the current boot and all
retained previous boots share this budget. Otherwise, it only bounds
the current boot's logs, and previous boot logs do not consume this
budget. If unset, falls back to the size derived from `disk_size`.</td>
            <td></td>
        </tr>
        <tr id="max_previous_boots">
            <td><code>max_previous_boots</code></td>
            <td><code>uint8</code></td>
            <td>The maximum number of previous boots for which system logs will be
persisted. Must be between 1 and 9, inclusive. Defaults to 1.</td>
            <td></td>
        </tr>
</table>
