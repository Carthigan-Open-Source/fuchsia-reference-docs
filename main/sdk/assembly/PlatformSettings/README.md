# PlatformSettings

Platform configuration options.  These are the options that pertain to the
platform itself, not anything provided by the product.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="virtualization">
            <td><code>virtualization</code></td>
            <td><code><a class='link' href="../PlatformVirtualizationConfig">PlatformVirtualizationConfig</code></td>
            <td>Platform configuration options for the virtualization area.</td>
            <td></td>
        </tr>
        <tr id="usb">
            <td><code>usb</code></td>
            <td><code><a class='link' href="../UsbConfig">UsbConfig</code></td>
            <td>Platform configuration options for USB peripheral.</td>
            <td></td>
        </tr>
        <tr id="ui">
            <td><code>ui</code></td>
            <td><code><a class='link' href="../PlatformUiConfig">PlatformUiConfig</code></td>
            <td>Platform configuration options for the UI area.</td>
            <td></td>
        </tr>
        <tr id="timekeeper">
            <td><code>timekeeper</code></td>
            <td><code><a class='link' href="../TimekeeperConfig">TimekeeperConfig</code></td>
            <td>Platform configuration options for time maintenance and timekeeping.</td>
            <td></td>
        </tr>
        <tr id="system_sounds">
            <td><code>system_sounds</code></td>
            <td><code><a class='link' href="../SystemSoundsConfig">SystemSoundsConfig</code></td>
            <td>System sounds configuration

sounds to play on various system events.</td>
            <td></td>
        </tr>
        <tr id="sysmem">
            <td><code>sysmem</code></td>
            <td><code><a class='link' href="../PlatformSysmemConfig">PlatformSysmemConfig</code></td>
            <td>Platform configuration options for sysmem (contiguous/protected memory
support). These override (field-by-field) any values set in
sysmem_defaults in the board config. See also
BoardProvidedConfig.sysmem_format_costs which can be specified for the
board.</td>
            <td></td>
        </tr>
        <tr id="storage">
            <td><code>storage</code></td>
            <td><code><a class='link' href="../StorageConfig">StorageConfig</code></td>
            <td>Platform configuration options for storage support.</td>
            <td></td>
        </tr>
        <tr id="starnix">
            <td><code>starnix</code></td>
            <td><code><a class='link' href="../PlatformStarnixConfig">PlatformStarnixConfig</code></td>
            <td>Platform configuration options for the starnix area.</td>
            <td></td>
        </tr>
        <tr id="software_delivery">
            <td><code>software_delivery</code></td>
            <td><code><a class='link' href="../software_delivery">software_delivery</code></td>
            <td>Platform configuration options for the SWD subsystem.</td>
            <td></td>
        </tr>
        <tr id="setui">
            <td><code>setui</code></td>
            <td><code><a class='link' href="../SetUiConfig">SetUiConfig</code></td>
            <td>SetUi configuration.

SetUI is added to the platform config on all Standard systems.</td>
            <td></td>
        </tr>
        <tr id="session">
            <td><code>session</code></td>
            <td><code><a class='link' href="../PlatformSessionConfig">PlatformSessionConfig</code></td>
            <td>Platform configuration options for the session.</td>
            <td></td>
        </tr>
        <tr id="recovery">
            <td><code>recovery</code></td>
            <td><code><a class='link' href="../RecoveryConfig">RecoveryConfig</code></td>
            <td>Platform configuration options for recovery.</td>
            <td></td>
        </tr>
        <tr id="power">
            <td><code>power</code></td>
            <td><code><a class='link' href="../PowerConfig">PowerConfig</code></td>
            <td>Platform configuration options for the power area.</td>
            <td></td>
        </tr>
        <tr id="paravirtualization">
            <td><code>paravirtualization</code></td>
            <td><code><a class='link' href="../PlatformParavirtualizationConfig">PlatformParavirtualizationConfig</code></td>
            <td>Platform configuration options for paravirtualization.</td>
            <td></td>
        </tr>
        <tr id="memory_monitor">
            <td><code>memory_monitor</code></td>
            <td><code><a class='link' href="../PlatformMemoryMonitorConfig">PlatformMemoryMonitorConfig</code></td>
            <td>Platform configuration options for the memory monitor area.</td>
            <td></td>
        </tr>
        <tr id="memory_allocator">
            <td><code>memory_allocator</code></td>
            <td><code><a class='link' href="../MemoryAllocatorConfig">MemoryAllocatorConfig</code></td>
            <td>Configuration options for the standard library memory allocator.</td>
            <td></td>
        </tr>
        <tr id="media">
            <td><code>media</code></td>
            <td><code><a class='link' href="../PlatformMediaConfig">PlatformMediaConfig</code></td>
            <td>Platform configuration options for the media area.</td>
            <td></td>
        </tr>
        <tr id="keymint">
            <td><code>keymint</code></td>
            <td><code><a class='link' href="../KeymintConfig">KeymintConfig</code></td>
            <td>Platform configuration options for KeyMint.</td>
            <td></td>
        </tr>
        <tr id="kernel">
            <td><code>kernel</code></td>
            <td><code><a class='link' href="../PlatformKernelConfig">PlatformKernelConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="intl">
            <td><code>intl</code></td>
            <td><code><a class='link' href="../IntlConfig">IntlConfig</code></td>
            <td>Platform configuration options for internationalization.</td>
            <td></td>
        </tr>
        <tr id="icu">
            <td><code>icu</code></td>
            <td><code><a class='link' href="../ICUConfig">ICUConfig</code></td>
            <td>Platform configuration options for ICU library choice. Platform components are 'flavored'
