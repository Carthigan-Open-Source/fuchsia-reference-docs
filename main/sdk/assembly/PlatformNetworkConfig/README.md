# PlatformNetworkConfig

Platform configuration options for the network area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="use_unified_binary">
            <td><code>use_unified_binary</code></td>
            <td><code>bool</code></td>
            <td>Controls whether the unified binary for networking should be used.

The unified binary provides space savings for space-constrained products, trading off multiple small binaries for one large binary that is smaller than the sum of its separate parts thanks to linking optimizations.</td>
            <td></td>
        </tr>
        <tr id="networking">
            <td><code>networking</code></td>
            <td><code><a class='link' href="../NetworkingConfig">NetworkingConfig</code></td>
            <td>Only used to control networking for the `utility` and `minimal` feature_set_levels.</td>
            <td></td>
        </tr>
        <tr id="netstack_version">
            <td><code>netstack_version</code></td>
            <td><code><a class='link' href="../NetstackVersion">NetstackVersion</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="netstack_thread_count">
            <td><code>netstack_thread_count</code></td>
            <td><code><a class='link' href="../NetstackThreadCount">NetstackThreadCount</code></td>
            <td>Number of threads used by Netstack3.

Platform default will be used if unspecified.

NOTE: An error will be thrown if this is set and Netstack2 is selected as the system netstack.</td>
            <td></td>
        </tr>
        <tr id="netstack_multi_vmo">
            <td><code>netstack_multi_vmo</code></td>
            <td><code>bool</code></td>
            <td>Whether to enable multi-VMO data path for network device sessions in Netstack3.</td>
            <td></td>
        </tr>
        <tr id="netstack_config_path">
            <td><code>netstack_config_path</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="netcfg_config_path">
            <td><code>netcfg_config_path</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="max_rolling_capture_buffer_size">
            <td><code>max_rolling_capture_buffer_size</code></td>
            <td><code>uint32</code></td>
            <td>Maximum size of the rolling packet capture buffer in bytes.

Platform default (16MB) will be used if unspecified.</td>
            <td></td>
        </tr>
        <tr id="include_tun">
            <td><code>include_tun</code></td>
            <td><code>bool</code></td>
            <td>Whether to include network-tun.</td>
            <td></td>
        </tr>
        <tr id="http_client_tcp_receive_buffer_size">
            <td><code>http_client_tcp_receive_buffer_size</code></td>
            <td><code>uint64</code></td>
            <td>Controls the TCP receive buffer size (SO_RCVBUF) in bytes for HTTP client sockets.</td>
            <td></td>
        </tr>
        <tr id="http_client_stop_on_idle_timeout_millis">
            <td><code>http_client_stop_on_idle_timeout_millis</code></td>
            <td><code>int64</code></td>
            <td>Controls how long the http client will wait when it is idle before it escrows its FIDL connections back to the component framework and exits. If the value is negative or left out, then the http client will not stop after it idles.</td>
            <td></td>
        </tr>
        <tr id="google_maps_api_key_path">
            <td><code>google_maps_api_key_path</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
</table>
