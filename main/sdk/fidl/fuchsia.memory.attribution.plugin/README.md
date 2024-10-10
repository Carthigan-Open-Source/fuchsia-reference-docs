<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.memory.attribution.plugin

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## MemoryMonitor {#MemoryMonitor}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=11)*


### GetSnapshot {#MemoryMonitor.GetSnapshot}




#### Request {#MemoryMonitor.GetSnapshot_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>snapshot</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>



## **STRUCTS**

### PrincipalIdentifier  {#PrincipalIdentifier data-text="PrincipalIdentifier"}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=36)*
<p>Globally-unique identifier used to refer to a specific <a class='link' href='#Principal'>Principal</a>..</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PrincipalIdentifier.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProcessMapped  {#ProcessMapped data-text="ProcessMapped"}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=60)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ProcessMapped.process">
            <td><code>process</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>The KOID of the process that this VMAR lives in.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProcessMapped.base">
            <td><code>base</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Base address of the VMAR.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ProcessMapped.len">
            <td><code>len</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Length of the VMAR.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### PrincipalType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PrincipalType data-text="PrincipalType"}
Type: <code>uint32</code>

*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=86)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PrincipalType.RUNNABLE">
<td><h3 id="PrincipalType.RUNNABLE" class="add-link hide-from-toc">RUNNABLE</h3></td>
            <td><code>1</code></td>
            <td><p>A RUNNABLE Principal is a unit of computation that can be &quot;run&quot; and has some degree of
independence. For example: a Fuchsia component.</p>
</td>
        </tr>
        <tr id="PrincipalType.PART">
<td><h3 id="PrincipalType.PART" class="add-link hide-from-toc">PART</h3></td>
            <td><code>2</code></td>
            <td><p>A PART Principal is a subsection of another Principal that does not operate
independently. For example: the internal cache of a larger process.</p>
</td>
        </tr>
</table>


## **TABLES**

### Attribution  {#Attribution data-text="Attribution"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=41)*
<p>Holds the list of resources attributed to a Principal (subject) by another Principal (source).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Attribution.source">
<td><h3 id="Attribution.source" class="add-link hide-from-toc">1</h3></td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#PrincipalIdentifier'>PrincipalIdentifier</a></code>
            </td>
            <td><p>Principal making the attribution claim.</p>
</td>
        </tr>
        <tr id="Attribution.subject">
<td><h3 id="Attribution.subject" class="add-link hide-from-toc">2</h3></td>
            <td><code>subject</code></td>
            <td>
                <code><a class='link' href='#PrincipalIdentifier'>PrincipalIdentifier</a></code>
            </td>
            <td><p>Principal to which the ressources are attributed.</p>
</td>
        </tr>
        <tr id="Attribution.resources">
<td><h3 id="Attribution.resources" class="add-link hide-from-toc">3</h3></td>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ResourceReference'>ResourceReference</a>&gt;</code>
            </td>
            <td><p>List of resources attributed to <code>subject</code> by <code>source</code>.</p>
</td>
        </tr>
</table>

### Job  {#Job data-text="Job"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=108)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Job.child_jobs">
<td><h3 id="Job.child_jobs" class="add-link hide-from-toc">1</h3></td>
            <td><code>child_jobs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a>&gt;</code>
            </td>
            <td><p>List of child jobs of the job described.</p>
</td>
        </tr>
        <tr id="Job.processes">
<td><h3 id="Job.processes" class="add-link hide-from-toc">2</h3></td>
            <td><code>processes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a>&gt;</code>
            </td>
            <td><p>List of child processes of the job described.</p>
</td>
        </tr>
</table>

### KernelStatistics  {#KernelStatistics data-text="KernelStatistics"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=147)*
<p>Kernel internal and system-wide memory statistics.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KernelStatistics.memory_stats">
<td><h3 id="KernelStatistics.memory_stats" class="add-link hide-from-toc">1</h3></td>
            <td><code>memory_stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.kernel/'>fuchsia.kernel</a>/<a class='link' href='../fuchsia.kernel/#MemoryStatsExtended'>MemoryStatsExtended</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="KernelStatistics.compression_stats">
