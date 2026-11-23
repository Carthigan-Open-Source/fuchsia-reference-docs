# KeymintConfig

Platform configuration options for KeyMint.

KeyMint binds every key it creates to these versions, and requires a key
upgrade whenever they increase.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="vendor_security_patch">
            <td><code>vendor_security_patch</code></td>
            <td><code>\[string]</code></td>
            <td>The vendor security patch level, as "YYYY-MM-DD".</td>
            <td></td>
        </tr>
        <tr id="security_patch">
            <td><code>security_patch</code></td>
            <td><code>\[string]</code></td>
            <td>The OS security patch level, as "YYYY-MM-DD".</td>
            <td></td>
        </tr>
        <tr id="os_version">
            <td><code>os_version</code></td>
            <td><code>\[string]</code></td>
            <td>The OS version, as `major\[.minor\[.subminor]]` with one or two digits
per component, e.g. "17" or "17.1".</td>
            <td></td>
        </tr>
</table>
