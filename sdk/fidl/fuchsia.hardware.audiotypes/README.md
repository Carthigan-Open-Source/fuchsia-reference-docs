<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.audiotypes





## **STRUCTS**

### AudioTypesAudioStreamFormatRange  {#AudioTypesAudioStreamFormatRange data-text="AudioTypesAudioStreamFormatRange"}
*Defined in [fuchsia.hardware.audiotypes/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.audiotypes/audio.fidl;l=22)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AudioTypesAudioStreamFormatRange.sample_formats">
            <td><code>sample_formats</code></td>
            <td>
                <code><a class='link' href='#AudioTypesAudioSampleFormat'>AudioTypesAudioSampleFormat</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AudioTypesAudioStreamFormatRange.min_frames_per_second">
            <td><code>min_frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AudioTypesAudioStreamFormatRange.max_frames_per_second">
            <td><code>max_frames_per_second</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AudioTypesAudioStreamFormatRange.min_channels">
            <td><code>min_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AudioTypesAudioStreamFormatRange.max_channels">
            <td><code>max_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AudioTypesAudioStreamFormatRange.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AudioTypesAudioSampleFormat [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AudioTypesAudioSampleFormat}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audiotypes/audio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.audiotypes/audio.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AudioTypesAudioSampleFormat.BITSTREAM">
            <td><code>BITSTREAM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.EIGHT_BIT">
            <td><code>EIGHT_BIT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.SIXTEEN_BIT">
            <td><code>SIXTEEN_BIT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.TWENTY_BIT_PACKED">
            <td><code>TWENTY_BIT_PACKED</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.TWENTY_FOUR_BIT_PACKED">
            <td><code>TWENTY_FOUR_BIT_PACKED</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.TWENTY_BIT_IN32">
            <td><code>TWENTY_BIT_IN32</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.TWENTY_FOUR_BIT_IN32">
            <td><code>TWENTY_FOUR_BIT_IN32</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.THIRTY_TWO_BIT">
            <td><code>THIRTY_TWO_BIT</code></td>
            <td><code>256</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.THIRTY_TWO_BIT_FLOAT">
            <td><code>THIRTY_TWO_BIT_FLOAT</code></td>
            <td><code>512</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.FLAG_UNSIGNED">
            <td><code>FLAG_UNSIGNED</code></td>
            <td><code>16384</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.FLAG_INVERT_ENDIAN">
            <td><code>FLAG_INVERT_ENDIAN</code></td>
            <td><code>32768</code></td>
            <td>
</td>
        </tr><tr id="AudioTypesAudioSampleFormat.FLAG_MASK">
            <td><code>FLAG_MASK</code></td>
            <td><code>49152</code></td>
            <td>
</td>
        </tr></table>











