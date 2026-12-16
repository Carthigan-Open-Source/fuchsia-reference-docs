<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.images2

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>




## **ENUMS**

### ColorSpace [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ColorSpace data-text="ColorSpace"}
Type: <code>uint32</code>

*Defined in [fuchsia.images2/image_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/image_format.fidl;l=387)*
<p>Expresses the color space used to interpret video pixel values.</p>
<p>This list has a separate entry for each variant of a color space standard.</p>
<p>For this reason, should we ever add support for the RGB variant of 709, for
example, we'd add a separate entry to this list for that variant.  Similarly
for the RGB variants of 2020 or 2100.  Similarly for the YcCbcCrc variant of
2020.  Similarly for the ICtCp variant of 2100.</p>
<p>See ImageFormatIsSupportedColorSpaceForPixelFormat() for whether a
combination of <code>PixelFormat</code> and <code>ColorSpace</code> is potentially supported.</p>
<p>Generally, a <code>ColorSpace</code> is not supported for any <code>PixelFormat</code> whose
bits-per-sample isn't compatible with the color space's spec, nor for any
<code>PixelFormat</code> which is a mismatch in terms of RGB vs. YUV.</p>
<p>The "limited range" in comments below refers to where black and white are
defined to be (and simimlar for chroma), but should not be interpreted as
guaranteeing that there won't be values outside the nominal "limited range".
In other words, "limited range" doesn't necessarily mean there won't be any
values below black or above white, or outside the "limited" chroma range.
For "full range", black is 0 and white is the max possible/permitted numeric
value (and similar for chroma).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ColorSpace.INVALID">
<td><h3 id="ColorSpace.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>0</code></td>
            <td><p>Not a valid color space type.</p>
</td>
        </tr>
        <tr id="ColorSpace.SRGB">
<td><h3 id="ColorSpace.SRGB" class="add-link hide-from-toc">SRGB</h3></td>
            <td><code>1</code></td>
            <td><p>sRGB, gamma transfer function and full range, per spec</p>
</td>
        </tr>
        <tr id="ColorSpace.REC601_NTSC">
<td><h3 id="ColorSpace.REC601_NTSC" class="add-link hide-from-toc">REC601_NTSC</h3></td>
            <td><code>2</code></td>
            <td><p>601 NTSC ("525 line") YCbCr primaries, limited range</p>
</td>
        </tr>
        <tr id="ColorSpace.REC601_NTSC_FULL_RANGE">
<td><h3 id="ColorSpace.REC601_NTSC_FULL_RANGE" class="add-link hide-from-toc">REC601_NTSC_FULL_RANGE</h3></td>
            <td><code>3</code></td>
            <td><p>601 NTSC ("525 line") YCbCr primaries, full range</p>
</td>
        </tr>
        <tr id="ColorSpace.REC601_PAL">
<td><h3 id="ColorSpace.REC601_PAL" class="add-link hide-from-toc">REC601_PAL</h3></td>
            <td><code>4</code></td>
            <td><p>601 PAL ("625 line") YCbCr primaries, limited range</p>
</td>
        </tr>
        <tr id="ColorSpace.REC601_PAL_FULL_RANGE">
<td><h3 id="ColorSpace.REC601_PAL_FULL_RANGE" class="add-link hide-from-toc">REC601_PAL_FULL_RANGE</h3></td>
            <td><code>5</code></td>
            <td><p>601 PAL ("625 line") YCbCr primaries, full range</p>
</td>
        </tr>
        <tr id="ColorSpace.REC709">
<td><h3 id="ColorSpace.REC709" class="add-link hide-from-toc">REC709</h3></td>
            <td><code>6</code></td>
            <td><p>709 YCbCr (not RGB), limited range</p>
</td>
        </tr>
        <tr id="ColorSpace.REC2020">
<td><h3 id="ColorSpace.REC2020" class="add-link hide-from-toc">REC2020</h3></td>
            <td><code>7</code></td>
            <td><p>2020 YCbCr (not RGB, not YcCbcCrc), 10 or 12 bit according to
<code>PixelFormat</code>, with primaries, limited range (not full range), transfer
function ("gamma"), etc all per spec, wide color gamut SDR</p>
</td>
        </tr>
        <tr id="ColorSpace.REC2100">
<td><h3 id="ColorSpace.REC2100" class="add-link hide-from-toc">REC2100</h3></td>
            <td><code>8</code></td>
            <td><p>2100 YCbCr (not RGB, not ICtCp), 10 or 12 bit according to
