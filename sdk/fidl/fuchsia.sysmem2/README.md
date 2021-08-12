<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.sysmem2



## **PROTOCOLS**

## Heap {#Heap}
*Defined in [fuchsia.sysmem2/heap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/heap.fidl;l=34)*

<p>Manages resources on a specific sysmem heap.</p>


### AllocateVmo {#Heap.AllocateVmo}

<p>Request a new memory allocation of <code>size</code> on heap.
For heaps which don't permit CPU access to the buffer data, this
will create a VMO with an official size, but which never has any
physical pages.  For such heaps, the VMO is effectively used as
an opaque buffer identifier.</p>
<p>Heaps should defer allocation of any associated resources until
CreateResource(), because the caller of AllocateVmo() may simply
delete the returned VMO with no further notification to the heap.
In contrast, after CreateResource(), the caller guarantees that
DestroyResource() or heap channel closure will occur.</p>
<p>The caller guarantees that CreateResource() will be called prior
to the returned VMO or any associated child VMO being used.</p>


#### Request {#Heap.AllocateVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Heap.AllocateVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

### CreateResource {#Heap.CreateResource}

<p>Create resources and associate heap-specific resources with the
passed-in VMO. Resources can be hardware specific and their
lifetime don't have to be tied to <code>vmo</code>. <code>vmo</code> must be a VMO
(or a direct or indirect child of a VMO) acquired through a call
to AllocateVmo method above.  If the passed-in vmo is a child VMO,
its size must match the size of the parent VMO created by
AllocateVmo().  For heaps that permit CPU access, the passed-in
VMO must not have a copy-on-write relationship with the parent
VMO, but rather a pass-through relationship. Successful return
status indicate that Heap has established a mapping between
VMO and hardware specific resources.</p>
<p>The returned id must be passed to DestroyResource() later when
resources associated with VMO are no longer needed, unless the
heap channel closes first.</p>
<p>The heap must not own/keep a handle to VMO, or any derived child
VMO, or any VMAR mapping to VMO, as any of those would keep VMO
alive beyond all sysmem participant usages of the vmo; instead
the heap can get the vmo's koid for the heap's mapping.</p>


#### Request {#Heap.CreateResource_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>buffer_settings</code></td>
            <td>
                <code><a class='link' href='#SingleBufferSettings'>SingleBufferSettings</a></code>
            </td>
        </tr></table>


#### Response {#Heap.CreateResource_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### DestroyResource {#Heap.DestroyResource}

<p>Destroy previously created resources.</p>


#### Request {#Heap.DestroyResource_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Heap.DestroyResource_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnRegister {#Heap.OnRegister}

<p>This event is triggered when the Heap is registered. Properties
of this Heap will be sent to the sysmem device in the event.</p>
<p>Implementations should guarantee that this event should be sent
immediately when it binds to a channel, and this event should be
triggered only once per Heap instance.</p>




#### Response {#Heap.OnRegister_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#HeapProperties'>HeapProperties</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### CoherencyDomain [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CoherencyDomain}
Type: <code>uint32</code>

*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=217)*

<p>Inaccessible is only for cases where there is no CPU-based access to the
buffers.  A secure_required buffer can still have CoherencyDomain Cpu or
Ram even if the secure_required buffer can only be accessed by the CPU when
the CPU is running in secure mode (or similar).  In contrast, device-local
memory that isn't reachable from the CPU is CoherencyDomain Inaccessible,
even if it's possible to cause a device (physical or virtual) to copy the
data from the Inaccessible buffers to buffers that are visible to the CPU.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CoherencyDomain.CPU">
            <td><code>CPU</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="CoherencyDomain.RAM">
            <td><code>RAM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CoherencyDomain.INACCESSIBLE">
            <td><code>INACCESSIBLE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ColorSpaceType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ColorSpaceType}
Type: <code>uint32</code>

*Defined in [fuchsia.sysmem2/image_formats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/image_formats.fidl;l=156)*

<p>This list has a separate entry for each variant of a color space standard.</p>
<p>For this reason, should we ever add support for the RGB variant of 709, for
example, we'd add a separate entry to this list for that variant.  Similarly
for the RGB variants of 2020 or 2100.  Similarly for the YcCbcCrc variant of
2020.  Similarly for the ICtCp variant of 2100.</p>
<p>A given ColorSpaceType may permit usage with a PixelFormatType(s) that
provides a bits-per-sample that's compatible with the ColorSpaceType's
official spec.  Not all spec-valid combinations are necessarily supported.
See ImageFormatIsSupportedColorSpaceForPixelFormat() for the best-case degree
of support, but a &quot;true&quot; from that function doesn't guarantee that any given
combination of participants will all support the desired combination of
ColorSpaceType and PixelFormatType.</p>
<p>The sysmem service helps find a mutually supported combination and allocate
suitable buffers.</p>
<p>A ColorSpaceType's spec is not implicitly extended to support
outside-the-standard bits-per-sample (R, G, B, or Y sample).  For example,
for 2020 and 2100, 8 bits-per-Y-sample is not supported (by sysmem), because
8 bits-per-Y-sample is not in the spec for 2020 or 2100.  A sysmem
participant that attempts to advertise support for a PixelFormat + ColorSpace
that's non-standard will cause sysmem to reject the combo and fail to
allocate (intentionally, to strongly discourage specifying
insufficiently-defined combos).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ColorSpaceType.INVALID">
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td><p>Not a valid color space type.</p>

</td>
        </tr><tr id="ColorSpaceType.SRGB">
            <td><code>SRGB</code></td>
            <td><code>1</code></td>
            <td><p>sRGB</p>

</td>
        </tr><tr id="ColorSpaceType.REC601_NTSC">
            <td><code>REC601_NTSC</code></td>
            <td><code>2</code></td>
            <td><p>601 NTSC (&quot;525 line&quot;) YCbCr primaries, narrow</p>

</td>
        </tr><tr id="ColorSpaceType.REC601_NTSC_FULL_RANGE">
            <td><code>REC601_NTSC_FULL_RANGE</code></td>
            <td><code>3</code></td>
            <td><p>601 NTSC (&quot;525 line&quot;) YCbCr primaries, wide</p>

</td>
        </tr><tr id="ColorSpaceType.REC601_PAL">
            <td><code>REC601_PAL</code></td>
            <td><code>4</code></td>
            <td><p>601 PAL (&quot;625 line&quot;) YCbCr primaries, narrow</p>

