# ProductConfig

The Product-provided configuration details.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="trusted_apps">
            <td><code>trusted_apps</code></td>
            <td><code>vector</code></td>
            <td>Components which should run as trusted applications in Fuchsia.</td>
            <td></td>
        </tr>
        <tr id="tee_clients">
            <td><code>tee_clients</code></td>
            <td><code>vector</code></td>
            <td>Components which depend on trusted applications running in the TEE.

*NOTE*: This configuration parameter is deprecated. Use `tee = Tee::GlobalPlatform(tee_clients)` instead.</td>
            <td></td>
        </tr>
        <tr id="tee">
            <td><code>tee</code></td>
            <td><code><a class='link' href="../Tee">Tee</code></td>
            <td>Configuration strategy for TEE.</td>
            <td></td>
        </tr>
        <tr id="session">
            <td><code>session</code></td>
            <td><code><a class='link' href="../ProductSessionConfig">ProductSessionConfig</code></td>
            <td>Product-specific session information.

Default to None which creates a "paused" config that launches nothing to start.</td>
            <td></td>
        </tr>
        <tr id="release_version">
            <td><code>release_version</code></td>
            <td><code>\[string]</code></td>
            <td>Release version that this product config corresponds to. TODO(https://fxbug.dev/416239346): Remove once all downstream repositories start using release_info below.</td>
            <td></td>
        </tr>
        <tr id="release_info">
            <td><code>release_info</code></td>
            <td><code><a class='link' href="../ProductReleaseInfo">ProductReleaseInfo</code></td>
            <td>Release information about this assembly container artifact. TODO(https://fxbug.dev/416239346): Make this a mandatory field once these changes have rolled into all downstream repositories.</td>
            <td></td>
        </tr>
        <tr id="packages">
            <td><code>packages</code></td>
            <td><code><a class='link' href="../ProductPackagesConfig">ProductPackagesConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="info">
            <td><code>info</code></td>
            <td><code><a class='link' href="../ProductInfoConfig">ProductInfoConfig</code></td>
            <td>Generic product information.</td>
            <td></td>
        </tr>
        <tr id="component_policy">
            <td><code>component_policy</code></td>
            <td><code><a class='link' href="../ComponentPolicyConfig">ComponentPolicyConfig</code></td>
            <td>The policy given to component_manager that restricts where sensitive capabilities can be routed.</td>
            <td></td>
        </tr>
        <tr id="build_info">
            <td><code>build_info</code></td>
            <td><code><a class='link' href="../BuildInfoConfig">BuildInfoConfig</code></td>
            <td>The file paths to various build information.</td>
            <td></td>
        </tr>
        <tr id="bootfs_files_package">
            <td><code>bootfs_files_package</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>A package that includes files to include in bootfs.

This is only usable in the empty, embeddable, and bootstrap feature set levels.</td>
            <td></td>
        </tr>
        <tr id="base_drivers">
            <td><code>base_drivers</code></td>
            <td><code>vector</code></td>
            <td>List of base drivers to include in the product.</td>
            <td></td>
        </tr>
</table>