<code>PixelFormat</code>, BT.2020 primaries (same wide color gamut as REC2020),
limited range (not full range), PQ (aka SMPTE ST 2084) HDR transfer
function (not HLG, not SDR "gamma" used by REC2020 and REC709), wide
color gamut HDR</p>
</td>
        </tr>
        <tr id="ColorSpace.PASSTHROUGH">
<td><h3 id="ColorSpace.PASSTHROUGH" class="add-link hide-from-toc">PASSTHROUGH</h3></td>
            <td><code>9</code></td>
            <td><p>Either the pixel format doesn't represent a color, or it's in an
application-specific colorspace that isn't describable by another entry
in this enum.</p>
</td>
        </tr>
        <tr id="ColorSpace.DO_NOT_CARE">
<td><h3 id="ColorSpace.DO_NOT_CARE" class="add-link hide-from-toc">DO_NOT_CARE</h3></td>
            <td><code>4294967294</code></td>
            <td><p>A client is explicitly indicating that the client does not care which
color space is chosen / used.</p>
</td>
        </tr>
</table>

### PixelFormat [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PixelFormat data-text="PixelFormat"}
Type: <code>uint32</code>

*Defined in [fuchsia.images2/image_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/image_format.fidl;l=173)*
<p>Expresses the manner in which video pixels are encoded.</p>
<p>The ordering of the channels in the format name reflects the actual layout
of the channel.</p>
<p>Each of these values is opinionated re. the color spaces that should be
contained within (in contrast with Vulkan).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PixelFormat.INVALID">
<td><h3 id="PixelFormat.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormat.R8G8B8A8">
<td><h3 id="PixelFormat.R8G8B8A8" class="add-link hide-from-toc">R8G8B8A8</h3></td>
            <td><code>1</code></td>
            <td><p>RGB only, 8 bits per each of R/G/B/A sample</p>
<p>If A is actually X (not set to meaningful values), that can be specified
by settting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present']
to false.</p>
<p>If A is known to be set to meaningful values, that can be specified by
setting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] to
true.</p>
<p>Compatible with VK_FORMAT_R8G8B8A8_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.R8G8B8X8">
<td><h3 id="PixelFormat.R8G8B8X8" class="add-link hide-from-toc">R8G8B8X8</h3></td>
            <td><code>119</code></td>
            <td><p>RGB only, 8 bits per each of R/G/B/X sample</p>
<p>Compatible with VK_FORMAT_R8G8B8A8_UNORM, when treated as opaque.</p>
<p>Deprecated. Use <code>R8G8B8A8</code> with
['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] set to false
instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 24</span> <span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="PixelFormat.B8G8R8A8">
<td><h3 id="PixelFormat.B8G8R8A8" class="add-link hide-from-toc">B8G8R8A8</h3></td>
            <td><code>101</code></td>
            <td><p>32bpp BGRA, 1 plane.  RGB only, 8 bits per each of B/G/R/A sample.</p>
<p>Compatible with VK_FORMAT_B8G8R8A8_UNORM.</p>
<p>If A is actually X (not set to meaningful values), that can be specified
by settting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present']
to false.</p>
<p>If A is known to be set to meaningful values, that can be specified by
setting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] to
true.</p>
<p>In sysmem(1), this is BGRA32.</p>
</td>
        </tr>
        <tr id="PixelFormat.B8G8R8X8">
<td><h3 id="PixelFormat.B8G8R8X8" class="add-link hide-from-toc">B8G8R8X8</h3></td>
            <td><code>120</code></td>
            <td><p>32bpp BGRA, 1 plane.  RGB only, 8 bits per each of B/G/R/X sample.</p>
<p>Compatible with VK_FORMAT_B8G8R8A8_UNORM, when treated as opaque.</p>
<p>Deprecated. Use <code>B8G8R8A8</code> with
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.is_alpha_present'>ImageFormatConstraints.is_alpha_present</a> set to false
instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 24</span> <span class="fidl-attribute fidl-version">Added: 12</span></div>
</td>
        </tr>
        <tr id="PixelFormat.I420">
<td><h3 id="PixelFormat.I420" class="add-link hide-from-toc">I420</h3></td>
            <td><code>102</code></td>
            <td><p>YUV only, 8 bits per Y sample</p>
<p>Compatible with VK_FORMAT_G8_B8_R8_3PLANE_420_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.M420">
<td><h3 id="PixelFormat.M420" class="add-link hide-from-toc">M420</h3></td>
            <td><code>103</code></td>
            <td><p>YUV only, 8 bits per Y sample</p>
<p>Not compatible with any vulkan format.</p>
</td>
        </tr>
        <tr id="PixelFormat.NV12">
