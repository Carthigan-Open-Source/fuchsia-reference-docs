# ImageImportConfig

Configuration for Scenic client image import worker pool and scheduling policy.

Every policy field other than `workers` is optional. An unset (`None`) field is omitted from
`fuchsia.scenic.ImageImportPolicy`, so Scenic's built-in default applies (and may change
between releases). Setting a field pins that policy value for the product, even if Scenic's
default later changes.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="workers">
            <td><code>workers</code></td>
            <td><code>uint8</code></td>
            <td>Number of background GPU worker threads for Scenic client image import (default 1; 0 runs
inline on the main thread). Each worker spawns one dedicated thread under the image-import
scheduler role; values above the hardware core count provide no latency benefit.</td>
            <td></td>
        </tr>
        <tr id="reply_thread">
            <td><code>reply_thread</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether to run display-coordinator replies on a dedicated thread instead of pumping the
reply loop on Scenic's main thread. If unset, Scenic chooses the default.</td>
            <td></td>
        </tr>
        <tr id="off_screen">
            <td><code>off_screen</code></td>
            <td><code><a class='link' href="../ImageImportOffScreenOrder">ImageImportOffScreenOrder</code></td>
            <td>Priority order among off-screen client images. If unset, Scenic chooses the default.</td>
            <td></td>
        </tr>
        <tr id="never_shown">
            <td><code>never_shown</code></td>
            <td><code><a class='link' href="../ImageImportNeverShown">ImageImportNeverShown</code></td>
            <td>Background import policy for client images that have not yet been presented. If unset,
Scenic chooses the default.</td>
            <td></td>
        </tr>
        <tr id="kinds">
            <td><code>kinds</code></td>
            <td><code><a class='link' href="../ImageImportKinds">ImageImportKinds</code></td>
            <td>Scheduling policy across display and GPU import kinds. If unset, Scenic chooses the
default.</td>
            <td></td>
        </tr>
        <tr id="idle_ms">
            <td><code>idle_ms</code></td>
            <td><code>uint32</code></td>
            <td>Idle delay in milliseconds after the last frame before `when_idle` imports may start. If
unset, Scenic chooses the default.</td>
            <td></td>
        </tr>
        <tr id="display_cap">
            <td><code>display_cap</code></td>
            <td><code>uint32</code></td>
            <td>Maximum in-flight idle-window display imports. If unset, Scenic chooses the default.</td>
            <td></td>
        </tr>
</table>
