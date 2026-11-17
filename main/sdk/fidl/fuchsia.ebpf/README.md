<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.ebpf

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## ProgramLinker {#ProgramLinker}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=270)*
<p>Protocol used by a target process to link and compile a verified eBPF
program with its local process addresses (maps, helpers, and struct
mappings).</p>


### Link {#ProgramLinker.Link}

<p>Links the program using the provided linkage info, returning either an
executable VMO containing JIT-compiled machine code or linked <code>bytecode</code>
for interpreter execution.</p>
<p>This is a one-shot method; the server closes the channel after sending
the response.</p>



#### Request {#ProgramLinker.Link_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProgramLinkageInfo'>ProgramLinkageInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#ProgramLinker.Link_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ProgramLinker_Link_Result'>ProgramLinker_Link_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Bytecode  {#Bytecode data-text="Bytecode"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=248)*
<p>Linked eBPF bytecode for interpreter execution.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Bytecode.instructions">
            <td><code>instructions</code></td>
            <td>
                <code>vector&lt;uint64&gt;:4096</code>
            </td>
            <td><p>Program instructions.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### HelperLinkage  {#HelperLinkage data-text="HelperLinkage"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=138)*
<p>Relocation info for an eBPF helper function in a target process.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HelperLinkage.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Helper function ID.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HelperLinkage.fn_addr">
            <td><code>fn_addr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Function address in the target process.</p>
<p>Must be a non-zero address of a function using the platform C calling
convention (<code>extern "C"</code>) with the signature:</p>
<pre><code class="language-c">uint64_t helper(
    void&#42; run_context,
    uint64_t arg1,
    uint64_t arg2,
    uint64_t arg3,
    uint64_t arg4,
    uint64_t arg5);
</code></pre>
<p>where <code>run_context</code> is the opaque context pointer passed by the runner
when invoking the compiled program, <code>arg1..arg5</code> correspond to eBPF
registers <code>r1..r5</code>, and the return value is placed in <code>r0</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### MapLinkage  {#MapLinkage data-text="MapLinkage"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=128)*
<p>Relocation info for an eBPF map in a target process.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MapLinkage.map_addr">
            <td><code>map_addr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the map object in the target process.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MapLinkage.data_addr">
            <td><code>data_addr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the map's data buffer in the target process for eBPF array
maps, or 0 if not applicable.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### MapSchema  {#MapSchema data-text="MapSchema"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=64)*
<p>Schema of an eBPF map.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MapSchema.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#MapType'>MapType</a></code>
            </td>
            <td><p>Map type.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MapSchema.key_size">
            <td><code>key_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Key size in bytes.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MapSchema.value_size">
            <td><code>value_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Value size in bytes.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MapSchema.max_entries">
            <td><code>max_entries</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum number of entries in the map.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="MapSchema.flags">
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#MapFlags'>MapFlags</a></code>
            </td>
            <td><p>Map flags.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ProgramHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProgramHandle data-text="ProgramHandle"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=299)*
<p>A handle of an eBPF program.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProgramHandle.handle">
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProgramId  {#ProgramId data-text="ProgramId"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=309)*
<p>An ID used to uniquely identify an eBPF program. The ID is the KOID of the
<a class='link' href='#ProgramHandle'>ProgramHandle</a>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProgramId.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProgramLinker_Link_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProgramLinker_Link_Response data-text="ProgramLinker_Link_Response"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=277)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProgramLinker_Link_Response.program">
            <td><code>program</code></td>
            <td>
                <code><a class='link' href='#LinkedProgram'>LinkedProgram</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StructFieldMapping  {#StructFieldMapping data-text="StructFieldMapping"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=164)*
<p>Relocation info for a struct field offset mapping.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StructFieldMapping.struct_id">
            <td><code>struct_id</code></td>
            <td>
                <code><a class='link' href='#StructId'>StructId</a></code>
            </td>
            <td><p>Identifier of the struct being remapped.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="StructFieldMapping.source_offset">
            <td><code>source_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset of the field in the UAPI struct.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="StructFieldMapping.target_offset">
            <td><code>target_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset of the field in the host struct.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### LinkError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LinkError data-text="LinkError"}
Type: <code>uint32</code>

*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=224)*
<p>Error returned by <a class='link' href='#ProgramLinker.Link'>ProgramLinker.Link</a>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LinkError.INVALID_STRUCT_MAPPING">
<td><h3 id="LinkError.INVALID_STRUCT_MAPPING" class="add-link hide-from-toc">INVALID_STRUCT_MAPPING</h3></td>
            <td><code>1</code></td>
            <td><p>A struct field mapping has an unknown <a class='link' href='#StructId'>StructId</a>, an out-of-range
