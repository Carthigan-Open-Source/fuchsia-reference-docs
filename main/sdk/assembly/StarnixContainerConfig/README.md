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
        <tr id="images_or_package">
            <td><code>images_or_package</code></td>
            <td><code><a class='link' href="../StarnixImagesOrPackage">StarnixImagesOrPackage</code></td>
            <td>Initially, we have images, but at some point we have converted it
to a package, and we should track that for hybrid assembly.

The fields above are whatever we need for either container generation
or hybrid container generation. If there is something we only need
for container generation, we could consider moving it into StarnixImages.</td>
            <td></td>
        </tr>
        <tr id="hals">
            <td><code>hals</code></td>
            <td><code>vector</code></td>
            <td>Config for HAL packages</td>
            <td></td>
        </tr>
        <tr id="fstab">
            <td><code>fstab</code></td>
            <td><code>Utf8PathBuf</code></td>
            <td>Path to fstab, will go in /odm which overrides the one in /vendor</td>
            <td></td>
        </tr>
        <tr id="file_overrides">
            <td><code>file_overrides</code></td>
            <td><code>vector</code></td>
            <td>File overrides to apply to the container.</td>
            <td></td>
        </tr>
        <tr id="base">
            <td><code>base</code></td>
            <td><code>string</code></td>
            <td>Path to package containing base resources to include.</td>
            <td></td>
        </tr>
</table>
