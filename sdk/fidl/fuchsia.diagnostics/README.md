[TOC]

# fuchsia.diagnostics


## **PROTOCOLS**

## Archive {#Archive}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#110)*

<p>Outer protocol for interacting with the different diagnostics data sources.</p>

### ReadInspect {#ReadInspect}

<p>Creates a Reader for interacting with Inspect data.
The resulting interface can be used to analyze Inspect hierarchy data
scoped to the components specified by the static configurations of the Accessor
pipeline that the client connects to, and the provided selectors vector argument.</p>
<ul>
<li>request <code>inspect_reader</code> is a [fuchsia.diagnostics/Reader] that processes
Reader requests, sitting on top of inspect data.</li>
<li>request <code>selectors</code> is a vector of [fuchsia.diagnostics/SelectorArgument] which
provide additional filters to scope data with. If the vector is empty,
all available results are returned.
.</li>
</ul>
<ul>
<li>error a [fuchsia.diagnostics/AccessorError]
value indicating that the provided selectors failed to verify.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>inspect_reader</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Reader'>Reader</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SelectorArgument'>SelectorArgument</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Archive_ReadInspect_Result'>Archive_ReadInspect_Result</a></code>
            </td>
        </tr></table>

### StreamDiagnostics {#StreamDiagnostics}

<p>Creates an iterator over diagnostics data on the system.</p>
<ul>
<li>The iterator may be finite by streaming in SNAPSHOT mode, serving only the
current state of diagnostics data on the system.</li>
<li>The iterator may be infinite by streaming in either SNAPSHOT_THEN_SUBSCRIBE
or SUBSCRIBE mode; the prior first provides iteration over the current state of
the sytem, and then both provide ongoing iteration over newly arriving diagnostics
data.</li>
</ul>
<ul>
<li>
<p>request <code>result stream</code> a [fuchsia.diagnostics/BatchIterator] that diagnostic
records are exposed to the client over.</p>
<ul>
<li>epitaphs:
<ul>
<li>INVALID_ARGS: A required argument in the StreamParameters struct was missing.</li>
<li>WRONG_TYPE: A selector provided by the StreamParameters struct was incorrectly
formatted.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>request <code>stream_parameters</code> is a [fuchsia.diagnostics/StreamParameter] which
specifies how to configure the stream.</p>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result_stream</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BatchIterator'>BatchIterator</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>stream_parameters</code></td>
            <td>
                <code><a class='link' href='#StreamParameters'>StreamParameters</a></code>
            </td>
        </tr></table>



## Reader {#Reader}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#150)*

<p>A protocol to access data from a particular data source.</p>

### GetSnapshot {#GetSnapshot}

<p>Filters the data hierarchies of components based on the statically provided allowlists
and the selectors provided by the accessor request, formats these filtered data
hierarchies according to the specified [fuchsia.diagnostics/FormatSettings]
argument, then serves the resulting data hierarchies over a BatchIterator.</p>
<ul>
<li>request <code>format_settings</code> the [fuchsia.diagnostics/FormatSettings] that
specifies the format of data returned by the BatchIterator.</li>
<li>request <code>result_iterator</code> is a [fuchsia.diagnostics.BatchIterator] that
processes client requests to fetch [fuchsia.diagnostics/FormattedContent]
structs from the current snapshot.</li>
</ul>
<ul>
<li>error a [fuchsia.diagnostics/ReaderError]
value indicating that there was an issue configuring the BatchIterator
connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
        </tr><tr>
            <td><code>result_iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BatchIterator'>BatchIterator</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Reader_GetSnapshot_Result'>Reader_GetSnapshot_Result</a></code>
            </td>
        </tr></table>

## BatchIterator {#BatchIterator}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#171)*

<p>Conceptually, a directory iterator, where each element in the iterator is a single
complete file that can be concatenated with other results.</p>

### GetNext {#GetNext}

