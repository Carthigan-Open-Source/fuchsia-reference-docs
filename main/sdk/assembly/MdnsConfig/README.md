# MdnsConfig

Platform configuration options to use for the mdns area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="publish_fuchsia_dev_wired_service">
            <td><code>publish_fuchsia_dev_wired_service</code></td>
            <td><code>[bool]</code></td>
            <td>Enable a wired service so that ffx can discover the device.</td>
            <td></td>
        </tr>
        <tr id="config">
            <td><code>config</code></td>
            <td><code>Option&lt;Utf8PathBuf&gt;</code></td>
            <td>Service config file.</td>
            <td></td>
        </tr>
</table>
