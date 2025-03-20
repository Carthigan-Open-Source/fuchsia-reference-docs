# HfpConfig

Configuration options for Bluetooth hands free calling (Audio Gateway role).

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="hands_free">
            <td><code>hands_free</code></td>
            <td><code><a class='link' href="../HandsFreeConfig">HandsFreeConfig</code></td>
            <td>Specifies the configuration for `bt-hfp-hands-free`.</td>
            <td></td>
        </tr>
        <tr id="enabled">
            <td><code>enabled</code></td>
            <td><code>bool</code></td>
            <td>Enable hands free calling audio gateway (`bt-hfp-audio-gateway`).</td>
            <td></td>
        </tr>
        <tr id="controller_encodes">
            <td><code>controller_encodes</code></td>
            <td><code>vector</code></td>
            <td>Set of codec ids that the Bluetooth controller can encode. Codecs not supported will be ignored. Codecs not in this list but in codecs_supported will be encoded locally and sent inband.</td>
            <td></td>
        </tr>
        <tr id="codecs_supported">
            <td><code>codecs_supported</code></td>
            <td><code>vector</code></td>
            <td>The set of codecs that are enabled to use. If MSBC is enabled, Wide Band Speech will be enabled If LC3 is enabled, Super Wide Band will be enabled By default, all codecs supported (either by the controller as specified below) will be enabled.</td>
            <td></td>
        </tr>
        <tr id="audio_gateway">
            <td><code>audio_gateway</code></td>
            <td><code>vector</code></td>
            <td>The set of AudioGateway features that are enabled. Features not included are disabled by default, with the exception of the following which are always enabled: - Enhanced Call Status - Extended Error Result Codes - Codec Negotiation - HF Indicators - eSCO S4</td>
            <td></td>
        </tr>
</table>