<td><h3 id="PixelFormat.NV12" class="add-link hide-from-toc">NV12</h3></td>
            <td><code>104</code></td>
            <td><p>YUV only, 8 bits per Y sample</p>
<p>Compatible with VK_FORMAT_G8_B8R8_2PLANE_420_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.YUY2">
<td><h3 id="PixelFormat.YUY2" class="add-link hide-from-toc">YUY2</h3></td>
            <td><code>105</code></td>
            <td><p>YUV only, 8 bits per Y sample</p>
<p>Compatible with VK_FORMAT_G8B8G8R8_422_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.MJPEG">
<td><h3 id="PixelFormat.MJPEG" class="add-link hide-from-toc">MJPEG</h3></td>
            <td><code>106</code></td>
            <td><p>This value is reserved, and not currently used.</p>
</td>
        </tr>
        <tr id="PixelFormat.YV12">
<td><h3 id="PixelFormat.YV12" class="add-link hide-from-toc">YV12</h3></td>
            <td><code>107</code></td>
            <td><p>YUV only, 8 bits per Y sample</p>
<p>Compatible with VK_FORMAT_G8_B8_R8_3PLANE_420_UNORM. The U plane may be located in either
the B or R plane for the image (and likewise for the V plane); the ordering may be
determined by looking at the members of
<code>VkBufferCollectionPropertiesFUCHSIA.samplerYcbcrConversionComponents</code>.</p>
</td>
        </tr>
        <tr id="PixelFormat.B8G8R8">
<td><h3 id="PixelFormat.B8G8R8" class="add-link hide-from-toc">B8G8R8</h3></td>
            <td><code>108</code></td>
            <td><p>24bpp BGR, 1 plane. RGB only, 8 bits per each of B/G/R sample</p>
<p>Compatible with VK_FORMAT_B8G8R8_UNORM.</p>
<p>In sysmem(1), this is BGR24.</p>
</td>
        </tr>
        <tr id="PixelFormat.R5G6B5">
<td><h3 id="PixelFormat.R5G6B5" class="add-link hide-from-toc">R5G6B5</h3></td>
            <td><code>109</code></td>
            <td><p>16bpp RGB, 1 plane. 5 bits R, 6 bits G, 5 bits B</p>
<p>Compatible with VK_FORMAT_R5G6B5_UNORM_PACK16.</p>
<p>In sysmem(1), this is RGB565.</p>
</td>
        </tr>
        <tr id="PixelFormat.R3G3B2">
<td><h3 id="PixelFormat.R3G3B2" class="add-link hide-from-toc">R3G3B2</h3></td>
            <td><code>110</code></td>
            <td><p>8bpp RGB, 1 plane. 3 bits R, 3 bits G, 2 bits B</p>
<p>Not compatible with any vulkan format.</p>
<p>In sysmem(1), this is RGB332.</p>
</td>
        </tr>
        <tr id="PixelFormat.R2G2B2X2">
<td><h3 id="PixelFormat.R2G2B2X2" class="add-link hide-from-toc">R2G2B2X2</h3></td>
            <td><code>111</code></td>
            <td><p>8bpp RGB, 1 plane. 2 bits R, 2 bits G, 2 bits B</p>
<p>Not compatible with any vulkan format.</p>
<p>If X is actually X (not set to meaningful values), that can be specified
by settting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present']
to false.</p>
<p>If X is known to be set to meaningful values, that can be specified by
setting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] to
true.</p>
<p>In sysmem(1), this is RGB2220.</p>
</td>
        </tr>
        <tr id="PixelFormat.L8">
<td><h3 id="PixelFormat.L8" class="add-link hide-from-toc">L8</h3></td>
            <td><code>112</code></td>
            <td><p>8bpp, Luminance-only (red, green and blue have identical values.)</p>
<p>Compatible with VK_FORMAT_R8_UNORM.</p>
<p>Most clients will prefer to use R8 instead.</p>
</td>
        </tr>
        <tr id="PixelFormat.R8">
<td><h3 id="PixelFormat.R8" class="add-link hide-from-toc">R8</h3></td>
            <td><code>113</code></td>
            <td><p>8bpp, Red-only (Green and Blue are to be interpreted as 0).</p>
<p>Compatible with VK_FORMAT_R8_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.R8G8">
<td><h3 id="PixelFormat.R8G8" class="add-link hide-from-toc">R8G8</h3></td>
            <td><code>114</code></td>
            <td><p>16bpp RG, 1 plane. 8 bits R, 8 bits G.</p>
