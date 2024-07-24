# software_delivery

A representative struct of all the configurable details of the software delivery system made available to a product owner

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="update_checker">
            <td><code>update_checker</code></td>
            <td><code><a class='link' href="../UpdateChecker">UpdateChecker</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="tuf_config_paths">
            <td><code>tuf_config_paths</code></td>
            <td><code>Vec<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="policy">
            <td><code>policy</code></td>
            <td><code><a class='link' href="../PolicyLabels">PolicyLabels</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="on_verification_failure">
            <td><code>on_verification_failure</code></td>
            <td><code><a class='link' href="../VerificationFailureAction">VerificationFailureAction</code></td>
            <td></td>
            <td>reboot</td>
        </tr>
        <tr id="include_configurator">
            <td><code>include_configurator</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="health_checks">
            <td><code>health_checks</code></td>
            <td><code><a class='link' href="../HealthChecks">HealthChecks</code></td>
            <td></td>
            <td>\[object]</td>
        </tr>
</table>
