<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.metadata

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Metadata {#Metadata}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=9)*


### GetPersistedMetadata {#Metadata.GetPersistedMetadata}

<p>Retrieve the persisted metadata provided by the server. Returns ZX_ERR_NOT_FOUND if the
server does not have metadata to provide.</p>



#### Request {#Metadata.GetPersistedMetadata_Request}

&lt;EMPTY&gt;


#### Response {#Metadata.GetPersistedMetadata_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetPersistedMetadata_Result'>Metadata_GetPersistedMetadata_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DictionaryEntry  {#DictionaryEntry data-text="DictionaryEntry"}
*Defined in [fuchsia.driver.metadata/dictionary.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=18)*
<p>A key/value pair in a <code>Dictionary</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DictionaryEntry.key">
            <td><code>key</code></td>
            <td>
                <code>string:1024</code>
            </td>
            <td><p>The key for a dictionary entry.
Nested dictionaries are represented by flattening the keys using '.' as a separator.
For example, a key "a.b" with value 42 represents a dictionary "a" containing
a key "b" with value 42.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="DictionaryEntry.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#DictionaryValue'>DictionaryValue</a></code>
            </td>
            <td><p>The value associated with the <code>key</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Metadata_GetPersistedMetadata_Response  {#Metadata_GetPersistedMetadata_Response data-text="Metadata_GetPersistedMetadata_Response"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=12)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Metadata_GetPersistedMetadata_Response.persisted_metadata">
            <td><code>persisted_metadata</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The persisted metadata. Assumed to be a persisted FIDL object. The actual type of the
FIDL object is decided outside of this function.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### Dictionary  {#Dictionary data-text="Dictionary"}


*Defined in [fuchsia.driver.metadata/dictionary.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=12)*
<p>A dictionary-like structure for generic metadata.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Dictionary.entries">
<td><h3 id="Dictionary.entries" class="add-link hide-from-toc">1</h3></td>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DictionaryEntry'>DictionaryEntry</a>&gt;:1024</code>
            </td>
            <td><p>A list of dictionary entries, where each entry is a (key, value) pair.</p>
</td>
        </tr>
</table>


## **UNIONS**

### DictionaryValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DictionaryValue data-text="DictionaryValue"}
*Defined in [fuchsia.driver.metadata/dictionary.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=30)*
<p>A dictionary's value is an integer or a list of integers.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DictionaryValue.int64">
<td><h3 id="DictionaryValue.int64" class="add-link hide-from-toc">1</h3></td>
            <td><code>int64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryValue.int64_vec">
<td><h3 id="DictionaryValue.int64_vec" class="add-link hide-from-toc">2</h3></td>
            <td><code>int64_vec</code></td>
            <td>
                <code>vector&lt;int64&gt;:1024</code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryValue.str">
<td><h3 id="DictionaryValue.str" class="add-link hide-from-toc">3</h3></td>
            <td><code>str</code></td>
            <td>
                <code>string:32768</code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryValue.str_vec">
<td><h3 id="DictionaryValue.str_vec" class="add-link hide-from-toc">4</h3></td>
            <td><code>str_vec</code></td>
            <td>
                <code>vector&lt;string:32768&gt;:1024</code>
            </td>
            <td></td>
        </tr>
        <tr id="DictionaryValue.boolean">
<td><h3 id="DictionaryValue.boolean" class="add-link hide-from-toc">5</h3></td>
            <td><code>boolean</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### Metadata_GetPersistedMetadata_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Metadata_GetPersistedMetadata_Result data-text="Metadata_GetPersistedMetadata_Result"}
*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=12)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata_GetPersistedMetadata_Result.response">
<td><h3 id="Metadata_GetPersistedMetadata_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Metadata_GetPersistedMetadata_Response'>Metadata_GetPersistedMetadata_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata_GetPersistedMetadata_Result.err">
<td><h3 id="Metadata_GetPersistedMetadata_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=8">MAX_KEY_LENGTH</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NUM_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=7">MAX_NUM_ENTRIES</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NUM_VALUE_ITEMS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=6">MAX_NUM_VALUE_ITEMS</a></td>
                <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_VALUE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/dictionary.fidl;l=9">MAX_VALUE_LENGTH</a></td>
                <td>
                    <code>32768</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.driver.metadata/fuchsia.driver.metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=19)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="metadata">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.metadata/fuchsia.driver.metadata.fidl;l=20">metadata</a></td>
            <td>
                <code>fuchsia.driver.metadata/Metadata</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