<p>Compatible with VK_FORMAT_R8G8_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.A2R10G10B10">
<td><h3 id="PixelFormat.A2R10G10B10" class="add-link hide-from-toc">A2R10G10B10</h3></td>
            <td><code>115</code></td>
            <td><p>32bpp RGBA, 1 plane. 2 bits A, 10 bits R/G/B.</p>
<p>If A is actually X (not set to meaningful values), that can be specified
by settting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present']
to false.</p>
<p>If A is known to be set to meaningful values, that can be specified by
setting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] to
true.</p>
<p>Compatible with VK_FORMAT_A2R10G10B10_UNORM_PACK32.</p>
</td>
        </tr>
        <tr id="PixelFormat.A2B10G10R10">
<td><h3 id="PixelFormat.A2B10G10R10" class="add-link hide-from-toc">A2B10G10R10</h3></td>
            <td><code>116</code></td>
            <td><p>32bpp BGRA, 1 plane. 2 bits A, 10 bits R/G/B.</p>
<p>If A is actually X (not set to meaningful values), that can be specified
by settting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present']
to false.</p>
<p>If A is known to be set to meaningful values, that can be specified by
setting ['fuchsia.sysmem2/ImageFormatConstraints.is_alpha_present'] to
true.</p>
<p>Compatible with VK_FORMAT_A2B10G10R10_UNORM_PACK32.</p>
</td>
        </tr>
        <tr id="PixelFormat.P010">
<td><h3 id="PixelFormat.P010" class="add-link hide-from-toc">P010</h3></td>
            <td><code>117</code></td>
            <td><p>YUV only, 16 bits per Y sample</p>
<p>This is like NV12 but with 16 bit samples that have the bottom 6 bits of
each sample set to zero and/or ignored. The endianess of each 16 bit
sample is host endian-ness (LE on LE system, BE on BE system). The CbCr
plane has 16 bit Cb first, then 16 bit Cr, interleaved Cb Cr Cb Cr etc.</p>
<p>Compatible with VK_FORMAT_G10X6_B10X6R10X6_2PLANE_420_UNORM_3PACK16.</p>
</td>
        </tr>
        <tr id="PixelFormat.R8G8B8">
<td><h3 id="PixelFormat.R8G8B8" class="add-link hide-from-toc">R8G8B8</h3></td>
            <td><code>118</code></td>
            <td><p>24bpp RGB, 1 plane. RGB only, 8 bits per each of R/G/B sample</p>
<p>Compatible with VK_FORMAT_R8G8B8_UNORM.</p>
</td>
        </tr>
        <tr id="PixelFormat.R16">
<td><h3 id="PixelFormat.R16" class="add-link hide-from-toc">R16</h3></td>
            <td><code>121</code></td>
            <td><p>16bpp, 1 plane, single 16-bit unsigned little-endian channel.</p>
<p>When interpreted as RGB, this is Red-only (Green and Blue are
interpreted as 0), matching <code>R8</code> (as distinct from <code>L8</code>).</p>
<p>Compatible with VK_FORMAT_R16_UNORM / DRM_FORMAT_R16.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="PixelFormat.DO_NOT_CARE">
<td><h3 id="PixelFormat.DO_NOT_CARE" class="add-link hide-from-toc">DO_NOT_CARE</h3></td>
            <td><code>4294967294</code></td>
            <td><p>A client is explicitly indicating that the client does not care which
pixel format is chosen / used.  When setting this value, the client must
not set <code>pixel_format_modifier</code>.</p>
</td>
        </tr>
</table>

### PixelFormatModifier [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PixelFormatModifier data-text="PixelFormatModifier"}
Type: <code>uint64</code>

