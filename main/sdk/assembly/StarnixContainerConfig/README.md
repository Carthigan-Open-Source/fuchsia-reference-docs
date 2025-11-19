# StarnixContainerConfig

no description

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="skip_subpackages">
            <td><code>skip_subpackages</code></td>
            <td><code>bool</code></td>
            <td>Whether to skip including HALs as subpackages.</td>
            <td></td>
        </tr>
        <tr id="name">
            <td><code>name</code></td>
            <td><code>string</code></td>
            <td>Name of the starnix container</td>
            <td></td>
        </tr>
        <tr id="init">
            <td><code>init</code></td>
            <td><code>Utf8PathBuf</code></td>
            <td>Path to extra init scripts, will go in /odm/etc/init. Can be passed more than once.</td>
            <td></td>
        </tr>
        <tr id="images">
            <td><code>images</code></td>
            <td><code>vector</code></td>
            <td>File system images to include in the container</td>
            <td></td>
        </tr>
        <tr id="hals">
            <td><code>hals</code></td>
            <td><code>Utf8PathBuf</code></td>
            <td>Config for HAL packages</td>
            <td></td>
        </tr>
        <tr id="fstab">
            <td><code>fstab</code></td>
            <td><code>Utf8PathBuf</code></td>
            <td>Path to fstab, will go in /odm which overrides the one in /vendor</td>
            <td></td>
        </tr>
</table>
