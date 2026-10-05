# AudioGatewayEnabledConfig

HFP Audio Gateway Features
See HFP v1.9 Page 100 for details.
Features not included are disabled by default, with the exception of the following which are
always enabled:
 - Enhanced Call Status
 - Extended Error Result Codes
 - Codec Negotiation
 - HF Indicators
 - eSCO S4

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="three_way_calling">
            <td><code>three_way_calling</code></td>
            <td><code>bool</code></td>
            <td>Enable management of of several concurrent calls.</td>
            <td></td>
        </tr>
        <tr id="reject_incoming_call">
            <td><code>reject_incoming_call</code></td>
            <td><code>bool</code></td>
            <td>Enable the reject incoming call feature.</td>
            <td></td>
        </tr>
        <tr id="enhanced_call_control">
            <td><code>enhanced_call_control</code></td>
            <td><code>bool</code></td>
            <td>Enabled enhanced call controls (private mode & release specified call index procedures).</td>
            <td></td>
        </tr>
        <tr id="echo_canceling_and_noise_reduction">
            <td><code>echo_canceling_and_noise_reduction</code></td>
            <td><code>bool</code></td>
            <td>Enable echo canceling and/or noise reduction functionality.</td>
            <td></td>
        </tr>
        <tr id="attach_phone_number_voice_tag">
            <td><code>attach_phone_number_voice_tag</code></td>
            <td><code>bool</code></td>
            <td>Enable the voice tag association feature.</td>
            <td></td>
        </tr>
</table>