offset, or a required 32-bit pointer field is not mapped.</p>
</td>
        </tr>
        <tr id="LinkError.INVALID_MAP_LINKAGE">
<td><h3 id="LinkError.INVALID_MAP_LINKAGE" class="add-link hide-from-toc">INVALID_MAP_LINKAGE</h3></td>
            <td><code>2</code></td>
            <td><p><a class='link' href='#ProgramLinkageInfo.maps'>ProgramLinkageInfo.maps</a> does not match <a class='link' href='#VerifiedProgram.maps'>VerifiedProgram.maps</a>, is
missing <code>data_addr</code> for an array map direct value access, or has an
invalid map offset.</p>
</td>
        </tr>
        <tr id="LinkError.MISSING_HELPER">
<td><h3 id="LinkError.MISSING_HELPER" class="add-link hide-from-toc">MISSING_HELPER</h3></td>
            <td><code>3</code></td>
            <td><p>The program calls a helper function that is missing from
<a class='link' href='#ProgramLinkageInfo.helpers'>ProgramLinkageInfo.helpers</a> or has a zero <code>fn_addr</code>.</p>
</td>
        </tr>
        <tr id="LinkError.MISSING_PACKET_LOAD_FN">
<td><h3 id="LinkError.MISSING_PACKET_LOAD_FN" class="add-link hide-from-toc">MISSING_PACKET_LOAD_FN</h3></td>
            <td><code>4</code></td>
            <td><p>The program contains packet access instructions (<code>BPF_LD | BPF_ABS</code> or
<code>BPF_LD | BPF_IND</code>), but <a class='link' href='#ProgramLinkageInfo.packet_load_fn_addr'>ProgramLinkageInfo.packet_load_fn_addr</a> was
not provided.</p>
</td>
        </tr>
        <tr id="LinkError.INVALID_PROGRAM">
<td><h3 id="LinkError.INVALID_PROGRAM" class="add-link hide-from-toc">INVALID_PROGRAM</h3></td>
            <td><code>5</code></td>
            <td><p>The program contains a malformed instruction that cannot be linked.</p>
</td>
        </tr>
</table>

### MapType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MapType data-text="MapType"}
Type: <code>uint32</code>

*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=11)*
<p>Type of an eBPF maps.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MapType.ARRAY">
<td><h3 id="MapType.ARRAY" class="add-link hide-from-toc">ARRAY</h3></td>
            <td><code>1</code></td>
            <td><p>An array map. Equivalent to <code>BPF_MAP_TYPE_ARRAY</code>.</p>
</td>
        </tr>
        <tr id="MapType.HASH_MAP">
<td><h3 id="MapType.HASH_MAP" class="add-link hide-from-toc">HASH_MAP</h3></td>
            <td><code>2</code></td>
            <td><p>A hash map. Equivalent to <code>BPF_MAP_TYPE_HASH</code>.</p>
</td>
        </tr>
        <tr id="MapType.RING_BUFFER">
<td><h3 id="MapType.RING_BUFFER" class="add-link hide-from-toc">RING_BUFFER</h3></td>
            <td><code>3</code></td>
            <td><p>A hash map. Equivalent to <code>BPF_MAP_TYPE_RINGBUF</code>.</p>
</td>
        </tr>
        <tr id="MapType.PERCPU_ARRAY">
<td><h3 id="MapType.PERCPU_ARRAY" class="add-link hide-from-toc">PERCPU_ARRAY</h3></td>
            <td><code>4</code></td>
            <td><p>A per-CPU array. Equivalent to <code>BPF_MAP_TYPE_PERCPU_ARRAY</code>.</p>
</td>
        </tr>
        <tr id="MapType.PERCPU_HASH">