</td>
        </tr><tr id="ColorSpaceType.REC601_PAL_FULL_RANGE">
            <td><code>REC601_PAL_FULL_RANGE</code></td>
            <td><code>5</code></td>
            <td><p>601 PAL (&quot;625 line&quot;) YCbCr primaries, wide</p>

</td>
        </tr><tr id="ColorSpaceType.REC709">
            <td><code>REC709</code></td>
            <td><code>6</code></td>
            <td><p>709 YCbCr (not RGB)</p>

</td>
        </tr><tr id="ColorSpaceType.REC2020">
            <td><code>REC2020</code></td>
            <td><code>7</code></td>
            <td><p>2020 YCbCr (not RGB, not YcCbcCrc)</p>

</td>
        </tr><tr id="ColorSpaceType.REC2100">
            <td><code>REC2100</code></td>
            <td><code>8</code></td>
            <td><p>2100 YCbCr (not RGB, not ICtCp)</p>

</td>
        </tr></table>

### HeapType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HeapType}
Type: <code>uint64</code>

*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=160)*

<p>Known heap types.
Device specific types should have bit 60 set. Top order bit is reserved
and should not be set.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HeapType.SYSTEM_RAM">
            <td><code>SYSTEM_RAM</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="HeapType.AMLOGIC_SECURE">
            <td><code>AMLOGIC_SECURE</code></td>
            <td><code>1152921504606912512</code></td>
            <td><p>Heap used for amlogic protected memory.</p>

</td>
        </tr><tr id="HeapType.AMLOGIC_SECURE_VDEC">
            <td><code>AMLOGIC_SECURE_VDEC</code></td>
            <td><code>1152921504606912513</code></td>
            <td><p>Heap used for amlogic protected memory between decrypt and video decode.</p>

</td>
        </tr><tr id="HeapType.GOLDFISH_DEVICE_LOCAL">
            <td><code>GOLDFISH_DEVICE_LOCAL</code></td>
            <td><code>1152921504606978048</code></td>
            <td><p>Heap used by goldfish vulkan for device-local memory.</p>

</td>
        </tr><tr id="HeapType.GOLDFISH_HOST_VISIBLE">
            <td><code>GOLDFISH_HOST_VISIBLE</code></td>
            <td><code>1152921504606978049</code></td>
            <td><p>Heap used by goldfish vulkan for host-visible memory.</p>

</td>
        </tr><tr id="HeapType.FRAMEBUFFER">
            <td><code>FRAMEBUFFER</code></td>
            <td><code>1152921504607043585</code></td>
            <td><p>Heap used for display framebuffer. This is used by display drivers
limited to a single framebuffer located at a specific physical address.
The framebuffer heap makes it possible to create buffer collections
for the framebuffer and enables sysmem support in these drivers.</p>

</td>
        </tr></table>

### PixelFormatType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PixelFormatType}
Type: <code>uint32</code>

*Defined in [fuchsia.sysmem2/image_formats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/image_formats.fidl;l=40)*

<p>The ordering of the channels in the format name reflects the actual layout
of the channel.</p>
<p>Each of these values is opinionated re. the color spaces that should be
contained within (in contrast with Vulkan).</p>
<p>This should be kept in sync with fuchsia.sysmem.PixelFormatType.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PixelFormatType.INVALID">
            <td><code>INVALID</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PixelFormatType.R8G8B8A8">
            <td><code>R8G8B8A8</code></td>
            <td><code>1</code></td>
            <td><p>RGB only, 8 bits per each of R/G/B/A sample
Compatible with VK_FORMAT_R8G8B8A8_UNORM.
Compatible with ZX_PIXEL_FORMAT_ABGR_8888 and ZX_PIXEL_FORMAT_BGR_x8888.</p>

</td>
        </tr><tr id="PixelFormatType.BGRA32">
            <td><code>BGRA32</code></td>
            <td><code>101</code></td>
            <td><p>32bpp BGRA, 1 plane.  RGB only, 8 bits per each of B/G/R/A sample.
Compatible with VK_FORMAT_B8G8R8A8_UNORM.
Compatible with ZX_PIXEL_FORMAT_RGB_x888 and ZX_PIXEL_FORMAT_ARGB_8888.</p>

</td>
        </tr><tr id="PixelFormatType.I420">
            <td><code>I420</code></td>
            <td><code>102</code></td>
            <td><p>YUV only, 8 bits per Y sample
Compatible with VK_FORMAT_G8_B8_R8_3PLANE_420_UNORM.</p>

</td>
        </tr><tr id="PixelFormatType.M420">
            <td><code>M420</code></td>
            <td><code>103</code></td>
            <td><p>YUV only, 8 bits per Y sample
Not compatible with any vulkan format.</p>

</td>
        </tr><tr id="PixelFormatType.NV12">
            <td><code>NV12</code></td>
            <td><code>104</code></td>
            <td><p>YUV only, 8 bits per Y sample
Compatible with VK_FORMAT_G8_B8R8_2PLANE_420_UNORM.
Compatible with ZX_PIXEL_FORMAT_NV12.</p>

</td>
        </tr><tr id="PixelFormatType.YUY2">
            <td><code>YUY2</code></td>
            <td><code>105</code></td>
            <td><p>YUV only, 8 bits per Y sample
Compatible with VK_FORMAT_G8B8G8R8_422_UNORM.</p>

</td>
        </tr><tr id="PixelFormatType.MJPEG">
            <td><code>MJPEG</code></td>
            <td><code>106</code></td>
            <td>
</td>
        </tr><tr id="PixelFormatType.YV12">
            <td><code>YV12</code></td>
            <td><code>107</code></td>
            <td><p>YUV only, 8 bits per Y sample
Compatible with VK_FORMAT_G8_B8_R8_3PLANE_420_UNORM with B and R swizzled.</p>

</td>
        </tr><tr id="PixelFormatType.BGR24">
            <td><code>BGR24</code></td>
            <td><code>108</code></td>
            <td><p>24bpp BGR, 1 plane. RGB only, 8 bits per each of B/G/R sample
Compatible with VK_FORMAT_B8G8R8_UNORM.
Compatible with ZX_PIXEL_FORMAT_RGB_888.</p>

