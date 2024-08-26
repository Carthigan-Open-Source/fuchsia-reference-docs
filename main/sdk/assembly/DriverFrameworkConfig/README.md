# DriverFrameworkConfig

Platform configuration options for driver framework support.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="test_fuzzing_config">
            <td><code>test_fuzzing_config</code></td>
            <td><code><a class='link' href="../TestFuzzingConfig">TestFuzzingConfig</code></td>
            <td>Fuzzing configuration used for testing.</td>
            <td></td>
        </tr>
        <tr id="enable_driver_index_stop_on_idle">
            <td><code>enable_driver_index_stop_on_idle</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether to enable the driver index's stop_on_idle feature, where it waits until it reaches an idle timeout, escrows its state and handles, then exits. If unspecified, this will default to `true`. See: https://fuchsia.dev/fuchsia-src/development/components/stop_idle</td>
            <td></td>
        </tr>
        <tr id="eager_drivers">
            <td><code>eager_drivers</code></td>
            <td><code>vector</code></td>
            <td>The list of driver components to load eagerly. Eager drivers are those that are forced to be non-fallback drivers, even if their manifest indicates they should be fallback.</td>
            <td></td>
        </tr>
        <tr id="driver_host_crash_policy">
            <td><code>driver_host_crash_policy</code></td>
            <td><code><a class='link' href="../DriverHostCrashPolicy">DriverHostCrashPolicy</code></td>
            <td>The policy that determines what happens when driver hosts crash. This is not used since the DFv2 migration as the crash policy is determined by each root driver in the driver host. https://fuchsia.dev/fuchsia-src/concepts/components/v2/driver_runner#host-restart-on-crash</td>
            <td></td>
        </tr>
        <tr id="disabled_drivers">
            <td><code>disabled_drivers</code></td>
            <td><code>vector</code></td>
            <td>The list of drivers to disable. These drivers are skipped when encountered during the driver loading process.</td>
            <td></td>
        </tr>
</table>
