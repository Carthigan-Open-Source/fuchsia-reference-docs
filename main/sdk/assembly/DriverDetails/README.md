# DriverDetails

Details about a package that contains drivers.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="package">
            <td><code>package</code></td>
            <td><code>Utf8PathBuf</code></td>
            <td>The package containing the driver.</td>
            <td></td>
        </tr>
        <tr id="components">
            <td><code>components</code></td>
            <td><code>Vec&lt;Utf8PathBuf&gt;</code></td>
            <td>The driver components within the package, e.g. meta/foo.cm.</td>
            <td></td>
        </tr>
</table>
