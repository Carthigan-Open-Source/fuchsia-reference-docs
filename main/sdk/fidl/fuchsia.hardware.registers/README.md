<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.registers

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=36)*
<p>Provides bit-masked access to an assigned subset of registers within a shared MMIO region.</p>
<p>The registers driver configures each <code>Device</code> instance from a
<a class='link' href='../fuchsia.hardware.registers/'>fuchsia.hardware.registers</a>/<a class='link' href='../fuchsia.hardware.registers/#RegistersMetadataEntry'>RegistersMetadataEntry</a>, which grants that <code>Device</code> access to
specific bit masks across one or more register ranges. <code>ReadRegister&#42;</code> and <code>WriteRegister&#42;</code>
only permit accesses where <code>offset</code> falls within a granted range and every bit in the requested
<code>mask</code> is set in the mask granted at that offset.</p>


### GetMasks {#Device.GetMasks}

<p>Returns the run-length encoded register masks granted to this <code>Device</code>, ordered by
ascending <code>offset</code>. Returned entries share the same <a class='link' href='../fuchsia.hardware.registers/'>fuchsia.hardware.registers</a>/<a class='link' href='../fuchsia.hardware.registers/#Mask'>Mask</a>
register width and cover non-overlapping [<code>offset</code>, <code>offset</code> + <code>count</code> &#42; width) register
ranges, so each register offset appears in at most one entry for this <code>Device</code>. No
non-overlap guarantee is made across separate <code>Device</code> instances.</p>



#### Request {#Device.GetMasks_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetMasks_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetMasks_Result'>Device_GetMasks_Result</a></code>
            </td>
        </tr>
</table>

### ReadRegister16 {#Device.ReadRegister16}




#### Request {#Device.ReadRegister16_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadRegister16_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister16_Result'>Device_ReadRegister16_Result</a></code>
            </td>
        </tr>
</table>

### ReadRegister32 {#Device.ReadRegister32}




#### Request {#Device.ReadRegister32_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadRegister32_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister32_Result'>Device_ReadRegister32_Result</a></code>
            </td>
        </tr>
</table>

### ReadRegister64 {#Device.ReadRegister64}




#### Request {#Device.ReadRegister64_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadRegister64_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister64_Result'>Device_ReadRegister64_Result</a></code>
            </td>
        </tr>
</table>

### ReadRegister8 {#Device.ReadRegister8}

<p>Reads from the register from the specified MMIO offset in register width equal to 8, 16, 32, and
64 bit variants.
|offset| : Offset from base of MMIO to read from. Offset must be aligned to beginning of register. For
example, for 32 bits, offset must be divisible by 4, and for 64 bits, offset
must be divisible by 8. If this is not satisfied, read will fail.
|mask| : Mask of bits to read. For example, to read the lower 2 bytes of data in a 32 bit
register, mask should be 0x0000FFFF.
@Returns: |value| : Value of register at the specified address.</p>



#### Request {#Device.ReadRegister8_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadRegister8_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister8_Result'>Device_ReadRegister8_Result</a></code>
            </td>
        </tr>
</table>

### WriteRegister16 {#Device.WriteRegister16}




#### Request {#Device.WriteRegister16_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteRegister16_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister16_Result'>Device_WriteRegister16_Result</a></code>
            </td>
        </tr>
</table>

### WriteRegister32 {#Device.WriteRegister32}




#### Request {#Device.WriteRegister32_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteRegister32_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister32_Result'>Device_WriteRegister32_Result</a></code>
            </td>
        </tr>
</table>

### WriteRegister64 {#Device.WriteRegister64}




#### Request {#Device.WriteRegister64_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteRegister64_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister64_Result'>Device_WriteRegister64_Result</a></code>
            </td>
        </tr>
</table>

### WriteRegister8 {#Device.WriteRegister8}

<p>Writes to the register at the specified MMIO offset in register width equal to 8, 16, 32, and
64 bit variants
|offset| : Offset from base of MMIO to write to. Offset must be aligned to beginning of register. For
example, for 32 bits, offset must be divisible by 4, and for 64 bits, offset
must be divisible by 8. If this is not satisfied, write will fail.
|mask| : Mask of bits to write. For example, to write to the lower 2 bytes of data in a 32
bit register, mask should be 0x0000FFFF.
|value| : Value of register at the specified address.</p>



#### Request {#Device.WriteRegister8_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>mask</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#Device.WriteRegister8_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister8_Result'>Device_WriteRegister8_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetMasks_Response  {#Device_GetMasks_Response data-text="Device_GetMasks_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=104)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetMasks_Response.masks">
            <td><code>masks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RegisterMask'>RegisterMask</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadRegister16_Response  {#Device_ReadRegister16_Response data-text="Device_ReadRegister16_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=54)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadRegister16_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadRegister32_Response  {#Device_ReadRegister32_Response data-text="Device_ReadRegister32_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=60)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadRegister32_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadRegister64_Response  {#Device_ReadRegister64_Response data-text="Device_ReadRegister64_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=66)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadRegister64_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadRegister8_Response  {#Device_ReadRegister8_Response data-text="Device_ReadRegister8_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=48)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadRegister8_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_WriteRegister16_Response  {#Device_WriteRegister16_Response data-text="Device_WriteRegister16_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=87)*

&lt;EMPTY&gt;

### Device_WriteRegister32_Response  {#Device_WriteRegister32_Response data-text="Device_WriteRegister32_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=92)*

&lt;EMPTY&gt;

### Device_WriteRegister64_Response  {#Device_WriteRegister64_Response data-text="Device_WriteRegister64_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=97)*

&lt;EMPTY&gt;

### Device_WriteRegister8_Response  {#Device_WriteRegister8_Response data-text="Device_WriteRegister8_Response"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=82)*

&lt;EMPTY&gt;



## **TABLES**

### MaskEntry  {#MaskEntry data-text="MaskEntry"}


*Defined in [fuchsia.hardware.registers/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/metadata.fidl;l=16)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MaskEntry.mask">
<td><h3 id="MaskEntry.mask" class="add-link hide-from-toc">1</h3></td>
            <td><code>mask</code></td>
            <td>
                <code><a class='link' href='#Mask'>Mask</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MaskEntry.mmio_offset">
<td><h3 id="MaskEntry.mmio_offset" class="add-link hide-from-toc">2</h3></td>
            <td><code>mmio_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>MMIO offset of mask range.
Should be aligned to 4 for 32-bit registers, 8 for 64-bit registers, etc.</p>
</td>
        </tr>
        <tr id="MaskEntry.count">
<td><h3 id="MaskEntry.count" class="add-link hide-from-toc">3</h3></td>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of masks with this mask value.</p>
</td>
        </tr>
        <tr id="MaskEntry.overlap_check_on">
<td><h3 id="MaskEntry.overlap_check_on" class="add-link hide-from-toc">4</h3></td>
            <td><code>overlap_check_on</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Overlap check.
If true, checks this mask for overlapping bits defined for all registers.
If false, doesn't check.
If absent, interpreted as true.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.registers/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/metadata.fidl;l=46)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.registers">
<td><h3 id="Metadata.registers" class="add-link hide-from-toc">1</h3></td>
            <td><code>registers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RegistersMetadataEntry'>RegistersMetadataEntry</a>&gt;</code>
            </td>
            <td><p>Vector of Registers metadata. One for each register to be published.</p>