</td>
        </tr><tr id="PixelFormatType.RGB565">
            <td><code>RGB565</code></td>
            <td><code>109</code></td>
            <td><p>16bpp RGB, 1 plane. 5 bits R, 6 bits G, 5 bits B
Compatible with VK_FORMAT_R5G6B5_UNORM_PACK16.
Compatible with ZX_PIXEL_FORMAT_RGB_565.</p>

</td>
        </tr><tr id="PixelFormatType.RGB332">
            <td><code>RGB332</code></td>
            <td><code>110</code></td>
            <td><p>8bpp RGB, 1 plane. 3 bits R, 3 bits G, 2 bits B
Not compatible with any vulkan format.
Compatible with ZX_PIXEL_FORMAT_RGB_332.</p>

</td>
        </tr><tr id="PixelFormatType.RGB2220">
            <td><code>RGB2220</code></td>
            <td><code>111</code></td>
            <td><p>8bpp RGB, 1 plane. 2 bits R, 2 bits G, 2 bits B
Not compatible with any vulkan format.
Compatible with ZX_PIXEL_FORMAT_RGB_2220.</p>

</td>
        </tr><tr id="PixelFormatType.L8">
            <td><code>L8</code></td>
            <td><code>112</code></td>
            <td><p>8bpp, Luminance-only (red, green and blue have identical values.)
Compatible with VK_FORMAT_R8_UNORM.
Compatible with ZX_PIXEL_FORMAT_GRAY_8 and ZX_PIXEL_FORMAT_MONO_8.</p>

</td>
        </tr><tr id="PixelFormatType.R8">
            <td><code>R8</code></td>
            <td><code>113</code></td>
            <td><p>8bpp, Red-only (Green and Blue are to be interpreted as 0).
Compatible with VK_FORMAT_R8_UNORM.</p>

</td>
        </tr><tr id="PixelFormatType.R8G8">
            <td><code>R8G8</code></td>
            <td><code>114</code></td>
            <td><p>16bpp RG, 1 plane. 8 bits R, 8 bits G.
Compatible with VK_FORMAT_R8G8_UNORM.</p>

</td>
        </tr><tr id="PixelFormatType.A2R10G10B10">
            <td><code>A2R10G10B10</code></td>
            <td><code>115</code></td>
            <td><p>32bpp RGBA, 1 plane. 2 bits A, 10 bits R/G/B.
Compatible with VK_FORMAT_A2R10G10B10_UNORM_PACK32.
Compatible with ZX_PIXEL_FORMAT_ARGB_2_10_10_10.</p>

</td>
        </tr><tr id="PixelFormatType.A2B10G10R10">
            <td><code>A2B10G10R10</code></td>
            <td><code>116</code></td>
            <td><p>32bpp BGRA, 1 plane. 2 bits A, 10 bits R/G/B.
Compatible with VK_FORMAT_A2B10G10R10_UNORM_PACK32.
Compatible with ZX_PIXEL_FORMAT_ABGR_2_10_10_10.</p>

</td>
        </tr></table>



## **TABLES**

### BufferCollectionConstraints  {#BufferCollectionConstraints data-text="BufferCollectionConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=26)*

<p>Constraints on BufferCollection parameters.  These constraints can be
specified per-participant.  The sysmem service implements aggregation of
constraints from multiple participants.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BufferCollectionConstraints.usage">
            <td>1</td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='#BufferUsage'>BufferUsage</a></code>
            </td>
            <td><p>The usage is only meant as a hint to help sysmem choose a more optimal
PixelFormat or similar when multiple compatible options exist.</p>
<p>When aggregating BufferCollectionConstraints, these values bitwise-OR.</p>
<p>At least one usage bit must be specified unless the whole
BufferCollectionConstraints is logically null (no fields set).</p>

</td>
        </tr><tr id="BufferCollectionConstraints.min_buffer_count_for_camping">
            <td>2</td>
            <td><code>min_buffer_count_for_camping</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Per-participant minimum number of buffers that are needed for camping
purposes.  A participant should specify a number for min_buffer_count
that's &gt;= the maximum number of buffers that the participant may
concurrently camp on for any non-transient period of time.</p>
<p>For example, a video decoder would specify (at least) the maximum number
of reference frames + 1 frame currently being decoded into.</p>
<p>A participant must not camp on more buffers than specified here (except
very transiently) else processing may get stuck.</p>
<p>When aggregating BufferCollectionConstraints, these values add.</p>
<p>In testing scenarios, camping on more buffers than this for any
significant duration may (ideally will) be flagged as a failure.  In
testing scenarios, the participant may not be provided with more buffers
than this concurrently.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.min_buffer_count_for_dedicated_slack">
            <td>3</td>
            <td><code>min_buffer_count_for_dedicated_slack</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Per-participant minimum number of buffers that are needed for slack
reasons, for better overlap of processing / better performance.</p>
<p>When aggregating BufferCollectionConstraints, these values add.</p>
<p>A participant should typically specify 0 or 1 here - typically 0 is
appropriate if min_buffer_count_for_camping is already enough to keep
the participant busy 100% of the time when the participant is slightly
behind, while 1 can be appropriate if 1 more buffer than strictly needed
for min-camping reasons gives enough slack to stay busy 100% of the time
(when slightly behind, vs. lower % without the extra buffer).</p>
<p>In testing scenarios, this field may be forced to 0, and all
participants are expected to continue to work without getting stuck.  If
a buffer is needed for forward progress reasons, that buffer should be
accounted for in min_buffer_count_for_camping.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.min_buffer_count_for_shared_slack">
            <td>4</td>
            <td><code>min_buffer_count_for_shared_slack</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Similar to min_buffer_count_for_dedicated_slack, except when aggregating
these values max (instead of add).  The value here is not shared with
any participant's min_buffer_count_for_dedicated_slack.</p>
<p>A participant can specify &gt; 0 here if a participant would like to ensure
there's some slack overall, but doesn't need that slack to be dedicated.</p>
<p>The choice whether to use min_buffer_count_for_dedicated_slack or
min_buffer_count_for_shared_slack (or both) will typically be about the
degree to which the extra slack improves performance.</p>
<p>In testing scenarios, this field may be forced to 0, and all
participants are expected to continue to work without getting stuck.  If
a buffer is needed for forward progress reasons, that buffer should be
accounted for in min_buffer_count_for_camping.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.min_buffer_count">
            <td>5</td>
            <td><code>min_buffer_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A particularly-picky participant may unfortunately need to demand a tight
