# UsbPeripheralFunction

Supported USB peripheral functions and their allowed `(feature_set_level, build_type)`
combinations:
- `adb`: `utility` / `standard` on `userdebug` / `eng`.
- `cdc`: `utility` / `standard` on all build types; `bootstrap` / `embeddable` on
  `userdebug` / `eng`.
- `fastboot`: `utility` / `standard` on `userdebug` / `eng`.
- `vsock_bridge`: `utility` / `standard` on `userdebug` / `eng`.
- `rndis`: `utility` / `standard` on all build types; `bootstrap` / `embeddable` on
  `userdebug` / `eng`.
- `test`: `utility` / `standard` on `eng`.
- `ums`: `utility` / `standard` on `eng`.

<table>
    <tr><th>Variant</th></tr>
        <tr id="&quot;adb&quot;">
            <td><code>&quot;adb&quot;</code></td>
        </tr>
        <tr id="&quot;cdc&quot;">
            <td><code>&quot;cdc&quot;</code></td>
        </tr>
        <tr id="&quot;fastboot&quot;">
            <td><code>&quot;fastboot&quot;</code></td>
        </tr>
        <tr id="&quot;rndis&quot;">
            <td><code>&quot;rndis&quot;</code></td>
        </tr>
        <tr id="&quot;test&quot;">
            <td><code>&quot;test&quot;</code></td>
        </tr>
        <tr id="&quot;ums&quot;">
            <td><code>&quot;ums&quot;</code></td>
        </tr>
        <tr id="&quot;vsock_bridge&quot;">
            <td><code>&quot;vsock_bridge&quot;</code></td>
        </tr>
</table>