<td><h3 id="KernelStatistics.compression_stats" class="add-link hide-from-toc">2</h3></td>
            <td><code>compression_stats</code></td>
            <td>
                <code><a class='link' href='../fuchsia.kernel/'>fuchsia.kernel</a>/<a class='link' href='../fuchsia.kernel/#MemoryStatsCompression'>MemoryStatsCompression</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Mapping  {#Mapping data-text="Mapping"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=137)*
<p>Information about a VMO mapped in a process address space.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Mapping.vmo">
<td><h3 id="Mapping.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>Koid of the VMO mapped.</p>
</td>
        </tr>
        <tr id="Mapping.address_base">
<td><h3 id="Mapping.address_base" class="add-link hide-from-toc">2</h3></td>
            <td><code>address_base</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Address at which the VMO is mapped.</p>
</td>
        </tr>
        <tr id="Mapping.size">
<td><h3 id="Mapping.size" class="add-link hide-from-toc">3</h3></td>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of the VMO mapping.</p>
</td>
        </tr>
</table>

### Principal  {#Principal data-text="Principal"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=73)*
<p>Defines a Principal, a part of a running system that can use memory.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Principal.identifier">
<td><h3 id="Principal.identifier" class="add-link hide-from-toc">1</h3></td>
            <td><code>identifier</code></td>
            <td>
                <code><a class='link' href='#PrincipalIdentifier'>PrincipalIdentifier</a></code>
            </td>
            <td><p>The identifier of this principal.</p>
</td>
        </tr>
        <tr id="Principal.description">
<td><h3 id="Principal.description" class="add-link hide-from-toc">2</h3></td>
            <td><code>description</code></td>
            <td>
                <code><a class='link' href='#Description'>Description</a></code>
            </td>
            <td><p>The textual representation of a Principal. It does not need to be unique, but uniqueness is
desirable for user-friendliness. This string will used for display.</p>
</td>
        </tr>
        <tr id="Principal.principal_type">
<td><h3 id="Principal.principal_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>principal_type</code></td>
            <td>
                <code><a class='link' href='#PrincipalType'>PrincipalType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Principal.parent">
<td><h3 id="Principal.parent" class="add-link hide-from-toc">4</h3></td>
            <td><code>parent</code></td>
            <td>
                <code><a class='link' href='#PrincipalIdentifier'>PrincipalIdentifier</a></code>
            </td>
            <td><p>Parent of the principal, if it has a parent.</p>
</td>
        </tr>
</table>

### Process  {#Process data-text="Process"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=117)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Process.vmos">
<td><h3 id="Process.vmos" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a>&gt;</code>
            </td>
            <td><p>List of VMOs accessible to the process described.</p>
</td>
        </tr>
        <tr id="Process.mappings">
<td><h3 id="Process.mappings" class="add-link hide-from-toc">2</h3></td>
            <td><code>mappings</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Mapping'>Mapping</a>&gt;</code>
            </td>
            <td><p>List of memory mappings in the address space of the process described.</p>
</td>
        </tr>
</table>

### Resource  {#Resource data-text="Resource"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=100)*
<p>Holds the description of a kernel resource.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Resource.koid">
<td><h3 id="Resource.koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>Unique identifier of the resource.</p>
</td>
        </tr>
        <tr id="Resource.name_index">
<td><h3 id="Resource.name_index" class="add-link hide-from-toc">2</h3></td>
            <td><code>name_index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Index of the resource name in the <code>resource_names</code> vector.</p>
</td>
        </tr>
        <tr id="Resource.resource_type">
<td><h3 id="Resource.resource_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>resource_type</code></td>
            <td>
                <code><a class='link' href='#ResourceType'>ResourceType</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Snapshot  {#Snapshot data-text="Snapshot"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=19)*
<p>Snapshot of the memory usage of the system, as seen by the server.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Snapshot.attributions">
<td><h3 id="Snapshot.attributions" class="add-link hide-from-toc">2</h3></td>
            <td><code>attributions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attribution'>Attribution</a>&gt;</code>
            </td>
            <td><p>List of attribution claims.</p>
</td>
        </tr>
        <tr id="Snapshot.principals">
<td><h3 id="Snapshot.principals" class="add-link hide-from-toc">3</h3></td>
            <td><code>principals</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Principal'>Principal</a>&gt;</code>
            </td>
            <td><p>List of Principals on the system.</p>
</td>
        </tr>
        <tr id="Snapshot.resources">
<td><h3 id="Snapshot.resources" class="add-link hide-from-toc">4</h3></td>
            <td><code>resources</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resource'>Resource</a>&gt;</code>
            </td>
            <td><p>List of kernel memory resources on the system. These resources are attributed to Principals
by other Principals.</p>
</td>
        </tr>
        <tr id="Snapshot.resource_names">
<td><h3 id="Snapshot.resource_names" class="add-link hide-from-toc">5</h3></td>
            <td><code>resource_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>Map from the vector index to the name of kernel resources.
Resource names are often repeated across many resources; using this indirection reduces the
amount of duplication within a <code>Snapshot</code> object.</p>
</td>
        </tr>
        <tr id="Snapshot.kernel_statistics">
<td><h3 id="Snapshot.kernel_statistics" class="add-link hide-from-toc">6</h3></td>
            <td><code>kernel_statistics</code></td>
            <td>
                <code><a class='link' href='#KernelStatistics'>KernelStatistics</a></code>
            </td>
            <td><p>System-wide memory statistics from the kernel.</p>
</td>
        </tr>
</table>

### Vmo  {#Vmo data-text="Vmo"}


*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=125)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Vmo.committed_bytes">
<td><h3 id="Vmo.committed_bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>committed_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of committed bytes of this VMO.</p>
</td>
        </tr>
        <tr id="Vmo.populated_bytes">
<td><h3 id="Vmo.populated_bytes" class="add-link hide-from-toc">2</h3></td>
            <td><code>populated_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Number of populated bytes of this VMO.</p>
</td>
        </tr>
        <tr id="Vmo.parent">
<td><h3 id="Vmo.parent" class="add-link hide-from-toc">3</h3></td>
            <td><code>parent</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>If present, the parent VMO of this VMO.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Description [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Description data-text="Description"}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Description.component">
<td><h3 id="Description.component" class="add-link hide-from-toc">1</h3></td>
            <td><code>component</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>If the Principal is a component, its moniker.</p>
</td>
        </tr>
        <tr id="Description.part">
<td><h3 id="Description.part" class="add-link hide-from-toc">2</h3></td>
            <td><code>part</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>If the Principal is not a component, a user-understandable textual identifier.</p>
</td>
        </tr>
</table>

### ResourceReference [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ResourceReference data-text="ResourceReference"}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=52)*
<p>References a kernel <a class='link' href='#Resource'>Resource</a>, or some subset of a <a class='link' href='#Resource'>Resource</a> (such as a part of a process
address space).</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ResourceReference.kernel_object">
<td><h3 id="ResourceReference.kernel_object" class="add-link hide-from-toc">1</h3></td>
            <td><code>kernel_object</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td><p>Identifies a kernel object whose memory is being attributed.</p>
<p>Refers to all memory held by VMOs reachable from the object
(currently a Job, Process or VMO).</p>
</td>
        </tr>
        <tr id="ResourceReference.process_mapped">
<td><h3 id="ResourceReference.process_mapped" class="add-link hide-from-toc">2</h3></td>
            <td><code>process_mapped</code></td>
            <td>
                <code><a class='link' href='#ProcessMapped'>ProcessMapped</a></code>
            </td>
            <td><p>Identifies a part of a process address space.</p>
</td>
        </tr>
</table>

### ResourceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ResourceType data-text="ResourceType"}
*Defined in [fuchsia.memory.attribution.plugin/plugin.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.memory.attribution.plugin/plugin.fidl;l=106)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ResourceType.job">
<td><h3 id="ResourceType.job" class="add-link hide-from-toc">1</h3></td>
            <td><code>job</code></td>
            <td>
                <code><a class='link' href='#Job'>Job</a></code>
            </td>
            <td><p>Describes the set of Jobs &amp; Processes within a Job resource.</p>
</td>
        </tr>
        <tr id="ResourceType.process">
<td><h3 id="ResourceType.process" class="add-link hide-from-toc">2</h3></td>
            <td><code>process</code></td>
            <td>
                <code><a class='link' href='#Process'>Process</a></code>
            </td>
            <td><p>Describes the memory of a Process.
One of these fields may be omitted if not necessary to resolve the snapshot's
attribution claims.</p>
</td>
        </tr>
        <tr id="ResourceType.vmo">
<td><h3 id="ResourceType.vmo" class="add-link hide-from-toc">3</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code><a class='link' href='#Vmo'>Vmo</a></code>
            </td>
            <td><p>Describes the memory usage of a VMO, both in directly reference memory, and
via its parent VMO, if any.</p>
</td>
        </tr>
</table>



