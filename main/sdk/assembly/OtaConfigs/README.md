# OtaConfigs

Configuration for the Omaha Client

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="server_url">
            <td><code>server_url</code></td>
            <td><code>[string]</code></td>
            <td>If not specified, the hard-coded value in omaha-client-bin will be used</td>
            <td></td>
        </tr>
        <tr id="policy_config">
            <td><code>policy_config</code></td>
            <td><code><a class='link' href="../PolicyConfig">PolicyConfig</code></td>
            <td></td>
            <td>[object]</td>
        </tr>
        <tr id="include_empty_eager_config">
            <td><code>include_empty_eager_config</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="channels_path">
            <td><code>channels_path</code></td>
            <td><code>Option&lt;Utf8PathBuf&gt;</code></td>
            <td>Deserializes to the ChannelConfig struct defined by SWD in //src/sys/pkg/lib/channel-config</td>
            <td></td>
        </tr>
</table>
