# PolicyConfig

Allows the product owner to define the values that the Omaha Client&#x27;s FuchsiaPolicy implementation is configured with.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="startup_delay_seconds">
            <td><code>startup_delay_seconds</code></td>
            <td><code>uint32</code></td>
            <td></td>
            <td>60</td>
        </tr>
        <tr id="retry_delay_seconds">
            <td><code>retry_delay_seconds</code></td>
            <td><code>uint32</code></td>
            <td></td>
            <td>300</td>
        </tr>
        <tr id="periodic_interval_minutes">
            <td><code>periodic_interval_minutes</code></td>
            <td><code>uint32</code></td>
            <td></td>
            <td>60</td>
        </tr>
        <tr id="fuzz_percentage_range">
            <td><code>fuzz_percentage_range</code></td>
            <td><code>uint32</code></td>
            <td></td>
            <td>25</td>
        </tr>
        <tr id="allow_reboot_when_idle">
            <td><code>allow_reboot_when_idle</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td>true</td>
        </tr>
</table>