*Defined in [fuchsia.images2/format_modifier.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=41)*
<p>The upper 8 bits are a vendor code. The lower 56 bits are vendor-defined.</p>
<p>The defined <code>PixelFormatModifier</code> values are specific, complete, and valid
values (except for <code>INVALID</code> and <code>DO_NOT_CARE</code> which have their own
meanings).</p>
<p>Some other valid or potentially-valid <code>pixel_format_modifier</code> values are not
defined as a <code>PixelFormatModifier</code> value, typically because the value isn't
used in practice (or potentially is newly used but not yet defined in
<code>PixelFormatModifier</code>). It is permitted to specify such a value as a
<code>PixelFormatModifier</code> value in a <code>pixel_format_modifier</code> field, despite the
lack of corresponding defined <code>PixelFormatModifier</code> value. If such a value
is used outside test code, please consider adding it as a defined value in
<code>PixelFormatModifier</code>. All such values must conform to the upper 8 bits
vendor code (don't define/use values outside the/an appropriate vendor
code).</p>
<p>The separately-defined <code>FORMAT_MODIFIER_&#42;</code> uint64 values are vendor-specific
bit field values, not complete valid values on their own. These uint64
values can be used to help create or interpret a <code>PixelFormatModifier</code> value
in terms of vendor-specific bitfields.</p>
<p>When the <code>pixel_format_modifier</code> is set to a supported value (excluding
<code>DO_NOT_CARE</code>, <code>INVALID</code>, <code>LINEAR</code>), the arrangement of pixel data otherwise
specified by the <code>pixel_format</code> field is "modified", typically to allow for
some combination of tiling, compression (typically lossless, typically for
memory bandwidth reduction not framebuffer size reduction), transaction
elimination, dirt tracking, but typically not modifying the bit depth of the
<code>pixel_format</code>. In some cases there's a per-image or per-tile header
involved, or similar. The <code>pixel_format</code> field often still needs to be set
to a valid supported value that works in combination with the
<code>pixel_format_modifier</code>, and that <code>pixel_format</code> value can also contribute
to the overall meaning of the <code>ImageFormat</code>. In other words, the "modifier"
part of the name is more accurate than "override" would be.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PixelFormatModifier.DO_NOT_CARE">
<td><h3 id="PixelFormatModifier.DO_NOT_CARE" class="add-link hide-from-toc">DO_NOT_CARE</h3></td>
            <td><code>72057594037927934</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INVALID">
<td><h3 id="PixelFormatModifier.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>72057594037927935</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.LINEAR">
<td><h3 id="PixelFormatModifier.LINEAR" class="add-link hide-from-toc">LINEAR</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INTEL_I915_X_TILED">
<td><h3 id="PixelFormatModifier.INTEL_I915_X_TILED" class="add-link hide-from-toc">INTEL_I915_X_TILED</h3></td>
            <td><code>72057594037927937</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INTEL_I915_Y_TILED">
<td><h3 id="PixelFormatModifier.INTEL_I915_Y_TILED" class="add-link hide-from-toc">INTEL_I915_Y_TILED</h3></td>
            <td><code>72057594037927938</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INTEL_I915_YF_TILED">
<td><h3 id="PixelFormatModifier.INTEL_I915_YF_TILED" class="add-link hide-from-toc">INTEL_I915_YF_TILED</h3></td>
            <td><code>72057594037927939</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INTEL_I915_Y_TILED_CCS">
<td><h3 id="PixelFormatModifier.INTEL_I915_Y_TILED_CCS" class="add-link hide-from-toc">INTEL_I915_Y_TILED_CCS</h3></td>
            <td><code>72057594054705154</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.INTEL_I915_YF_TILED_CCS">
<td><h3 id="PixelFormatModifier.INTEL_I915_YF_TILED_CCS" class="add-link hide-from-toc">INTEL_I915_YF_TILED_CCS</h3></td>
            <td><code>72057594054705155</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16" class="add-link hide-from-toc">ARM_AFBC_16X16</h3></td>
            <td><code>576460752303423489</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_32X8">
<td><h3 id="PixelFormatModifier.ARM_AFBC_32X8" class="add-link hide-from-toc">ARM_AFBC_32X8</h3></td>
            <td><code>576460752303423490</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_LINEAR_TE">
<td><h3 id="PixelFormatModifier.ARM_LINEAR_TE" class="add-link hide-from-toc">ARM_LINEAR_TE</h3></td>
            <td><code>576460752303427584</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_TE">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_TE" class="add-link hide-from-toc">ARM_AFBC_16X16_TE</h3></td>
            <td><code>576460752303427585</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_32X8_TE">
<td><h3 id="PixelFormatModifier.ARM_AFBC_32X8_TE" class="add-link hide-from-toc">ARM_AFBC_32X8_TE</h3></td>
            <td><code>576460752303427586</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_YUV_TILED_HEADER">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_YUV_TILED_HEADER" class="add-link hide-from-toc">ARM_AFBC_16X16_YUV_TILED_HEADER</h3></td>
            <td><code>576460752303431697</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV" class="add-link hide-from-toc">ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV</h3></td>
            <td><code>576460752303423601</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE" class="add-link hide-from-toc">ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE</h3></td>
            <td><code>576460752303427697</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TILED_HEADER">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TILED_HEADER" class="add-link hide-from-toc">ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TILED_HEADER</h3></td>
            <td><code>576460752303431793</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE_TILED_HEADER">
<td><h3 id="PixelFormatModifier.ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE_TILED_HEADER" class="add-link hide-from-toc">ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE_TILED_HEADER</h3></td>
            <td><code>576460752303435889</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.GOOGLE_GOLDFISH_OPTIMAL">