<p>Returns a vector of [fuchsia.diagnostics/FormattedContent] structs
with a format dictated by the format_settings argument provided to the Reader protocol
which spawned this BatchIterator.</p>
<p>An empty vector implies that the data hierarchy has been fully iterated, and subsequent
GetNext calls will return no data.</p>
<ul>
<li>returns a vector of FormattedContent structs. Clients connected to a
Batch are expected to call GetNext() until an empty vector
is returned, denoting that the entire data hierarchy has been read.</li>
</ul>
<ul>
<li>error a [fuchsia.diagnostics/ReaderError]
value indicating that there was an issue reading the underlying data hierarchies
or formatting those hierarchies to populate the <code>batch</code>. Note, these
issues do not include a single component's data hierarchy failing to be read.
The iterator is tolerant of individual component data sources failing to be read,
whether that failure is a timeout or a malformed binary file.
In the event that a GetNext call fails, that subset of the data hierarchy results is
dropped, but future calls to GetNext will provide new subsets of
FormattedDataHierarchies.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_GetNext_Result'>BatchIterator_GetNext_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Archive_ReadInspect_Response {#Archive_ReadInspect_Response}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#127)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Reader_GetSnapshot_Response {#Reader_GetSnapshot_Response}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#166)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### BatchIterator_GetNext_Response {#BatchIterator_GetNext_Response}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#193)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FormattedContent'>FormattedContent</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Selector {#Selector}
*Defined in [fuchsia.diagnostics/selector.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#86)*

<p>Structured selector containing all required information for pattern-matching onto
string-named properties owned by nodes in a data hierarchy, where data hierarchies belong
to specific components.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>component_selector</code></td>
            <td>
                <code><a class='link' href='#ComponentSelector'>ComponentSelector</a></code>
            </td>
            <td><p>The selector defining a pattern of component monikers to match
against.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>tree_selector</code></td>
            <td>
                <code><a class='link' href='#TreeSelector'>TreeSelector</a></code>
            </td>
            <td><p>The selector defining data hierarchy properties to match against
within the data hierarchies owned by components matched by
<code>component_selector</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Format {#Format}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/format.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/format.fidl#9)*

<p>Enum used to specify the output format for
Reader results.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>JSON</code></td>
            <td><code>1</code></td>
            <td><p>Dump read results per the Diagnostics Json
Schema specifications.</p>
</td>
        </tr><tr>
            <td><code>TEXT</code></td>
            <td><code>2</code></td>
            <td><p>Dump read results per the Iquery text specifications.</p>
</td>
        </tr></table>

### AccessorError {#AccessorError}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#18)*

<p>Enum describing the potential failure states of configuring diagnostics streams.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INVALID_SELECTOR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### ReaderError {#ReaderError}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#27)*

<p>Enum describing the potential failure states of the streaming protocol when serving results
to the client over the result iterator.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>IO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>BACKLOG_BUFFER_EXCEEDED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### StreamMode {#StreamMode}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#66)*

<p>Enum specifying the modes by which a user can connect to and stream diagnostics metrics.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>SNAPSHOT</code></td>
            <td><code>1</code></td>
            <td><p>The stream will serve a snapshot of the diagnostics data at the time of
connection, then end.</p>
</td>
        </tr><tr>
            <td><code>SNAPSHOT_THEN_SUBSCRIBE</code></td>
            <td><code>2</code></td>
            <td><p>The stream will serve a snapshot of the diagnostics data at the time of
connection, then subsequent calls to the stream will hang until
new diagnostics data is available.</p>
</td>
        </tr><tr>
            <td><code>SUBSCRIBE</code></td>
            <td><code>3</code></td>
            <td><p>Calls to the stream will hang until new diagnostics data is available. Between calls to
the stream, newly arrived data is buffered.</p>
</td>
        </tr></table>

### DataType {#DataType}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#80)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INSPECT</code></td>
            <td><code>1</code></td>
            <td><p>Complete inspect hierarchies on the system.</p>
</td>
        </tr></table>



## **TABLES**

### StreamParameters {#StreamParameters}


*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#86)*

<p>Parameters needed to configure a stream of diagnostics information.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>data_type</code></td>
            <td>
                <code><a class='link' href='#DataType'>DataType</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/DataType] that specifies the diagnostics data type
to stream to the client.
NOTE: REQUIRED</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>stream_mode</code></td>
            <td>
                <code><a class='link' href='#StreamMode'>StreamMode</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/StreamMode] that specifies how the
streaming server provides streamed results.
NOTE: REQUIRED</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
            <td><p>A [fuchsia.diagnostics/Format] that specifies how to format the returned
diagnostics data.
NOTE: REQUIRED</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SelectorArgument'>SelectorArgument</a>&gt;</code>
            </td>
            <td><p>A vector of [fuchsia.diagnostics/SelectorArgument] which
provide additional filters to scope data streams with. If the argument is not provided,
or the vector is empty, all available results are returned.</p>
</td>
        </tr></table>

### ComponentSelector {#ComponentSelector}


*Defined in [fuchsia.diagnostics/selector.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#46)*

<p>ComponentSelector encodes path to a component that is being selected for.
The <code>component_moniker</code> specifies a pattern of component relative monikers which
identify components being selected for.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>moniker_segments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringSelector'>StringSelector</a>&gt;[25]</code>
            </td>
            <td><p>Vector encoding the a pattern for monikers of components being selected for.
These monikers are child-monikers relative to a &quot;root&quot; hierarchy that the archivist
is aware of.</p>
<p>There must be at least one StringSelector provided, which
specifies the component names that are matched by
the current selector.
TODO(4601): Investigate options for introduction of recursive wildcards.</p>
</td>
        </tr></table>

### TreeSelector {#TreeSelector}


*Defined in [fuchsia.diagnostics/selector.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#67)*

<p>TreeSelector represents a selection request on a nested structure where each
nested node has properties that can be retrieved. The node_path specifies which
nodes we search through, and the target_properties specify which properties to
look for on the matched nodes.</p>
<p>Given that a Tree Selector has two sections, <object node selector>:<property selector>,
in the absence of an optional property_selector, we return the subtree of all nodes specified
by the object node selector.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>node_path</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StringSelector'>StringSelector</a>&gt;[100]</code>
            </td>
            <td><p>A vector of StringSelectors which serve as a pattern matcher
for paths through a hierarchy of named nodes.</p>
<p>This field is required.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>target_properties</code></td>
            <td>
                <code><a class='link' href='#StringSelector'>StringSelector</a></code>
            </td>
            <td><p>A StringSelector which serves as a pattern matcher for
string-named properties on a node in a data hierarchy.</p>
<p>This field is optional. Without a property selector, the TreeSelector
will select the entire subtree of all nodes selected by the node_path.</p>
</td>
        </tr></table>



## **UNIONS**

### Archive_ReadInspect_Result {#Archive_ReadInspect_Result}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#127)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Archive_ReadInspect_Response'>Archive_ReadInspect_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#AccessorError'>AccessorError</a></code>
            </td>
            <td></td>
        </tr></table>

### Reader_GetSnapshot_Result {#Reader_GetSnapshot_Result}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#166)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_GetSnapshot_Response'>Reader_GetSnapshot_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ReaderError'>ReaderError</a></code>
            </td>
            <td></td>
        </tr></table>

### BatchIterator_GetNext_Result {#BatchIterator_GetNext_Result}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#193)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BatchIterator_GetNext_Response'>BatchIterator_GetNext_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ReaderError'>ReaderError</a></code>
            </td>
            <td></td>
        </tr></table>



## **XUNIONS**

### SelectorArgument {#SelectorArgument}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#39)*

<p>Argument used for Archive selectors, can be either the pre-parsed
fidl struct or string representation.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>structured_selector</code></td>
            <td>
                <code><a class='link' href='#Selector'>Selector</a></code>
            </td>
            <td><p>A Selector defining a pattern-matcher which selects for components within a hierarchy
and properties in a data hierarchy namespaced by component.</p>
</td>
        </tr><tr>
            <td><code>raw_selector</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>A raw string representing a [fuchsia.diagnostics/Selector].
The Selector defines a pattern-matcher which selects for components within a hierarchy
and properties in a data hierarchy namespaced by component.
NOTE: All StringSelectors parsed from the raw_selector will be interperetted in
string_pattern mode, giving significance to special characters.
TODO(4601): Link to in-tree documentation for raw selector strings.</p>
</td>
        </tr></table>

### FormattedContent {#FormattedContent}
*Defined in [fuchsia.diagnostics/reader.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#55)*

<p>A fidl union containing a complete hierarchy of structured diagnostics
data, such that the content can be parsed into a file by itself.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>json</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>A diagnostics schema encoded as json.
The VMO will contain up to 1mb of diagnostics data.</p>
</td>
        </tr><tr>
            <td><code>text</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>A diagnostics schema encoded as text.
The VMO will contain up to 1mb of diagnostics data.</p>
</td>
        </tr></table>

### StringSelector {#StringSelector}
*Defined in [fuchsia.diagnostics/selector.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#20)*

<p>StringSelector is an xunion defining different ways to describe a pattern to match
strings against.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>string_pattern</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>This is a provided string that defines a pattern to
match against. The parser treats asterisks (*), colons (:) and backslashes
() as special characters.</p>
<p>If you wish to match against literal asterisks (*), they must be escaped.
If you wish to match against literal backslashes (), they must be escaped.
If you wish to match against literal colons (:), they must be escaped.</p>
<p>eg: abc will match any string with the exact name &quot;abc&quot;.
eg: a* will match any string with the exact name &quot;a*&quot;.
eg: a\* will match any that starts with exactly &quot;a&quot;.
eg: a* will match any string that starts with &quot;a&quot;.
eg: a<em>b will match any string that starts with a and ends with b.
eg: a</em>b*c will match any string that starts with a and ends with c, with <code>b</code>
in the middle.</p>
</td>
        </tr><tr>
            <td><code>exact_match</code></td>
            <td>
                <code>string[100]</code>
            </td>
            <td><p>This is a provided string that defines an exact string to match against. No
characters are treated as special, or carry special syntax.</p>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAXIMUM_RAW_SELECTOR_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#11">MAXIMUM_RAW_SELECTOR_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The size bound of 1024 is a reasonably low size restriction that meets most
canonical selectors we've ecountered.</p>
</td>
        </tr>
    <tr id="MAXIMUM_ENTRIES_PER_BATCH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/reader.fidl#15">MAXIMUM_ENTRIES_PER_BATCH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The size 64 was chosen because entries in batches are handles to
VMOs and there is a limit of 64 handles per fidl message.</p>
</td>
        </tr>
    <tr id="MAXIMUM_STRING_SELECTOR_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#8">MAXIMUM_STRING_SELECTOR_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAXIMUM_MONIKER_SEGMENTS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#12">MAXIMUM_MONIKER_SEGMENTS</a></td>
            <td>
                    <code>25</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="MAXIMUM_DATA_HIERARCHY_DEPTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics/selector.fidl#16">MAXIMUM_DATA_HIERARCHY_DEPTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    
</table>