by the ICU version they're compiled to use.</td>
            <td></td>
        </tr>
        <tr id="health_check">
            <td><code>health_check</code></td>
            <td><code><a class='link' href="../HealthCheckConfig">HealthCheckConfig</code></td>
            <td>Platform configuration options for OTA Health Checks.</td>
            <td></td>
        </tr>
        <tr id="graphics">
            <td><code>graphics</code></td>
            <td><code><a class='link' href="../GraphicsConfig">GraphicsConfig</code></td>
            <td>Platform configuration options for graphics</td>
            <td></td>
        </tr>
        <tr id="forensics">
            <td><code>forensics</code></td>
            <td><code><a class='link' href="../ForensicsConfig">ForensicsConfig</code></td>
            <td>Platform configuration options for the forensics area.</td>
            <td></td>
        </tr>
        <tr id="fonts">
            <td><code>fonts</code></td>
            <td><code><a class='link' href="../FontsConfig">FontsConfig</code></td>
            <td>Platform configuration options for fonts.</td>
            <td></td>
        </tr>
        <tr id="feature_set_level">
            <td><code>feature_set_level</code></td>
            <td><code><a class='link' href="../FeatureSetLevel">FeatureSetLevel</code></td>
            <td>The minimum service-level that the platform will provide, or the main
set of platform features that are necessary (or desired) by the product.

This is the most-significant determination of the availability of major
subsystems.</td>
            <td></td>
        </tr>
        <tr id="factory_store_providers">
            <td><code>factory_store_providers</code></td>
            <td><code><a class='link' href="../FactoryStoreProvidersConfig">FactoryStoreProvidersConfig</code></td>
            <td>Platform configuration for the factory store providers</td>
            <td></td>
        </tr>
        <tr id="example_config">
            <td><code>example_config</code></td>
            <td><code><a class='link' href="../ExampleConfig">ExampleConfig</code></td>
            <td>Assembly option triggering the inclusion of test AIBs

NOTE: This is not for use by products! It's for testing assembly itself.</td>
            <td></td>
        </tr>
        <tr id="driver_framework">
            <td><code>driver_framework</code></td>
            <td><code><a class='link' href="../DriverFrameworkConfig">DriverFrameworkConfig</code></td>
            <td>Platform configuration options for the driver framework area.</td>
            <td></td>
        </tr>
        <tr id="diagnostics">
            <td><code>diagnostics</code></td>
            <td><code><a class='link' href="../DiagnosticsConfig">DiagnosticsConfig</code></td>
            <td>Platform configuration options for the diagnostics area.</td>
            <td></td>
        </tr>
        <tr id="development_support">
            <td><code>development_support</code></td>
            <td><code><a class='link' href="../DevelopmentSupportConfig">DevelopmentSupportConfig</code></td>
            <td>Platform configuration options for enabling developer support.</td>
            <td></td>
        </tr>
        <tr id="connectivity">
            <td><code>connectivity</code></td>
            <td><code><a class='link' href="../PlatformConnectivityConfig">PlatformConnectivityConfig</code></td>
            <td>Platform configuration options for the connectivity area.</td>
            <td></td>
        </tr>
        <tr id="build_type">
            <td><code>build_type</code></td>
            <td><code><a class='link' href="../BuildType">BuildType</code></td>
            <td>The RFC-0115 Build Type of the assembled product + platform.

https://fuchsia.dev/fuchsia-src/contribute/governance/rfcs/0115_build_types

After the FeatureSetLevel, this is the next most-influential
determinant of the makeup of the platform.  It selects platform
components and configuration, and is used to disallow various platform
configuration settings when producing Userdebug and User images.</td>
            <td></td>
        </tr>
        <tr id="bluetooth">
            <td><code>bluetooth</code></td>
            <td><code><a class='link' href="../BluetoothConfig">BluetoothConfig</code></td>
            <td>Platform configuration options for the bluetooth area.</td>
            <td></td>
        </tr>
        <tr id="battery">
            <td><code>battery</code></td>
            <td><code><a class='link' href="../BatteryConfig">BatteryConfig</code></td>
            <td>Platform configuration options for the battery.</td>
            <td></td>
        </tr>
        <tr id="additional_serial_log_tags">
            <td><code>additional_serial_log_tags</code></td>
            <td><code>vector</code></td>
            <td>List of logging tags to forward to the serial console.

Appended to the list of tags defined for the platform.</td>
            <td></td>
        </tr>
</table>