<td><h3 id="MapType.PERCPU_HASH" class="add-link hide-from-toc">PERCPU_HASH</h3></td>
            <td><code>5</code></td>
            <td><p>A per-CPU hash map. Equivalent to <code>BPF_MAP_TYPE_PERCPU_HASH</code>.</p>
</td>
        </tr>
        <tr id="MapType.DEVMAP_HASH">
<td><h3 id="MapType.DEVMAP_HASH" class="add-link hide-from-toc">DEVMAP_HASH</h3></td>
            <td><code>6</code></td>
            <td><p>A device-map that holds references to network devices. Equivalent to
<code>BPF_MAP_TYPE_DEVMAP</code>.</p>
</td>
        </tr>
        <tr id="MapType.LPM_TRIE">
<td><h3 id="MapType.LPM_TRIE" class="add-link hide-from-toc">LPM_TRIE</h3></td>
            <td><code>7</code></td>
            <td><p>A longest prefix match trie. Equivalent to <code>BPF_MAP_TYPE_LPM_TRIE</code>.</p>
</td>
        </tr>
        <tr id="MapType.LRU_HASH">
<td><h3 id="MapType.LRU_HASH" class="add-link hide-from-toc">LRU_HASH</h3></td>
            <td><code>8</code></td>
            <td><p>A LRU hash map. Equivalent to <code>BPF_MAP_TYPE_LRU_HASH</code>.</p>
</td>
        </tr>
        <tr id="MapType.SK_STORAGE">
<td><h3 id="MapType.SK_STORAGE" class="add-link hide-from-toc">SK_STORAGE</h3></td>
            <td><code>9</code></td>
            <td><p>A socket storage map. Equivalent to <code>BPF_MAP_TYPE_SK_STORAGE</code>.</p>
</td>
        </tr>
</table>

### StructId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StructId data-text="StructId"}
Type: <code>uint32</code>

*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=95)*
<p>An identifier of a struct that may be passed to an eBPF program.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="StructId.SK_BUFF">
<td><h3 id="StructId.SK_BUFF" class="add-link hide-from-toc">SK_BUFF</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="StructId.XDP_MD">
<td><h3 id="StructId.XDP_MD" class="add-link hide-from-toc">XDP_MD</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="StructId.BPF_USER_PT_REGS">
<td><h3 id="StructId.BPF_USER_PT_REGS" class="add-link hide-from-toc">BPF_USER_PT_REGS</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="StructId.BPF_SOCK">
<td><h3 id="StructId.BPF_SOCK" class="add-link hide-from-toc">BPF_SOCK</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="StructId.BPF_SOCK_OPT">
<td><h3 id="StructId.BPF_SOCK_OPT" class="add-link hide-from-toc">BPF_SOCK_OPT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="StructId.BPF_SOCK_ADDR">
<td><h3 id="StructId.BPF_SOCK_ADDR" class="add-link hide-from-toc">BPF_SOCK_ADDR</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Map [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Map data-text="Map"}


*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=82)*
<p>A representation of eBPF map that can be shared between processes.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Map.schema">
<td><h3 id="Map.schema" class="add-link hide-from-toc">1</h3></td>
            <td><code>schema</code></td>
            <td>
                <code><a class='link' href='#MapSchema'>MapSchema</a></code>
            </td>
            <td><p>Map schema.</p>
</td>
        </tr>
        <tr id="Map.vmo">
<td><h3 id="Map.vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>VMO used to store the map data. The layout of the data stored in the
VMO depends on the <code>schema</code> as defined in the <code>ebpf_api</code> create.</p>
</td>
        </tr>
</table>

### ProgramLinkageInfo  {#ProgramLinkageInfo data-text="ProgramLinkageInfo"}


*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=177)*
<p>Target-process linkage information required to link and compile an eBPF
program.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ProgramLinkageInfo.struct_mappings">
<td><h3 id="ProgramLinkageInfo.struct_mappings" class="add-link hide-from-toc">1</h3></td>
            <td><code>struct_mappings</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructFieldMapping'>StructFieldMapping</a>&gt;:256</code>
            </td>
            <td><p>Struct field offset mappings for the program's context arguments.</p>
</td>
        </tr>
        <tr id="ProgramLinkageInfo.helpers">
<td><h3 id="ProgramLinkageInfo.helpers" class="add-link hide-from-toc">2</h3></td>
            <td><code>helpers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HelperLinkage'>HelperLinkage</a>&gt;:256</code>
            </td>
            <td><p>Helper function addresses in the target process.</p>
