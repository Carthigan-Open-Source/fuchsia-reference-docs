# VirtualAudioConfig

Configuration for virtual audio drivers (`virtual-audio` /
`virtual-audio-legacy`) and CLI utils.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="tools">
            <td><code>tools</code></td>
            <td><code>bool</code></td>
            <td>Whether to include the corresponding CLI utilities
(`virtual_audio_util` and `virtual_audio_legacy_util`).</td>
            <td></td>
        </tr>
        <tr id="modern">
            <td><code>modern</code></td>
            <td><code>\[bool]</code></td>
            <td>Whether to include modern virtual audio driver (`virtual-audio`).
If omitted in JSON, this defaults to `!legacy` (i.e., true if legacy
is false, false if legacy is true).</td>
            <td></td>
        </tr>
        <tr id="legacy">
            <td><code>legacy</code></td>
            <td><code>bool</code></td>
            <td>Whether to include legacy virtual audio driver (`virtual-audio-legacy`).</td>
            <td></td>
        </tr>
</table>
