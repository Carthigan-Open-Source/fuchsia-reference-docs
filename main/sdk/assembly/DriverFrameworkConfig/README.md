# DriverFrameworkConfig

Platform configuration options for driver framework support.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="use_rust_driver_host">
            <td><code>use_rust_driver_host</code></td>
            <td><code>bool</code></td>
            <td>Whether to use the rust driver host or to use the c++ one instead. If unspecified, this will default to `true`.</td>
            <td></td>
        </tr>
        <tr id="test_fuzzing_config">
            <td><code>test_fuzzing_config</code></td>
            <td><code><a class='link' href="../TestFuzzingConfig">TestFuzzingConfig</code></td>
            <td>Fuzzing configuration used for testing.</td>
            <td></td>
        </tr>
        <tr id="enable_driver_index_stop_on_idle">
            <td><code>enable_driver_index_stop_on_idle</code></td>
            <td><code>bool</code></td>
            <td>Whether to enable the driver index's stop_on_idle feature, where it waits until it reaches an idle timeout, escrows its state and handles, then exits. If unspecified, this will default to `false`. See: https://fuchsia.dev/fuchsia-src/development/components/stop_idle</td>
            <td></td>
        </tr>
        <tr id="eager_drivers">
            <td><code>eager_drivers</code></td>
            <td><code>vector</code></td>
            <td>The list of driver components to load eagerly. Eager drivers are those that are forced to be non-fallback drivers, even if their manifest indicates they should be fallback.</td>
            <td></td>
        </tr>
        <tr id="disabled_drivers">
            <td><code>disabled_drivers</code></td>
            <td><code>vector</code></td>
            <td>The list of drivers to disable. These drivers are skipped when encountered during the driver loading process.</td>
            <td></td>
        </tr>
</table>