range of buffer_count, or even a specific buffer_count.  This field
should remain 0 unless a participant really must set this field to
constrain the overall BufferCollectionInfo_2.buffer_count.  Any such
participant should still fill out the min_buffer_count_for_* fields.</p>
<p>If this field is un-set, the logical min_buffer_count is 1.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.max_buffer_count">
            <td>6</td>
            <td><code>max_buffer_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A particularly-picky participant may unfortunately need to demand a tight
range of buffer_count, or even a specific buffer_count.  This field
should remain 0 unless a participant really must set this field to
constrain the overall BufferCollectionInfo_2.buffer_count.  Any such
participant should still fill out the min_buffer_count_for_* fields.</p>
<p>If this field is un-set, the logical max_buffer_count is 0xFFFFFFFF.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.buffer_memory_constraints">
            <td>7</td>
            <td><code>buffer_memory_constraints</code></td>
            <td>
                <code><a class='link' href='#BufferMemoryConstraints'>BufferMemoryConstraints</a></code>
            </td>
            <td><p>Optional constraints on BufferCollectionSettings.buffer_settings.</p>
<p>A participant that intends to specify image_format_constraints_count &gt; 1
will typically specify the minimum buffer size implicitly via
image_format_constraints, and possibly specify only the max buffer size
via buffer_memory_constraints.</p>
<p>If un-set, the client is specifying &quot;don't care&quot; re. any buffer memory
constraints.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.image_format_constraints">
            <td>8</td>
            <td><code>image_format_constraints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ImageFormatConstraints'>ImageFormatConstraints</a>&gt;[64]</code>
            </td>
            <td><p>Optional constraints on the image format parameters of an image stored
in a buffer of the BufferCollection.  This includes pixel format and
image layout.  These constraints are per-pixel-format, so more than one
is permitted. Entries in the list must have unique pixel_formats.</p>
<p>When aggregating, only pixel formats that are specified by all
particpants with non-zero image_format_constraints_count (and non-Null)
BufferCollectionConstraints) are retained.</p>
<p>un-set means no image format constraints.  set but zero length is an
error.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.need_clear_aux_buffers_for_secure">
            <td>9</td>
            <td><code>need_clear_aux_buffers_for_secure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, a secure heap may only be selected if all participants with
BufferMemoryConstraints specify allow_clear_aux_buffers_for_secure.  If
&quot;need&quot; is true, &quot;allow&quot; must also be true.</p>
<p>If false (or unset), the participant can still work, potentially even
with secure memory (depending on supported heaps), without clear aux
buffers.</p>

</td>
        </tr><tr id="BufferCollectionConstraints.allow_clear_aux_buffers_for_secure">
            <td>10</td>
            <td><code>allow_clear_aux_buffers_for_secure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the participant will use clear aux buffers, if they are
allocated, as appropriate to the participant's role.  If the participant
is a writer, then the participant writer will populate the clear aux
buffers with the clear (not-encrypted, not-DRM-protected) bytes, and
fill protected bytes with data that does not emulate start codes, such
as 0xFF.</p>
<p>If un-set, then allow_clear_aux_buffers_for_secure is true iff the
participant specifies usage which is read-only.</p>
<p>If un-set from a participant with write usage, or false, the buffer
collection won't be able to allocate if any participant specifies
need_clear_aux_buffers_for_secure true.</p>

</td>
        </tr></table>

### BufferCollectionInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionInfo data-text="BufferCollectionInfo"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=50)*

<p>Information about a buffer collection and its buffers.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BufferCollectionInfo.settings">
            <td>1</td>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SingleBufferSettings'>SingleBufferSettings</a></code>
            </td>
            <td><p>These settings apply to all the buffers in the inital buffer allocation.
This must be set.</p>

</td>
        </tr><tr id="BufferCollectionInfo.buffers">
            <td>2</td>
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoBuffer'>VmoBuffer</a>&gt;[128]</code>
            </td>
            <td><p>VMO handles (and vmo_usable_start offset) for each buffer in the
collection.</p>
<p>The size of this vector is the buffer_count (buffer_count is not sent
separately).</p>
<p>All buffer VMO handles have identical size and access rights.  The size
is in settings.buffer_settings.size_bytes.</p>
<p>The VMO access rights are determined based on the usages which the
client specified when allocating the buffer collection.  For example,
a client which expressed a read-only usage will receive VMOs without
write rights.  In addition, the rights can be attenuated by the
parameter to BufferCollectionToken.Duplicate() calls.</p>
<p>This field will always have VmoBuffer(s) in it, even if the participant
specifies usage whieh does not require VMO handles.  This permits such
a participant to know the vmo_usable_start values, in case that's of any
use to the participant.</p>

</td>
        </tr></table>

### BufferMemoryConstraints  {#BufferMemoryConstraints data-text="BufferMemoryConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=182)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BufferMemoryConstraints.min_size_bytes">
            <td>1</td>
            <td><code>min_size_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemoryConstraints.max_size_bytes">
            <td>2</td>
            <td><code>max_size_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="BufferMemoryConstraints.physically_contiguous_required">
            <td>3</td>
            <td><code>physically_contiguous_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemoryConstraints.secure_required">
            <td>4</td>
            <td><code>secure_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, at least one participant requires secure memory.</p>
<p>When aggregating BufferCollectionConstraints, these values boolean-OR.</p>

</td>
        </tr><tr id="BufferMemoryConstraints.cpu_domain_supported">
            <td>5</td>
            <td><code>cpu_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>By default, participants must ensure the CPU can read or write data to
the buffer without cache operations. If they support using the RAM
domain, data must be available in RAM (with CPU cache state such that
the RAM data won't get corrupted by a dirty CPU cache line writing
incorrect data to RAM), and a consumer reading using the CPU must
invalidate CPU cache before reading (the producer doesn't guarantee
zero stale &quot;clean&quot; cache lines)</p>

</td>
        </tr><tr id="BufferMemoryConstraints.ram_domain_supported">
            <td>6</td>
            <td><code>ram_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemoryConstraints.inaccessible_domain_supported">
            <td>7</td>
            <td><code>inaccessible_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemoryConstraints.heap_permitted">
            <td>8</td>
            <td><code>heap_permitted</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HeapType'>HeapType</a>&gt;[64]</code>
            </td>
            <td><p>Optional heap constraints. Participants that don't care which heap
