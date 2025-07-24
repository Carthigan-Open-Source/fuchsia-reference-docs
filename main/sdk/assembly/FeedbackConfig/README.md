# FeedbackConfig

Configuration options for the feedback configuration area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="snapshot_exclusion">
            <td><code>snapshot_exclusion</code></td>
            <td><code><a class='link' href="../SnapshotExclusionConfig">SnapshotExclusionConfig</code></td>
            <td>Configuration options for excluding items from snapshots.</td>
            <td></td>
        </tr>
        <tr id="remote_device_id_provider">
            <td><code>remote_device_id_provider</code></td>
            <td><code>bool</code></td>
            <td>If true, Feedback will retrieve the device ID via the fuchsia.feedback.DeviceIdProvider FIDL protocol rather than using its local implementation.</td>
            <td></td>
        </tr>
        <tr id="large_disk">
            <td><code>large_disk</code></td>
            <td><code>bool</code></td>
            <td>If true, Feedback will apply the config found at //src/developer/forensics/feedback/configs/product/large_disk.json. Compared to the default, this will persist snapshots to disk if the network is unavailable.</td>
            <td></td>
        </tr>
        <tr id="include_kernel_logs_in_last_reboot_info">
            <td><code>include_kernel_logs_in_last_reboot_info</code></td>
            <td><code>bool</code></td>
            <td>Whether to include the last few kernel logs in the last reboot info.</td>
            <td></td>
        </tr>
        <tr id="flash_ts_feedback_id_component_url">
            <td><code>flash_ts_feedback_id_component_url</code></td>
            <td><code>\[string]</code></td>
            <td>The URL of the component, if any, that connects the fuchsia.feedback.DeviceIdProvider and google.flashts.Reader protocols and should be added to the core realm. This cannot be used in conjunction with sysinfo_feedback_id_component_url.

TODO(https://fxbug.dev/427264599): remove once all products have migrated to feedback_id_component_url.</td>
            <td></td>
        </tr>
        <tr id="feedback_id_component_url">
            <td><code>feedback_id_component_url</code></td>
            <td><code><a class='link' href="../FeedbackIdComponentUrl">FeedbackIdComponentUrl</code></td>
            <td>The URL of the component, if any, that exposes the fuchsia.feedback.DeviceIdProvider protocol and should be added to the core realm.</td>
            <td></td>
        </tr>
</table>