</td>
        </tr>
</table>

### RegisterMask  {#RegisterMask data-text="RegisterMask"}


*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=15)*
<p>A contiguous range of registers and the bit mask granted to a
<a class='link' href='../fuchsia.hardware.registers/'>fuchsia.hardware.registers</a>/<a class='link' href='../fuchsia.hardware.registers/#Device'>Device</a> at each register in that range.</p>
<p>Every entry returned by <a class='link' href='../fuchsia.hardware.registers/'>fuchsia.hardware.registers</a>/<a class='link' href='../fuchsia.hardware.registers/#Device.GetMasks'>Device.GetMasks</a> sets <code>offset</code>, <code>mask</code>,
and <code>count</code>, with <code>count</code> &gt; 0 and <code>offset</code> aligned to the register byte width indicated by
<code>mask</code>.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegisterMask.offset">
<td><h3 id="RegisterMask.offset" class="add-link hide-from-toc">1</h3></td>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset from base of MMIO to the beginning of the register range.
Required.</p>
</td>
        </tr>
        <tr id="RegisterMask.mask">
<td><h3 id="RegisterMask.mask" class="add-link hide-from-toc">2</h3></td>
            <td><code>mask</code></td>
            <td>
                <code><a class='link' href='#Mask'>Mask</a></code>
            </td>
            <td><p>Mask of bits accessible to this <code>Device</code> at each register in the range.
Required.</p>
</td>
        </tr>
        <tr id="RegisterMask.count">
<td><h3 id="RegisterMask.count" class="add-link hide-from-toc">3</h3></td>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of consecutive registers in the range that share this <code>mask</code>. Most entries cover a
single register (<code>count</code> = 1); counts greater than 1 primarily represent contiguous blocks
of registers where a client owns the full register width across the block.
Required; must be &gt; 0.</p>
</td>
        </tr>