memory is allocated on should leave this field un-set.</p>

</td>
        </tr></table>

### BufferMemorySettings  {#BufferMemorySettings data-text="BufferMemorySettings"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=93)*

<p>These are memory-related settings for all buffers of a buffer collection.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BufferMemorySettings.size_bytes">
            <td>1</td>
            <td><code>size_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemorySettings.is_physically_contiguous">
            <td>2</td>
            <td><code>is_physically_contiguous</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemorySettings.is_secure">
            <td>3</td>
            <td><code>is_secure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemorySettings.coherency_domain">
            <td>4</td>
            <td><code>coherency_domain</code></td>
            <td>
                <code><a class='link' href='#CoherencyDomain'>CoherencyDomain</a></code>
            </td>
            <td>
</td>
        </tr><tr id="BufferMemorySettings.heap">
            <td>5</td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#HeapType'>HeapType</a></code>
            </td>
            <td><p>The specific heap from which buffers are allocated.
See above in this file for heap identifier values.</p>

</td>
        </tr></table>

### BufferUsage  {#BufferUsage data-text="BufferUsage"}


*Defined in [fuchsia.sysmem2/usages.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=10)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BufferUsage.none">
            <td>1</td>
            <td><code>none</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferUsage.cpu">
            <td>2</td>
            <td><code>cpu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferUsage.vulkan">
            <td>3</td>
            <td><code>vulkan</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferUsage.display">
            <td>4</td>
            <td><code>display</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="BufferUsage.video">
            <td>5</td>
            <td><code>video</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### CoherencyDomainSupport  {#CoherencyDomainSupport data-text="CoherencyDomainSupport"}


*Defined in [fuchsia.sysmem2/heap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/heap.fidl;l=14)*

<p>Sysmem Heaps can have different support for different coherency
domains. This table contains the support status for each coherency
domain of a Heap.</p>
<p>Each member property should correspond to a coherency domain defined
in the CoherencyDomain enum.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="CoherencyDomainSupport.cpu_supported">
            <td>1</td>
            <td><code>cpu_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="CoherencyDomainSupport.ram_supported">
            <td>2</td>
            <td><code>ram_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="CoherencyDomainSupport.inaccessible_supported">
            <td>3</td>
            <td><code>inaccessible_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr></table>

### ColorSpace  {#ColorSpace data-text="ColorSpace"}


*Defined in [fuchsia.sysmem2/image_formats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/image_formats.fidl;l=126)*

<p>Describes how the pixels within an image are meant to be presented.
Simple color spaces need only a type.
Parametric color spaces may require additional properties.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ColorSpace.type">
            <td>1</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ColorSpaceType'>ColorSpaceType</a></code>
            </td>
            <td>
</td>
        </tr></table>

### HeapProperties  {#HeapProperties data-text="HeapProperties"}


*Defined in [fuchsia.sysmem2/heap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/heap.fidl;l=23)*

<p>Memory properties for a sysmem Heap.
Heaps send its properties to sysmem device at registration time based
on which sysmem can select the correct Heap to use.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HeapProperties.coherency_domain_support">
            <td>1</td>
            <td><code>coherency_domain_support</code></td>
            <td>
                <code><a class='link' href='#CoherencyDomainSupport'>CoherencyDomainSupport</a></code>
            </td>
            <td><p>Status of support for coherency domains.</p>

</td>
        </tr><tr id="HeapProperties.need_clear">
            <td>2</td>
            <td><code>need_clear</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether sysmem needs to clear VMOs allocated by the Heap.</p>

</td>
        </tr><tr id="HeapProperties.need_flush">
            <td>3</td>
            <td><code>need_flush</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Some heaps provide pre-cleared allocations, but haven't flushed the
zeroes to RAM yet.  Flush is also performed if need_clear is true.</p>

</td>
        </tr></table>

### ImageFormat  {#ImageFormat data-text="ImageFormat"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=348)*

<p>Describes how an image is represented.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ImageFormat.pixel_format">
            <td>1</td>
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>Pixel format.</p>

</td>
        </tr><tr id="ImageFormat.coded_width">
            <td>2</td>
            <td><code>coded_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Row width in pixels that exist in the buffer.  Must be &gt;= display_width.
Can be &lt; the width implied by stride_bytes.</p>

</td>
        </tr><tr id="ImageFormat.coded_height">
            <td>3</td>
            <td><code>coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of rows.  Must be &gt;= display_height.</p>

</td>
        </tr><tr id="ImageFormat.bytes_per_row">
            <td>4</td>
            <td><code>bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="ImageFormat.display_width">
            <td>5</td>
            <td><code>display_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Row width in pixels that are to be displayed.  This can be &lt;=
coded_width.  Any cropping occurs on the right of the image (not left).</p>

</td>
        </tr><tr id="ImageFormat.display_height">
            <td>6</td>
            <td><code>display_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of rows to be displayed.  This can be &lt;= coded_height, with any
cropping on the bottom (not top).</p>

</td>
        </tr><tr id="ImageFormat.color_space">
            <td>7</td>
            <td><code>color_space</code></td>
            <td>
                <code><a class='link' href='#ColorSpace'>ColorSpace</a></code>
            </td>
            <td><p>Color space.</p>

</td>
        </tr><tr id="ImageFormat.pixel_aspect_ratio_width">
            <td>8</td>
            <td><code>pixel_aspect_ratio_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The pixel_aspect_ratio_width : pixel_aspect_ratio_height is the pixel
aspect ratio (AKA sample aspect ratio aka SAR) for the luma (AKA Y)
samples. A pixel_aspect_ratio of 1:1 mean square pixels. A
pixel_aspect_ratio of 2:1 would mean pixels that are displayed twice as
wide as they are tall. Codec implementation should ensure these two
values are relatively prime by reducing the fraction (dividing both by
GCF) if necessary.</p>
<p>A producer should set both these fields, or neither of them.</p>
<p>A consumer should interpret either of these fields being un-set as an
unknown pixel_aspect_ratio.  A default of 1:1 can be appropriate in some
cases, but a consumer may determine the actual pixel_aspect_ratio by OOB
means.</p>

