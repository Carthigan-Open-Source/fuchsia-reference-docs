# PlatformConnectivityConfig

Platform configuration options for the connectivity area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="wlan">
            <td><code>wlan</code></td>
            <td><code><a class='link' href="../PlatformWlanConfig">PlatformWlanConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="weave">
            <td><code>weave</code></td>
            <td><code><a class='link' href="../WeaveConfig">WeaveConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="thread">
            <td><code>thread</code></td>
            <td><code><a class='link' href="../ThreadConfig">ThreadConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="redact_network_identifiers">
            <td><code>redact_network_identifiers</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether WLAN and Netstack components redact MAC addresses, BSSIDs and
SSIDs in logs and Inspect by replacing them with per-boot salted
hashes (the 3-octet vendor OUI prefix of MAC addresses is preserved).

Defaults to `true` on `userdebug` builds and `false` on `user` builds
(while redaction is being rolled out) and on `eng` builds (where
engineers need raw identifiers to cross-reference against packet
captures). Products may override the default on any build type.</td>
            <td></td>
        </tr>
        <tr id="network">
            <td><code>network</code></td>
            <td><code><a class='link' href="../PlatformNetworkConfig">PlatformNetworkConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="netpol">
            <td><code>netpol</code></td>
            <td><code><a class='link' href="../NetpolConfig">NetpolConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="mdns">
            <td><code>mdns</code></td>
            <td><code><a class='link' href="../MdnsConfig">MdnsConfig</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="location">
            <td><code>location</code></td>
            <td><code><a class='link' href="../LocationConfig">LocationConfig</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