</table>

### RegistersMetadataEntry  {#RegistersMetadataEntry data-text="RegistersMetadataEntry"}


*Defined in [fuchsia.hardware.registers/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/metadata.fidl;l=33)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RegistersMetadataEntry.name">
<td><h3 id="RegistersMetadataEntry.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:32</code>
            </td>
            <td><p>Name for binding purposes (fuchsia.NAME device property).</p>
</td>
        </tr>
        <tr id="RegistersMetadataEntry.mmio_id">
<td><h3 id="RegistersMetadataEntry.mmio_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>mmio_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>MMIO ID for MMIO corresponding to register.</p>
</td>
        </tr>
        <tr id="RegistersMetadataEntry.masks">
<td><h3 id="RegistersMetadataEntry.masks" class="add-link hide-from-toc">3</h3></td>
            <td><code>masks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MaskEntry'>MaskEntry</a>&gt;</code>
            </td>
            <td><p>A run length encoded list of masks.
Should be in order starting from base address. Masks should all be of the same type.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_GetMasks_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetMasks_Result data-text="Device_GetMasks_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=104)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetMasks_Result.response">
<td><h3 id="Device_GetMasks_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetMasks_Response'>Device_GetMasks_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetMasks_Result.err">
<td><h3 id="Device_GetMasks_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadRegister16_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadRegister16_Result data-text="Device_ReadRegister16_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadRegister16_Result.response">
<td><h3 id="Device_ReadRegister16_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister16_Response'>Device_ReadRegister16_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadRegister16_Result.err">
<td><h3 id="Device_ReadRegister16_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadRegister32_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadRegister32_Result data-text="Device_ReadRegister32_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=60)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadRegister32_Result.response">
<td><h3 id="Device_ReadRegister32_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister32_Response'>Device_ReadRegister32_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadRegister32_Result.err">
<td><h3 id="Device_ReadRegister32_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadRegister64_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadRegister64_Result data-text="Device_ReadRegister64_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=66)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadRegister64_Result.response">
<td><h3 id="Device_ReadRegister64_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister64_Response'>Device_ReadRegister64_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadRegister64_Result.err">
<td><h3 id="Device_ReadRegister64_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadRegister8_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadRegister8_Result data-text="Device_ReadRegister8_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadRegister8_Result.response">
<td><h3 id="Device_ReadRegister8_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadRegister8_Response'>Device_ReadRegister8_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadRegister8_Result.err">
<td><h3 id="Device_ReadRegister8_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteRegister16_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteRegister16_Result data-text="Device_WriteRegister16_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=87)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteRegister16_Result.response">
<td><h3 id="Device_WriteRegister16_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister16_Response'>Device_WriteRegister16_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteRegister16_Result.err">
<td><h3 id="Device_WriteRegister16_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteRegister32_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteRegister32_Result data-text="Device_WriteRegister32_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=92)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteRegister32_Result.response">
<td><h3 id="Device_WriteRegister32_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister32_Response'>Device_WriteRegister32_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteRegister32_Result.err">
<td><h3 id="Device_WriteRegister32_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteRegister64_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteRegister64_Result data-text="Device_WriteRegister64_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=97)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteRegister64_Result.response">
<td><h3 id="Device_WriteRegister64_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister64_Response'>Device_WriteRegister64_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteRegister64_Result.err">
<td><h3 id="Device_WriteRegister64_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WriteRegister8_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WriteRegister8_Result data-text="Device_WriteRegister8_Result"}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WriteRegister8_Result.response">
<td><h3 id="Device_WriteRegister8_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister8_Response'>Device_WriteRegister8_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WriteRegister8_Result.err">
<td><h3 id="Device_WriteRegister8_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Mask [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Mask data-text="Mask"}
*Defined in [fuchsia.hardware.registers/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/metadata.fidl;l=9)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Mask.r8">
<td><h3 id="Mask.r8" class="add-link hide-from-toc">1</h3></td>
            <td><code>r8</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="Mask.r16">
<td><h3 id="Mask.r16" class="add-link hide-from-toc">2</h3></td>
            <td><code>r16</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="Mask.r32">
<td><h3 id="Mask.r32" class="add-link hide-from-toc">3</h3></td>
            <td><code>r32</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Mask.r64">
<td><h3 id="Mask.r64" class="add-link hide-from-toc">4</h3></td>
            <td><code>r64</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/metadata.fidl;l=7">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a <code>name</code> string.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.registers/register-util.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=109)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.registers/register-util.fidl;l=110">device</a></td>
            <td>
                <code>fuchsia.hardware.registers/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