</td>
        </tr><tr id="ImageFormat.pixel_aspect_ratio_height">
            <td>9</td>
            <td><code>pixel_aspect_ratio_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### ImageFormatConstraints  {#ImageFormatConstraints data-text="ImageFormatConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=225)*

<p>Describes constraints on layout of image data in buffers.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ImageFormatConstraints.pixel_format">
            <td>1</td>
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>The PixelFormat for which the following constraints apply.  A
participant may have more than one PixelFormat that's supported, in
which case that participant can use a list of ImageFormatConstraints
with an entry per PixelFormat.  It's not uncommon for the other fields
of ImageFormatConstraints to vary by PixelFormat - for example for a
linear format to support smaller max size than a tiled format.</p>

</td>
        </tr><tr id="ImageFormatConstraints.color_spaces">
            <td>2</td>
            <td><code>color_spaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ColorSpace'>ColorSpace</a>&gt;[32]</code>
            </td>
            <td><p>Empty is an error.  Redundant entries are an error.  Arbitrary ordering
is not an error.</p>

</td>
        </tr><tr id="ImageFormatConstraints.min_coded_width">
            <td>3</td>
            <td><code>min_coded_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum permitted width in pixels.</p>
<p>For example a video decoder participant may set this field to the
minimum coded_width that might potentially be specified by a stream.  In
contrast, required_min_coded_width would be set to the current
coded_width specified by the stream.  While min_coded_width aggregates
by taking the max, required_min_coded_width aggregates by taking the
min.</p>
<p>See also required_min_coded_width.</p>

</td>
        </tr><tr id="ImageFormatConstraints.max_coded_width">
            <td>4</td>
            <td><code>max_coded_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum width in pixels.  For example Scenic may set this field
(directly or via sub-participants) to the maximum width that can be
composited.
un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.min_coded_height">
            <td>5</td>
            <td><code>min_coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum height in pixels.  For example a video decoder participant may
set this field to the coded_height specified by a stream.</p>

</td>
        </tr><tr id="ImageFormatConstraints.max_coded_height">
            <td>6</td>
            <td><code>max_coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum height in pixels.  For example Scenic may set this field
(directly or via sub-participants) to the maximum height that can be
composited.
un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.min_bytes_per_row">
            <td>7</td>
            <td><code>min_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Must be &gt;= the value implied by min_coded_width for plane 0.</p>

</td>
        </tr><tr id="ImageFormatConstraints.max_bytes_per_row">
            <td>8</td>
            <td><code>max_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Must be &gt;= the value implied by max_coded_width for plane 0.
un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.max_coded_width_times_coded_height">
            <td>9</td>
            <td><code>max_coded_width_times_coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The max image area in pixels is limited indirectly via
BufferSettings.size_bytes, and can also be enforced directly via this
field.
un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.coded_width_divisor">
            <td>10</td>
            <td><code>coded_width_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>coded_width % width_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.coded_height_divisor">
            <td>11</td>
            <td><code>coded_height_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>coded_height % height_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.bytes_per_row_divisor">
            <td>12</td>
            <td><code>bytes_per_row_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>bytes_per_row % bytes_per_row_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.start_offset_divisor">
            <td>13</td>
            <td><code>start_offset_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>vmo_usable_start % start_offset_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.display_width_divisor">
            <td>14</td>
            <td><code>display_width_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>display_width % display_width_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.display_height_divisor">
            <td>15</td>
            <td><code>display_height_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>display_height % display_height_divisor must be 0.
un-set is treated as 1.</p>

</td>
        </tr><tr id="ImageFormatConstraints.required_min_coded_width">
            <td>16</td>
            <td><code>required_min_coded_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>required_ dimension bounds.</p>
<p>In contrast to the corresponding fields without &quot;required_&quot; at the
start, these fields (when set to non-zero values) express a requirement
that the resulting aggregated non-required_ fields specify a space that
fully contain the space expressed by each participant's required_
fields.</p>
<p>For example, a producer video decoder is perfectly happy for the
consumer to be willing to accept anything, and the video decoder doesn't
really want to constrain the potential space of dimensions that might be
seen in a stream and may be acceptable to the consumer, but the video
decoder needs to ensure that the resulting dimension ranges contain
at least the current dimensions decoded from the stream.</p>
<p>Similarly, an initiator with a particular dynamic-dimension scenario in
mind may wish to require up front that participants agree to handle at
least the range of dimensions expected by the initiator in that
scenario (else fail earlier rather than later, maybe trying again with
smaller required_ space).</p>
<p>It's much more common for a producer or initiator to set these fields
than for a consumer to set these fields.</p>
<p>While the non-required_ fields aggregate by taking the intersection, the
required_ fields aggregate by taking the union.</p>
<p>If set, the required_max_coded_width and required_max_coded_height will
cause the allocated buffers to be large enough to hold an image that is
required_max_coded_width * required_max_coded_height.</p>
<p>TODO(fxbug.dev/34192): Make it easier to allocate buffers of minimal size
that can (optionally) also handle 90 degree rotated version of the max
dimensions / alternate required bounds for another main aspect ratio.
un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.required_max_coded_width">
            <td>17</td>
            <td><code>required_max_coded_width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="ImageFormatConstraints.required_min_coded_height">
            <td>18</td>
            <td><code>required_min_coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.required_max_coded_height">
            <td>19</td>
            <td><code>required_max_coded_height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="ImageFormatConstraints.required_min_bytes_per_row">
            <td>20</td>
            <td><code>required_min_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>un-set is treated as 0xFFFFFFFF.</p>

</td>
        </tr><tr id="ImageFormatConstraints.required_max_bytes_per_row">
            <td>21</td>
            <td><code>required_max_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### PixelFormat  {#PixelFormat data-text="PixelFormat"}


*Defined in [fuchsia.sysmem2/image_formats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/image_formats.fidl;l=14)*

<p>Describes how the pixels within an image are represented.
Simple formats need only a type.
Parametric pixel formats may require additional properties - any such
properties are encoded within the format_modifier_value (for compatibility
reasons).</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PixelFormat.type">
            <td>1</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#PixelFormatType'>PixelFormatType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PixelFormat.format_modifier_value">
            <td>2</td>
            <td><code>format_modifier_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The upper 8 bits are a vendor code.  The lower 56 bits are
