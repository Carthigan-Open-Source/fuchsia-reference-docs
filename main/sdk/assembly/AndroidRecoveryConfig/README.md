# AndroidRecoveryConfig

Details of Android recovery if it is selected.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="vertical_margin">
            <td><code>vertical_margin</code></td>
            <td><code>uint16</code></td>
            <td>Vertical margin in pixels applied to the recovery UI. Defaults to 0 when unset.</td>
            <td></td>
        </tr>
        <tr id="touch_screen_enabled">
            <td><code>touch_screen_enabled</code></td>
            <td><code>bool</code></td>
            <td>Enable touch screen input in recovery UI.</td>
            <td></td>
        </tr>
        <tr id="top_margin">
            <td><code>top_margin</code></td>
            <td><code>uint16</code></td>
            <td>Deprecated alias for `vertical_margin`, retained while out-of-tree product configs migrate
from `top_margin`.</td>
            <td></td>
        </tr>
</table>