</td>
        </tr>
        <tr id="ProgramLinkageInfo.maps">
<td><h3 id="ProgramLinkageInfo.maps" class="add-link hide-from-toc">3</h3></td>
            <td><code>maps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MapLinkage'>MapLinkage</a>&gt;:4096</code>
            </td>
            <td><p>Map addresses in the target process.</p>
<p>Must have the same length as <a class='link' href='#VerifiedProgram.maps'>VerifiedProgram.maps</a> and a one-to-one
mapping with the maps in <a class='link' href='#VerifiedProgram.maps'>VerifiedProgram.maps</a>.</p>
</td>
        </tr>
        <tr id="ProgramLinkageInfo.packet_load_fn_addr">
<td><h3 id="ProgramLinkageInfo.packet_load_fn_addr" class="add-link hide-from-toc">4</h3></td>
            <td><code>packet_load_fn_addr</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address of the packet-load trampoline function in the target process.</p>
<p>Required if the eBPF program contains legacy packet access instructions
(<code>BPF_LD | BPF_ABS</code> or <code>BPF_LD | BPF_IND</code>); if omitted or <code>0</code> when the
program contains these instructions, <a class='link' href='#ProgramLinker.Link'>ProgramLinker.Link</a> fails with
<a class='link' href='#LinkError.MISSING_PACKET_LOAD_FN'>LinkError.MISSING_PACKET_LOAD_FN</a>. May be omitted or <code>0</code> if the
program does not use these instructions.</p>
<p>When provided, must be the address of a function in the target process
using the platform C calling convention (<code>extern "C"</code>) with the
signature:</p>
<pre><code class="language-c">uint64_t packet_load_fn(
    void&#42; run_context,
    uint64_t skb,
    int32_t reg_offset,
    int32_t imm_offset,
    uint32_t width_bytes,
    uint64_t&#42; out_value);
</code></pre>
<p>where <code>run_context</code> is the opaque context pointer passed by the runner,
<code>skb</code> is the packet pointer held in eBPF register <code>r6</code>,
<code>reg_offset + imm_offset</code> is the byte offset into the packet
(<code>reg_offset</code> is <code>0</code> for <code>BPF_ABS</code> or the source register value for
<code>BPF_IND</code>), and <code>width_bytes</code> is the load width in bytes (<code>1</code>, <code>2</code>, <code>4</code>,
or <code>8</code>). On success, the function writes the loaded host-endian value to
<code>&#42;out_value</code> and returns <code>1</code>. On out-of-bounds access, it returns <code>0</code>,
causing the eBPF program to immediately exit with return value <code>0</code>.</p>
</td>
        </tr>
</table>

### VerifiedProgram [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VerifiedProgram data-text="VerifiedProgram"}


*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=289)*
<p>A verified eBPF program.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VerifiedProgram.linker">
<td><h3 id="VerifiedProgram.linker" class="add-link hide-from-toc">1</h3></td>
            <td><code>linker</code></td>
            <td>
                <code>client_end:<a class='link' href='#ProgramLinker'>ProgramLinker</a></code>
            </td>
            <td><p>Linker channel for linking and compiling the program.</p>
</td>
        </tr>
        <tr id="VerifiedProgram.maps">
<td><h3 id="VerifiedProgram.maps" class="add-link hide-from-toc">2</h3></td>
            <td><code>maps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Map'>Map</a>&gt;:4096</code>
            </td>
            <td><p>List of the maps used by the program. The program may reference these
maps by their index in this array.</p>
</td>
        </tr>
</table>


## **UNIONS**

### LinkedProgram [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LinkedProgram data-text="LinkedProgram"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=258)*
<p>Result of linking an eBPF program via <a class='link' href='#ProgramLinker.Link'>ProgramLinker.Link</a>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="LinkedProgram.compiled_program">
<td><h3 id="LinkedProgram.compiled_program" class="add-link hide-from-toc">1</h3></td>
            <td><code>compiled_program</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Executable VMO containing JIT-compiled machine code.</p>
</td>
        </tr>
        <tr id="LinkedProgram.bytecode">
