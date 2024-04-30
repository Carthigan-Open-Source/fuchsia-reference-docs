# TimekeeperConfig

Platform configuration options for the input area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="time_source_endpoint_url">
            <td><code>time_source_endpoint_url</code></td>
            <td><code>string</code></td>
            <td>The endpoint URL for querying time information. The HTTPS time source uses the time reported in HTTPS responses to estimate current time. None of the other approaches such as NTP are acceptable for Fuchsia products in general.</td>
            <td></td>
        </tr>
        <tr id="rtc_is_read_only">
            <td><code>rtc_is_read_only</code></td>
            <td><code>bool</code></td>
            <td>If set, the device&#x27;s real time clock is only ever read from, but not written to.</td>
            <td></td>
        </tr>
        <tr id="first_sampling_delay_sec">
            <td><code>first_sampling_delay_sec</code></td>
            <td><code>int64</code></td>
            <td>The time to wait before sampling the time source for the first time, expressed in seconds.</td>
            <td>0</td>
        </tr>
        <tr id="back_off_time_between_pull_samples_sec">
            <td><code>back_off_time_between_pull_samples_sec</code></td>
            <td><code>int64</code></td>
            <td>The time to wait until retrying to sample the pull time source, expressed in seconds.</td>
            <td>0</td>
        </tr>
</table>