<td><h3 id="PixelFormatModifier.GOOGLE_GOLDFISH_OPTIMAL" class="add-link hide-from-toc">GOOGLE_GOLDFISH_OPTIMAL</h3></td>
            <td><code>7421932185906577409</code></td>
            <td></td>
        </tr>
        <tr id="PixelFormatModifier.PVR_FBCDC_8X8_V14">
<td><h3 id="PixelFormatModifier.PVR_FBCDC_8X8_V14" class="add-link hide-from-toc">PVR_FBCDC_8X8_V14</h3></td>
            <td><code>10520408729537478690</code></td>
            <td><p>PowerVR Framebuffer Compression (FBCDC / PVRIC) 8x8 tile, V14 (FBCDC v4/v5).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
        <tr id="PixelFormatModifier.PVR_FBCDC_16X4_V14">
<td><h3 id="PixelFormatModifier.PVR_FBCDC_16X4_V14" class="add-link hide-from-toc">PVR_FBCDC_16X4_V14</h3></td>
            <td><code>10520408729537478695</code></td>
            <td><p>PowerVR Framebuffer Compression (FBCDC / PVRIC) 16x4 tile, V14 (FBCDC v4/v5).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
</table>


## **TABLES**

### ImageFormat  {#ImageFormat data-text="ImageFormat"}


*Defined in [fuchsia.images2/image_format.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/image_format.fidl;l=10)*
<p>Describes the format of images.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ImageFormat.pixel_format">
<td><h3 id="ImageFormat.pixel_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>Describes the manner in which pixels are encoded.</p>
</td>
        </tr>
        <tr id="ImageFormat.pixel_format_modifier">
<td><h3 id="ImageFormat.pixel_format_modifier" class="add-link hide-from-toc">2</h3></td>
            <td><code>pixel_format_modifier</code></td>
            <td>
                <code><a class='link' href='#PixelFormatModifier'>PixelFormatModifier</a></code>
            </td>
            <td><p>Vendor-specific pixel format modifier. See format_modifier.fidl.</p>
</td>
        </tr>
        <tr id="ImageFormat.color_space">
<td><h3 id="ImageFormat.color_space" class="add-link hide-from-toc">3</h3></td>
            <td><code>color_space</code></td>
            <td>
                <code><a class='link' href='#ColorSpace'>ColorSpace</a></code>
            </td>
            <td><p>Indicates the color space used to interpret pixel values.</p>
</td>
        </tr>
        <tr id="ImageFormat.size">
<td><h3 id="ImageFormat.size" class="add-link hide-from-toc">4</h3></td>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The size of the image in pixels.</p>
<p>See also <code>bytes_per_row</code> which is also necessary (along with <code>size</code>) to
find where each pixel's data is within a buffer.</p>
<p>Not all of the addressable pixel positions in the buffer are necessarily
populated with valid pixel data. See <code>valid_size</code> for the
potentially-smaller rectangle of valid pixels.</p>
<p>The right and bottom of the image may have some valid pixels which are
not to be displayed.  See <code>display_rect</code>.</p>
</td>
        </tr>
        <tr id="ImageFormat.bytes_per_row">