<td><h3 id="LinkedProgram.bytecode" class="add-link hide-from-toc">2</h3></td>
            <td><code>bytecode</code></td>
            <td>
                <code><a class='link' href='#Bytecode'>Bytecode</a></code>
            </td>
            <td><p>Linked bytecode for interpreter execution when the producer does not
use JIT compilation.</p>
</td>
        </tr>
</table>

### ProgramLinker_Link_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProgramLinker_Link_Result data-text="ProgramLinker_Link_Result"}
*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=277)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProgramLinker_Link_Result.response">
<td><h3 id="ProgramLinker_Link_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProgramLinker_Link_Response'>ProgramLinker_Link_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProgramLinker_Link_Result.err">
<td><h3 id="ProgramLinker_Link_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LinkError'>LinkError</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### MapFlags [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MapFlags data-text="MapFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.ebpf/ebpf.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=43)*
<p>Map flags.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MapFlags.NO_PREALLOC">
<td><h3 id="MapFlags.NO_PREALLOC" class="add-link hide-from-toc">NO_PREALLOC</h3></td>
            <td>1</td>
            <td><p>Memory is not pre-allocated.</p>
</td>
        </tr>
        <tr id="MapFlags.SYSCALL_READ_ONLY">
<td><h3 id="MapFlags.SYSCALL_READ_ONLY" class="add-link hide-from-toc">SYSCALL_READ_ONLY</h3></td>
            <td>2</td>
            <td><p><code>bpf()</code> syscall can read from the map, but can't write to it.</p>
</td>
        </tr>
        <tr id="MapFlags.SYSCALL_WRITE_ONLY">
<td><h3 id="MapFlags.SYSCALL_WRITE_ONLY" class="add-link hide-from-toc">SYSCALL_WRITE_ONLY</h3></td>
            <td>4</td>
            <td><p><code>bpf()</code> syscall can write to the map, but can't read it.</p>
</td>
        </tr>
        <tr id="MapFlags.MMAPABLE">
<td><h3 id="MapFlags.MMAPABLE" class="add-link hide-from-toc">MMAPABLE</h3></td>
            <td>8</td>
            <td><p>The map can be mapped in a Starnix process's address space.</p>
</td>
        </tr>
        <tr id="MapFlags.CLONE">
<td><h3 id="MapFlags.CLONE" class="add-link hide-from-toc">CLONE</h3></td>
            <td>16</td>
            <td><p>Clones the storage when the parent socket is cloned. Equivalent to <code>BPF_F_CLONE</code>.</p>
</td>
        </tr>
        <tr id="MapFlags.PROG_READ_ONLY">
<td><h3 id="MapFlags.PROG_READ_ONLY" class="add-link hide-from-toc">PROG_READ_ONLY</h3></td>
            <td>32</td>
            <td><p>Programs can only read from the map. Equivalent to <code>BPF_F_RDONLY_PROG</code>.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="COMPILED_PROGRAM_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=254">COMPILED_PROGRAM_RIGHTS</a></td>
            <td><p>Required handle rights for a JIT-compiled program VMO.</p>
</td>
        </tr>
        <tr id="MAX_PROGRAM_HELPERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=125">MAX_PROGRAM_HELPERS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of helper functions in <a class='link' href='#ProgramLinkageInfo'>ProgramLinkageInfo</a>.</p>
</td>
        </tr>
        <tr id="MAX_PROGRAM_INSTRUCTIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=116">MAX_PROGRAM_INSTRUCTIONS</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum allowed number of instructions in an eBPF program.</p>
</td>
        </tr>
        <tr id="MAX_PROGRAM_MAPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=119">MAX_PROGRAM_MAPS</a></td>
                <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of maps an eBPF program can use.</p>
</td>
        </tr>
        <tr id="MAX_STRUCT_FIELD_MAPPINGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=122">MAX_STRUCT_FIELD_MAPPINGS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of struct field mappings in <a class='link' href='#ProgramLinkageInfo'>ProgramLinkageInfo</a>.</p>
</td>
        </tr>
        <tr id="PROGRAM_DEFUNCT_SIGNAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ebpf/ebpf.fidl;l=305">PROGRAM_DEFUNCT_SIGNAL</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The signal raised on a <a class='link' href='#ProgramHandle'>ProgramHandle</a> to indicate that the program
should be dropped.</p>
</td>
        </tr>
</table>
