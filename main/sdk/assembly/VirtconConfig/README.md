# VirtconConfig

Platform configuration options for the virtual console

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="keymap">
            <td><code>keymap</code></td>
            <td><code>\[string]</code></td>
            <td>Specify the keymap for the virtual console. "qwerty" and "dvorak" are
supported.</td>
            <td></td>
        </tr>
        <tr id="enable">
            <td><code>enable</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether the virtual console should be included.  This has a different
default value depending on the BuildType.  It's 'true' for Eng and
UserDebug, false for User.</td>
            <td></td>
        </tr>
        <tr id="dpi">
            <td><code>dpi</code></td>
            <td><code>vector</code></td>
            <td>The cdpi of the virtual console</td>
            <td></td>
        </tr>
        <tr id="color_scheme">
            <td><code>color_scheme</code></td>
            <td><code><a class='link' href="../VirtconColorScheme">VirtconColorScheme</code></td>
            <td>The color scheme for the virtual console to use</td>
            <td></td>
        </tr>
</table>
