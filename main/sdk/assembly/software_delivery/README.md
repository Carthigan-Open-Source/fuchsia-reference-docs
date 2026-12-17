# software_delivery

A representative struct of all the configurable details of the software delivery system made
available to a product owner

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="update_checker">
            <td><code>update_checker</code></td>
            <td><code><a class='link' href="../UpdateChecker">UpdateChecker</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="tuf_config_paths">
            <td><code>tuf_config_paths</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="trust_store">
            <td><code>trust_store</code></td>
            <td><code><a class='link' href="../SwdTrustStore">SwdTrustStore</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="post_commit_gc_earliest_boot_seconds">
            <td><code>post_commit_gc_earliest_boot_seconds</code></td>
            <td><code>uint16</code></td>
            <td>Earliest time, in seconds on the boot timeline (starting at 0), at which pkg-cache will
trigger garbage collection after the system is committed during that boot. If the commit
occurs after this time, garbage collection runs immediately. It is skipped if any garbage
collection already completed during that boot, and it is not retried on later boots if the
device reboots before it runs. If unset, post-commit garbage collection is disabled.</td>
            <td></td>
        </tr>
        <tr id="policy">
            <td><code>policy</code></td>
            <td><code><a class='link' href="../PolicyLabels">PolicyLabels</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="ota_manifest_public_keys">
            <td><code>ota_manifest_public_keys</code></td>
            <td><code>vector</code></td>
            <td>The public keys used to verify ota manifest in packageless updates.
Each key must be 32 bytes and encoded as a 64 bytes hex string.</td>
            <td></td>
        </tr>
        <tr id="on_verification_failure">
            <td><code>on_verification_failure</code></td>
            <td><code><a class='link' href="../VerificationFailureAction">VerificationFailureAction</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="include_configurator">
            <td><code>include_configurator</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="excessive_update_duration_seconds">
            <td><code>excessive_update_duration_seconds</code></td>
            <td><code>uint32</code></td>
            <td>If set, system-updater will file a crash report if a successful update takes longer than
this number of seconds (excluding waiting for reboot).</td>
            <td></td>
        </tr>
        <tr id="enable_upgradable_packages">
            <td><code>enable_upgradable_packages</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="delivery_blob_type">
            <td><code>delivery_blob_type</code></td>
            <td><code>uint32</code></td>
            <td>The type of delivery blob to generate when publishing packages and fetch in pkg-resolver.
Defaults to 1.</td>
            <td></td>
        </tr>
        <tr id="blob_fetch_concurrency_limit">
            <td><code>blob_fetch_concurrency_limit</code></td>
            <td><code>uint16</code></td>
            <td>The maximum number of blobs that `pkg-cache` can fetch concurrently
during package resolution and OTAs (`system-updater` is configured with
additional headroom above this limit to keep `pkg-cache`'s queue fed).

Only supported on `Standard` and `Utility` feature set levels. If unset,
`pkg-cache` and `system-updater` choose their own defaults.</td>
            <td></td>
        </tr>
</table>