<td><h3 id="ImageFormat.bytes_per_row" class="add-link hide-from-toc">5</h3></td>
            <td><code>bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of bytes per row in plane 0 (for multi-plane YUV formats, the Y
plane).</p>
<p>This field is required whenever image layout (<code>ImageFormatImageSize</code>,
<code>ImageFormatPlaneByteOffset</code>, or <code>ImageFormatPlaneRowBytes</code>) is queried,
for both linear and non-linear formats. Callers constructing an
<code>ImageFormat</code> from sysmem constraints should populate it via
<code>ImageConstraintsToFormat</code> / <code>ImageFormatMinimumRowBytes</code> (or
<code>constraints_to_image_format</code> / <code>minimum_row_bytes</code> in Rust).</p>
<p>For <code>PixelFormatModifier.LINEAR</code> (as well as modifiers whose plane 0 is
linear, such as <code>ARM_LINEAR_TE</code> and <code>GOOGLE_GOLDFISH_OPTIMAL</code>), this is
the byte offset from the start of row N of plane 0 to the start of row
N+1 of plane 0, and must be &gt;= the "stride bytes per width pixel" times
<code>size.width</code>. If equal, there is no padding at the end of each row of
pixels; if greater, the difference is the per-row padding in bytes.</p>
<p>For tiled or block-compressed modifiers (<code>INTEL_I915_&#42;_TILED&#42;</code>,
<code>PVR_FBCDC_&#42;</code>, <code>ARM_AFBC_&#42;</code>), this is the byte stride of one uncompressed
pixel row of the linearized plane 0 surface, aligned up to a multiple of
the format's tile/block row-byte width (<code>ImageFormatRowBytesMinDivisor</code>),
must be &gt;= <code>size.width</code> times "stride bytes per width pixel" rounded up
to <code>ImageFormatRowBytesMinDivisor</code>, and determines the horizontal
tile/block count in <code>image-format</code> layout calculations. Converting sysmem
<code>ImageFormatConstraints</code> to an <code>ImageFormat</code> via the <code>image-format</code>
library's <code>ImageConstraintsToFormat</code> (C++) or
<code>constraints_to_image_format</code> (Rust) utility function fills out this
field for callers. Note that ARM AFBC hardware unpackers configure
surface dimensions from <code>size</code> without a separate compressed row-stride
register, so AFBC producers and consumers should not pad <code>bytes_per_row</code>
beyond the row byte width implied by the block/tiled-header-aligned
<code>size.width</code> (4 bytes per pixel times aligned <code>size.width</code>, as produced
by <code>ImageConstraintsToFormat</code> / <code>constraints_to_image_format</code> when row
constraints do not add extra padding).</p>
<p>This is not "row stride in pixels", nor is it "per-pixel stride" (which
themselves are two different things both distinct from bytes_per_row).</p>
<p>The number in this field is also known as the "row stride in bytes",
"line to line offset in bytes", "row to row offset in bytes", and other
variants of these names, sometimes just "stride", but only when
understood to be in bytes.</p>
<p>Regarding "row stride in pixels" vs <code>bytes_per_row</code>, as an example, it's
not uncommon for BGR24 (3 bytes per pixel) to have some padding at the
end of each row so that each row of pixels starts at a 4 byte aligned
offset from the start of the image. That padding's size is not
necessarily divisible by the size in bytes of a pixel ("stride bytes per
width pixel"), so we indicate the padding using this field rather than
trying to incorporate the padding as a larger "fake" <code>size.width</code>.</p>
</td>
        </tr>
        <tr id="ImageFormat.display_rect">
<td><h3 id="ImageFormat.display_rect" class="add-link hide-from-toc">6</h3></td>
            <td><code>display_rect</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectU'>RectU</a></code>
            </td>
            <td><p>The rect within a frame that's for display. This is the location and
size in pixels of the rectangle of pixels that should be displayed, when
displaying the "whole image" in a UI display sense.</p>
<p>The <code>x</code> + <code>width</code> must be &lt;= <code>size.width</code>, and the <code>y</code> + <code>height</code> must
be &lt;= <code>size.height</code>.</p>
<p>For output from a video decoder, pixels outside the display_rect are
never to be displayed (outside of test programs), but must be preserved
for correct decoder function.  The <code>display_rect</code> will always fall
within the rect starting at (0, 0) and having <code>valid_size</code> size, when
<code>valid_size</code> is set.  In other words, <code>display_rect</code> is a subset (not
necessarily a proper subset) of <code>valid_size</code>, and <code>valid_size</code> is a
subset (not necessarily a proper subset) of <code>size</code>.</p>
<p>Downstream texture filtering operations should avoid letting any pixel
outside of display_rect influence the visual appearance of any displayed
pixel, to avoid the potential for the right or bottom edge leaking in
arbitrary pixels defined by the decode process but not intended for
display.</p>
<p>Behavior when this field is not set is protocol-specific. In some
protocols, fallback to <code>valid_size</code>, then to <code>size</code> may be implemented.
In others, fallback directly to <code>size</code> may be implemented. In others,
this field must be set or the channel will close.</p>
<p>WARNING: fuchsia.sysmem.Images2 (V1) doesn't handle non-zero x, y, so
any non-zero x, y here (V2) will prevent conversion to V1.  Due to the
rarity of non-zero x, y in practice, even components that have moved to
V2 may in some cases still assume both x and y are 0, until there's a
practical reason to implment and test handling of non-zero x, y.  The
symptom of sending non-zero x, y to a downstream render and/or display
pipeline that assumes 0, 0 will be incorrect display, but not a crash,
since assuming 0, 0 for x, y does not cause reading out of buffer
bounds.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="ImageFormat.valid_size">
<td><h3 id="ImageFormat.valid_size" class="add-link hide-from-toc">7</h3></td>
            <td><code>valid_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>The size of a frame in terms of the number of pixels that have valid
pixel data in terms of video decoding, but not in terms of which pixels
are intended for display.</p>
<p>To convert valid_size into a rect that's directly comparable to
<code>display_rect</code>, one can make a rect with (<code>x</code>: 0, <code>y</code>: 0, <code>width</code>:
<code>valid_size.width</code>, <code>height</code>: <code>valid_size.height</code>).</p>
<p>In the case of a video decoder, <code>valid_size</code> can include some pixels
outside <code>display_rect</code>. The extra pixels are not meant to be displayed,
and may or may not contain any real image data. Typically anything that
looks like real image data in these regions is only an artifact of video
compression and the existence of the remainder of a macroblock which can
be referenced by later frames despite not being within the displayed
region, and not really any additional "real" pixels from the source. The
pixel values in this region are defined by the codec decode process and
must be retained for correct decoder operation. Typically the pixels
inside valid_size but outside display_rect will be up to the size of a
macroblock minus 1. The <code>valid_size</code> is can be useful for testing video
decoders and for certain transcoding scenarios.</p>
</td>
        </tr>
        <tr id="ImageFormat.pixel_aspect_ratio">
<td><h3 id="ImageFormat.pixel_aspect_ratio" class="add-link hide-from-toc">8</h3></td>
            <td><code>pixel_aspect_ratio</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Aspect ratio of a single pixel as the video is intended to be displayed.</p>
<p>For YUV formats, this is the pixel aspect ratio (AKA sample aspect ratio
aka SAR) for the luma (AKA Y) samples.</p>
<p>Producers should ensure the width and height values are relatively prime
by reducing the fraction (dividing both by GCF) if necessary.</p>
<p>A consumer should interpret this field being un-set as an unknown pixel
aspect ratio.  A default of 1:1 can be appropriate in some cases, but a
consumer may determine the actual pixel aspect ratio by OOB means.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="FORMAT_MODIFIER_ARM_BCH_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=190">FORMAT_MODIFIER_ARM_BCH_BIT</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_ARM_SPARSE_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=188">FORMAT_MODIFIER_ARM_SPARSE_BIT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_ARM_SPLIT_BLOCK_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=186">FORMAT_MODIFIER_ARM_SPLIT_BLOCK_BIT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_ARM_TE_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=192">FORMAT_MODIFIER_ARM_TE_BIT</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_ARM_TILED_HEADER_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=194">FORMAT_MODIFIER_ARM_TILED_HEADER_BIT</a></td>
                <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_ARM_YUV_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=184">FORMAT_MODIFIER_ARM_YUV_BIT</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="FORMAT_MODIFIER_INTEL_CCS_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=168">FORMAT_MODIFIER_INTEL_CCS_BIT</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Format has a color control surface after the tile data</p>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_ALLWINNER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=131">FORMAT_MODIFIER_VENDOR_ALLWINNER</a></td>
                <td>
                    <code>648518346341351424</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_AMD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=117">FORMAT_MODIFIER_VENDOR_AMD</a></td>
                <td>
                    <code>144115188075855872</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_AMLOGIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=133">FORMAT_MODIFIER_VENDOR_AMLOGIC</a></td>
                <td>
                    <code>720575940379279360</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_ARM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=129">FORMAT_MODIFIER_VENDOR_ARM</a></td>
                <td>
                    <code>576460752303423488</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_BROADCOM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=127">FORMAT_MODIFIER_VENDOR_BROADCOM</a></td>
                <td>
                    <code>504403158265495552</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_GOOGLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=142">FORMAT_MODIFIER_VENDOR_GOOGLE</a></td>
                <td>
                    <code>7421932185906577408</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_INTEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=115">FORMAT_MODIFIER_VENDOR_INTEL</a></td>
                <td>
                    <code>72057594037927936</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_NVIDIA">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=119">FORMAT_MODIFIER_VENDOR_NVIDIA</a></td>
                <td>
                    <code>216172782113783808</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_PVR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=145">FORMAT_MODIFIER_VENDOR_PVR</a></td>
                <td>
                    <code>10520408729537478656</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 33</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_QCOM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=123">FORMAT_MODIFIER_VENDOR_QCOM</a></td>
                <td>
                    <code>360287970189639680</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_SAMSUNG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=121">FORMAT_MODIFIER_VENDOR_SAMSUNG</a></td>
                <td>
                    <code>288230376151711744</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="FORMAT_MODIFIER_VENDOR_VIVANTE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.images2/format_modifier.fidl;l=125">FORMAT_MODIFIER_VENDOR_VIVANTE</a></td>
                <td>
                    <code>432345564227567616</code>
                </td>
                <td><code>uint64</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
</table>
