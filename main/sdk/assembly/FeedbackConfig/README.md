# FeedbackConfig

Configuration options for the feedback configuration area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="supports_user_initiated_poweroffs">
            <td><code>supports_user_initiated_poweroffs</code></td>
            <td><code>bool</code></td>
            <td>Whether the device on which this product runs supports user-initiated poweroffs.</td>
            <td></td>
        </tr>
        <tr id="spontaneous_reboot_reason">
            <td><code>spontaneous_reboot_reason</code></td>
            <td><code><a class='link' href="../SpontaneousRebootReason">SpontaneousRebootReason</code></td>
            <td>How a device should interpret a spontaneous reboot, which occurs when a device did not cold boot and the kernel and bootloader cannot determine why a device shutdown (in other words, the Zircon reboot reason is "UNKNOWN").

Note that this flag will only be used as the reboot reason for spontaneous reboots. For non-spontaneous reboots, other signals will be available and will be used to determine the reboot reason.</td>
            <td></td>
        </tr>
        <tr id="snapshot_exclusion">
            <td><code>snapshot_exclusion</code></td>
            <td><code><a class='link' href="../SnapshotExclusionConfig">SnapshotExclusionConfig</code></td>
            <td>Configuration options for excluding items from snapshots.</td>
            <td></td>
        </tr>
        <tr id="remote_device_id_provider">
            <td><code>remote_device_id_provider</code></td>
            <td><code>bool</code></td>
            <td>If true, Feedback will retrieve the device ID via the fuchsia.feedback.DeviceIdProvider FIDL protocol rather than using its local implementation.

NOTE: Deprecated. Remote device ID provider is inferred based on whether `component_url_for_remote_feedback_id` is specified.</td>
            <td></td>
        </tr>
        <tr id="large_disk">
            <td><code>large_disk</code></td>
            <td><code>bool</code></td>
            <td>If true, Feedback will persist snapshots to disk if the network is unavailable.

NOTE: Deprecated. Use `disk_size` instead.</td>
            <td></td>
        </tr>
        <tr id="include_kernel_logs_in_last_reboot_info">
            <td><code>include_kernel_logs_in_last_reboot_info</code></td>
            <td><code>bool</code></td>
            <td>Whether to include the last few kernel logs in the last reboot info.</td>
            <td></td>
        </tr>
        <tr id="feedback_id_component_url">
            <td><code>feedback_id_component_url</code></td>
            <td><code><a class='link' href="../FeedbackIdComponentUrl">FeedbackIdComponentUrl</code></td>
            <td>The URL of the component, if any, that exposes the fuchsia.feedback.DeviceIdProvider protocol and should be added to the core realm.

NOTE: Deprecated. Use `component_url_for_remote_feedback_id` instead.</td>
            <td></td>
        </tr>
        <tr id="disk_size">
            <td><code>disk_size</code></td>
            <td><code><a class='link' href="../DiskSize">DiskSize</code></td>
            <td>The disk size tier of the device. This affects report and snapshot persistence limits, as well as on-disk log buffer size.</td>
            <td></td>
        </tr>
        <tr id="component_url_for_remote_feedback_id">
            <td><code>component_url_for_remote_feedback_id</code></td>
            <td><code><a class='link' href="../FeedbackIdComponentUrl">FeedbackIdComponentUrl</code></td>
            <td>The URL of the component, if any, that exposes the fuchsia.feedback.DeviceIdProvider protocol and should be added to the core realm.

Specifying this flag will tell Feedback to retrieve the device ID via the fuchsia.feedback.DeviceIdProvider FIDL protocol rather than using its local implementation.</td>
            <td></td>
        </tr>
</table>