vendor-defined.  See format_modifier.fidl for potentially-valid values.</p>
<p>These values can be valid values for the |format_modifier_value| field.</p>
<p>The values are defined this way for compatibility reasons.</p>
<p>un-set and 0 both mean there is no format modifier.</p>

</td>
        </tr></table>

### SingleBufferSettings  {#SingleBufferSettings data-text="SingleBufferSettings"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=78)*

<p>These settings and constraints apply to all the buffers in the collection.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SingleBufferSettings.buffer_settings">
            <td>1</td>
            <td><code>buffer_settings</code></td>
            <td>
                <code><a class='link' href='#BufferMemorySettings'>BufferMemorySettings</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SingleBufferSettings.image_format_constraints">
            <td>2</td>
            <td><code>image_format_constraints</code></td>
            <td>
                <code><a class='link' href='#ImageFormatConstraints'>ImageFormatConstraints</a></code>
            </td>
            <td><p>Buffers holding data that is not uncompressed image data will not have
this field set.  Buffers holding data that is uncompressed image data
<em>may</em> have this field set.</p>
<p>At least for now, changing the PixelFormat requires re-allocating
buffers.</p>
<p>If un-set, there are no image format constraints.</p>

</td>
        </tr></table>

### VmoBuffer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoBuffer data-text="VmoBuffer"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=20)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="VmoBuffer.vmo">
            <td>1</td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The same VMO can be used by more than one CodecBuffer (only of the same
buffer_lifetime_ordinal), but each vmo handle must be a separate handle.</p>
<p>|vmo| can be un-set if a participant has no usage which requires a
VMO handle.</p>

</td>
        </tr><tr id="VmoBuffer.vmo_usable_start">
            <td>2</td>
            <td><code>vmo_usable_start</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset within the VMO of the first usable byte.  Must be &lt; the VMO's
size in bytes, and leave sufficient room for
BufferMemorySettings.size_bytes before the end of the VMO.</p>

</td>
        </tr><tr id="VmoBuffer.aux_vmo">
            <td>3</td>
            <td><code>aux_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>In some cases, we have a physically separate aux buffer that is a
logical shadow of the main buffer.  The main use case so far is DRM L1
where we can have a clear aux buffer that has meaningful bytes only for
the portions of the input which are clear (not protected).  The
protected portions will be set to a byte value that will prevent start
code emulation (0xFF will work for most video formats).</p>
<p>|aux_vmo| will be un-set if there are no aux buffers, or in the same
cases that |vmo| can be un-set.</p>

</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CPU_USAGE_READ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=26">CPU_USAGE_READ</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="CPU_USAGE_READ_OFTEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=27">CPU_USAGE_READ_OFTEN</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="CPU_USAGE_WRITE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=28">CPU_USAGE_WRITE</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="CPU_USAGE_WRITE_OFTEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=29">CPU_USAGE_WRITE_OFTEN</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="DISPLAY_USAGE_CURSOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=66">DISPLAY_USAGE_CURSOR</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="DISPLAY_USAGE_LAYER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=65">DISPLAY_USAGE_LAYER</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=75">FORMAT_MODIFIER_ARM_AFBC_16X16</a></td>
            <td>
                    <code>576460752303423489</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=84">FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV</a></td>
            <td>
                    <code>576460752303423601</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=85">FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE</a></td>
            <td>
                    <code>576460752303427697</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE_TILED_HEADER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=89">FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TE_TILED_HEADER</a></td>
            <td>
                    <code>576460752303435889</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TILED_HEADER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=87">FORMAT_MODIFIER_ARM_AFBC_16X16_SPLIT_BLOCK_SPARSE_YUV_TILED_HEADER</a></td>
            <td>
                    <code>576460752303431793</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_TE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=79">FORMAT_MODIFIER_ARM_AFBC_16X16_TE</a></td>
            <td>
                    <code>576460752303427585</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_16X16_YUV_TILED_HEADER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=82">FORMAT_MODIFIER_ARM_AFBC_16X16_YUV_TILED_HEADER</a></td>
            <td>
                    <code>576460752303431697</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_32X8">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=76">FORMAT_MODIFIER_ARM_AFBC_32X8</a></td>
            <td>
                    <code>576460752303423490</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_AFBC_32X8_TE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=80">FORMAT_MODIFIER_ARM_AFBC_32X8_TE</a></td>
            <td>
                    <code>576460752303427586</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_BCH_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=67">FORMAT_MODIFIER_ARM_BCH_BIT</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_LINEAR_TE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=78">FORMAT_MODIFIER_ARM_LINEAR_TE</a></td>
            <td>
                    <code>576460752303427584</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_SPARSE_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=65">FORMAT_MODIFIER_ARM_SPARSE_BIT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_SPLIT_BLOCK_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=63">FORMAT_MODIFIER_ARM_SPLIT_BLOCK_BIT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_TE_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=69">FORMAT_MODIFIER_ARM_TE_BIT</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_TILED_HEADER_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=71">FORMAT_MODIFIER_ARM_TILED_HEADER_BIT</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_ARM_YUV_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=61">FORMAT_MODIFIER_ARM_YUV_BIT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_GOOGLE_GOLDFISH_OPTIMAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=93">FORMAT_MODIFIER_GOOGLE_GOLDFISH_OPTIMAL</a></td>
            <td>
                    <code>648518346341351425</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_CCS_BIT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=39">FORMAT_MODIFIER_INTEL_CCS_BIT</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_I915_X_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=40">FORMAT_MODIFIER_INTEL_I915_X_TILED</a></td>
            <td>
                    <code>72057594037927937</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_I915_YF_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=42">FORMAT_MODIFIER_INTEL_I915_YF_TILED</a></td>
            <td>
                    <code>72057594037927939</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_I915_YF_TILED_CCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=45">FORMAT_MODIFIER_INTEL_I915_YF_TILED_CCS</a></td>
            <td>
                    <code>72057594054705155</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_I915_Y_TILED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=41">FORMAT_MODIFIER_INTEL_I915_Y_TILED</a></td>
            <td>
                    <code>72057594037927938</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INTEL_I915_Y_TILED_CCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=44">FORMAT_MODIFIER_INTEL_I915_Y_TILED_CCS</a></td>
            <td>
                    <code>72057594054705154</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_INVALID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=27">FORMAT_MODIFIER_INVALID</a></td>
            <td>
                    <code><a class='link' href='#FORMAT_MODIFIER_VALUE_RESERVED'>FORMAT_MODIFIER_VALUE_RESERVED</a></code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_LINEAR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=29">FORMAT_MODIFIER_LINEAR</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=12">FORMAT_MODIFIER_NONE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The upper 8 bits are a vendor code.  The lower 56 bits are
