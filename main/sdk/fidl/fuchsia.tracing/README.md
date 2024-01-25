<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.tracing

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>



## **STRUCTS**

### KnownCategory  {#KnownCategory data-text="KnownCategory"}
*Defined in [fuchsia.tracing/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=35)*
<p>The value returned by <code>GetKnownCategories</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="KnownCategory.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#CategoryName'>CategoryName</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
            <td>No default</td>
        </tr>
        <tr id="KnownCategory.description">
            <td><code>description</code></td>
            <td>
                <code><a class='link' href='#CategoryDescription'>CategoryDescription</a></code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BufferDisposition [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferDisposition data-text="BufferDisposition"}
Type: <code>uint8</code>

*Defined in [fuchsia.tracing/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=56)*
<p>Choices for clearing/retaining trace buffer contents at Start.
A brief summary of buffer contents:
The trace buffer is divided into two main pieces: durable and non-durable.
The durable portion contains things like the string and thread data for
their respective references (trace_encoded_string_ref_t and
trace_encoded_thread_ref_t). The non-durable portion contains the rest of
the trace data like events); this is the portion that, for example, is
discarded in circular buffering mode when the (non-durable) buffer fills.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferDisposition.CLEAR_ENTIRE">
<td><h3 id="BufferDisposition.CLEAR_ENTIRE" class="add-link hide-from-toc">CLEAR_ENTIRE</h3></td>
            <td><code>1</code></td>
            <td><p>Clear the entire buffer, including durable buffer contents.
N.B. If this is done mid-session, then string and thread references
from prior to this point will become invalid - the underlying data
will be gone. To prevent this save buffer contents before clearing.</p>
<p>This is typically used when buffer contents were saved after the
preceding Stop.</p>
</td>
        </tr>
        <tr id="BufferDisposition.CLEAR_NONDURABLE">
<td><h3 id="BufferDisposition.CLEAR_NONDURABLE" class="add-link hide-from-toc">CLEAR_NONDURABLE</h3></td>
            <td><code>2</code></td>
            <td><p>Clear the non-durable portion of the buffer, retaining the durable
portion.</p>
<p>This is typically used when buffer contents were not saved after the
preceding Stop and the current contents are to be discarded.</p>
</td>
        </tr>
        <tr id="BufferDisposition.RETAIN">
<td><h3 id="BufferDisposition.RETAIN" class="add-link hide-from-toc">RETAIN</h3></td>
            <td><code>3</code></td>
            <td><p>Retain buffer contents. New trace data is added where the previous
trace run left off.</p>
<p>This is typically used when buffer contents were not saved after the
preceding Stop and the current contents are to be retained.</p>
</td>
        </tr>
</table>

### BufferingMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferingMode data-text="BufferingMode"}
Type: <code>uint8</code>

*Defined in [fuchsia.tracing/tracing.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=82)*
<p>The trace buffering mode.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferingMode.ONESHOT">
<td><h3 id="BufferingMode.ONESHOT" class="add-link hide-from-toc">ONESHOT</h3></td>
            <td><code>1</code></td>
            <td><p>In oneshot mode there is only one buffer that is not reused. When the
buffer fills the provider just keeps dropping records, keeping a count,
and then when tracing stops the header is updated to record final
state.</p>
</td>
        </tr>
        <tr id="BufferingMode.CIRCULAR">
<td><h3 id="BufferingMode.CIRCULAR" class="add-link hide-from-toc">CIRCULAR</h3></td>
            <td><code>2</code></td>
            <td><p>In circular mode, the buffer is continually written to until tracing
stops. When the buffer fills older records are discarded as needed.</p>
</td>
        </tr>
        <tr id="BufferingMode.STREAMING">
<td><h3 id="BufferingMode.STREAMING" class="add-link hide-from-toc">STREAMING</h3></td>
            <td><code>3</code></td>
            <td><p>In streaming mode, the buffer is effectively split into two pieces.
When one half of the buffer fills the provider notifies the trace
manager via the provided fifo, and then starts filling the other half
of the buffer. When the buffer is saved, the manager responds via the
provided fifo. If trace manager hasn't saved the buffer in time, and
the other buffer fills, then the provider is required to drop records
until space becomes available.</p>
</td>
        </tr>
</table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_CATEGORY_DESCRIPTION_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=20">MAX_CATEGORY_DESCRIPTION_LENGTH</a></td>
                <td>
                    <code>400</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a category description.</p>
</td>
        </tr>
        <tr id="MAX_CATEGORY_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=17">MAX_CATEGORY_NAME_LENGTH</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a category name.</p>
</td>
        </tr>
        <tr id="MAX_NUM_ENABLED_CATEGORIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=11">MAX_NUM_ENABLED_CATEGORIES</a></td>
                <td>
                    <code>5000</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of categories supported.</p>
</td>
        </tr>
        <tr id="MAX_NUM_KNOWN_CATEGORIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=14">MAX_NUM_KNOWN_CATEGORIES</a></td>
                <td>
                    <code>5000</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of categories supported.</p>
</td>
        </tr>
        <tr id="MAX_PROVIDER_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=8">MAX_PROVIDER_NAME_LENGTH</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of a provider's name.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CategoryDescription">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=26">CategoryDescription</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_CATEGORY_DESCRIPTION_LENGTH'>MAX_CATEGORY_DESCRIPTION_LENGTH</a></code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="CategoryName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=24">CategoryName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_CATEGORY_NAME_LENGTH'>MAX_CATEGORY_NAME_LENGTH</a></code>]</td>
            <td><p>aliases</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="EnabledCategoryList">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=28">EnabledCategoryList</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_NUM_ENABLED_CATEGORIES'>MAX_NUM_ENABLED_CATEGORIES</a></code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="ProviderId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=32">ProviderId</a></td>
            <td>
                <code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
        <tr id="ProviderName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing/tracing.fidl;l=30">ProviderName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_PROVIDER_NAME_LENGTH'>MAX_PROVIDER_NAME_LENGTH</a></code>]</td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 18</span></div>
</td>
        </tr>
</table>
