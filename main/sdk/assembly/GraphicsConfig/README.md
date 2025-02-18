# GraphicsConfig

Platform configuration options for the graphics are.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="virtual_console">
            <td><code>virtual_console</code></td>
            <td><code><a class='link' href="../VirtconConfig">VirtconConfig</code></td>
            <td>Configuration for the virtual console</td>
            <td></td>
        </tr>
        <tr id="keymap">
            <td><code>keymap</code></td>
            <td><code>\[string]</code></td>
            <td>Specify the keymap for the virtual console. "qwerty" and "dvorak" are supported.

This is deprecated, use virtual_console.keymap instead.</td>
            <td></td>
        </tr>
        <tr id="enable_virtual_console">
            <td><code>enable_virtual_console</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether the virtual console should be included.  This has a different default value depending on the BuildType.  It's 'true' for Eng and UserDebug, false for User.

This is deprecated, use virtual_console.enable_virtual_console instead.</td>
            <td></td>
        </tr>
</table>