vendor-defined.  See format_modifier.fidl for potentially-valid values.</p>
<p>These values can be valid values for the |format_modifier_value| field.</p>
<p>The values are defined this way for compatibility reasons.</p>

</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VALUE_RESERVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=25">FORMAT_MODIFIER_VALUE_RESERVED</a></td>
            <td>
                    <code>72057594037927935</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_AMD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=16">FORMAT_MODIFIER_VENDOR_AMD</a></td>
            <td>
                    <code>144115188075855872</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_ARM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=22">FORMAT_MODIFIER_VENDOR_ARM</a></td>
            <td>
                    <code>576460752303423488</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_BROADCOM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=21">FORMAT_MODIFIER_VENDOR_BROADCOM</a></td>
            <td>
                    <code>504403158265495552</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_GOOGLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=23">FORMAT_MODIFIER_VENDOR_GOOGLE</a></td>
            <td>
                    <code>648518346341351424</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_INTEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=15">FORMAT_MODIFIER_VENDOR_INTEL</a></td>
            <td>
                    <code>72057594037927936</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_NONE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=14">FORMAT_MODIFIER_VENDOR_NONE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_NVIDIA">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=17">FORMAT_MODIFIER_VENDOR_NVIDIA</a></td>
            <td>
                    <code>216172782113783808</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_QCOM">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=19">FORMAT_MODIFIER_VENDOR_QCOM</a></td>
            <td>
                    <code>360287970189639680</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_SAMSUNG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=18">FORMAT_MODIFIER_VENDOR_SAMSUNG</a></td>
            <td>
                    <code>288230376151711744</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="FORMAT_MODIFIER_VENDOR_VIVANTE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/format_modifier.fidl;l=20">FORMAT_MODIFIER_VENDOR_VIVANTE</a></td>
            <td>
                    <code>432345564227567616</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_COUNT_BUFFER_COLLECTION_CONSTRAINTS_IMAGE_FORMAT_CONSTRAINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=6">MAX_COUNT_BUFFER_COLLECTION_CONSTRAINTS_IMAGE_FORMAT_CONSTRAINTS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_COUNT_BUFFER_COLLECTION_INFO_BUFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=45">MAX_COUNT_BUFFER_COLLECTION_INFO_BUFFERS</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_COUNT_BUFFER_MEMORY_CONSTRAINTS_HEAP_PERMITTED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=7">MAX_COUNT_BUFFER_MEMORY_CONSTRAINTS_HEAP_PERMITTED</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_COLOR_SPACES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=8">MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_COLOR_SPACES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="NONE_USAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=22">NONE_USAGE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_CAPTURE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=75">VIDEO_USAGE_CAPTURE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_DECRYPTOR_OUTPUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=88">VIDEO_USAGE_DECRYPTOR_OUTPUT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_HW_DECODER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=70">VIDEO_USAGE_HW_DECODER</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_HW_DECODER_INTERNAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=92">VIDEO_USAGE_HW_DECODER_INTERNAL</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_HW_ENCODER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=71">VIDEO_USAGE_HW_ENCODER</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VIDEO_USAGE_HW_PROTECTED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=74">VIDEO_USAGE_HW_PROTECTED</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_INDEX_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=60">VULKAN_BUFFER_USAGE_INDEX_BUFFER</a></td>
            <td>
                    <code>4194304</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_INDIRECT_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=62">VULKAN_BUFFER_USAGE_INDIRECT_BUFFER</a></td>
            <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_STORAGE_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=59">VULKAN_BUFFER_USAGE_STORAGE_BUFFER</a></td>
            <td>
                    <code>2097152</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_STORAGE_TEXEL_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=57">VULKAN_BUFFER_USAGE_STORAGE_TEXEL_BUFFER</a></td>
            <td>
                    <code>524288</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_TRANSFER_DST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=55">VULKAN_BUFFER_USAGE_TRANSFER_DST</a></td>
            <td>
                    <code>131072</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_TRANSFER_SRC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=54">VULKAN_BUFFER_USAGE_TRANSFER_SRC</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_UNIFORM_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=58">VULKAN_BUFFER_USAGE_UNIFORM_BUFFER</a></td>
            <td>
                    <code>1048576</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_UNIFORM_TEXEL_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=56">VULKAN_BUFFER_USAGE_UNIFORM_TEXEL_BUFFER</a></td>
            <td>
                    <code>262144</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_BUFFER_USAGE_VERTEX_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=61">VULKAN_BUFFER_USAGE_VERTEX_BUFFER</a></td>
            <td>
                    <code>8388608</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_COLOR_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=37">VULKAN_IMAGE_USAGE_COLOR_ATTACHMENT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_INPUT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=40">VULKAN_IMAGE_USAGE_INPUT_ATTACHMENT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_SAMPLED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=35">VULKAN_IMAGE_USAGE_SAMPLED</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_STENCIL_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=38">VULKAN_IMAGE_USAGE_STENCIL_ATTACHMENT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_STORAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=36">VULKAN_IMAGE_USAGE_STORAGE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_TRANSFER_DST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=34">VULKAN_IMAGE_USAGE_TRANSFER_DST</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_TRANSFER_SRC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=33">VULKAN_IMAGE_USAGE_TRANSFER_SRC</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_IMAGE_USAGE_TRANSIENT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=39">VULKAN_IMAGE_USAGE_TRANSIENT_ATTACHMENT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_COLOR_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=47">VULKAN_USAGE_COLOR_ATTACHMENT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_INPUT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=50">VULKAN_USAGE_INPUT_ATTACHMENT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_SAMPLED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=45">VULKAN_USAGE_SAMPLED</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_STENCIL_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=48">VULKAN_USAGE_STENCIL_ATTACHMENT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_STORAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=46">VULKAN_USAGE_STORAGE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_TRANSFER_DST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=44">VULKAN_USAGE_TRANSFER_DST</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_TRANSFER_SRC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=43">VULKAN_USAGE_TRANSFER_SRC</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="VULKAN_USAGE_TRANSIENT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=49">VULKAN_USAGE_TRANSIENT_ATTACHMENT</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



