[TOC]

# fuchsia.shell


## **PROTOCOLS**

## Shell {#Shell}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#194)*

<p>Defines the protocol to communicate with a shell interpreter.</p>

### AddNodes {#fuchsia.shell/Shell.AddNodes}

<p>Adds nodes to the AST. This message can be used several time to build an AST.</p>
<ul>
<li><code>context_id</code> the id for the execution context. Instructions without a container are
added to the context's pending instructions. All other nodes without a container are
added to the interpreter AST.</li>
<li><code>nodes</code> all the node to be inserted. Children must be inserted before their container.
That means that you should do a depth first traversal of your graph to generate these
calls.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeDefinition'>NodeDefinition</a>&gt;</code>
            </td>
        </tr></table>



### CreateExecutionContext {#fuchsia.shell/Shell.CreateExecutionContext}

<p>Creates an execution context. An execution context can be a very small chunk of code.
For example, with a command line interface for which the user types an instruction and
then hits enter, each instruction will be in it's own execution context. However, they all
share the same isolate which stores globals. Each global variable definition in an
execution context is created at the isolate level (and, therefore, accessible from other
execution context).</p>
<ul>
<li><code>context_id</code> the id for the context. This id is provided by the client which must ensure
that the id is unique. A context_id can be reused as soon as OnExecutionDone is
received.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### DumpExecutionContext {#fuchsia.shell/Shell.DumpExecutionContext}

<p>Dumps all the pending instructions. This generates an OnTextResult event for each pending
instruction with a brief description of that instruction.
When everything is dumped, OnDumpDone is called. Only the instructions successfully added
are dumped.</p>
<ul>
<li><code>context_id</code> the id for the execution context previously created with
CreateExecutionContext.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ExecuteExecutionContext {#fuchsia.shell/Shell.ExecuteExecutionContext}

<p>Executes all the pending instructions. This can generate one or several errors using
OnError.
When the execution is finished (all the pending instructions have been handled),
OnExecutionDone is called.
This will execute all the instructions added to the execution context is received.
It is illegal to add more instructions once this function has been called.
If you need to execute more instructions, you need to create another execution context.</p>
<ul>
<li><code>context_id</code> the id for the execution context previously created with
CreateExecutionContext.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### LoadGlobal {#fuchsia.shell/Shell.LoadGlobal}

<p>Loads the value of the global variable specified by name.
This gives the value for the interpreter associated with the connection. The value is
independent from an execution context. However, if one or several execution contexts are
running when this method is called, the value of the variable is just a snapshot value (it
may be modified later by the running code).</p>
<p>The return value is a set of nodes; the node ids are assumed to be their index in the
vector + 1 (node id 0 is reserved for null).</p>
<ul>
<li>
<p><code>name</code> the name of the variable to load.</p>
</li>
<li>
<p><code>nodes</code> all the node needed to reconstruct the value. The last node in the vector is the
root node. All nodes are implicitly numbered starting at one for the first node in the
vector.
if the vector is empty, the value is undefined.</p>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr></table>

### OnDumpDone {#fuchsia.shell/Shell.OnDumpDone}

<p>Signals that the shell has dumped all the pending instructions.</p>
<ul>
<li><code>context_id</code> the execution context id.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### OnError {#fuchsia.shell/Shell.OnError}

<p>Called each time the shell detects an error. This method can be called several times.
The execution is done (started with ExecuteExecutionContext) when OnExecutionDone is
received by the client.</p>
<ul>
<li><code>context_id</code> when the error is generated by an execution context, the id of the context.
Zero otherwise.</li>
<li><code>locations</code>
For runtime errors, this is the stack frame (inner location first).
For semantic errors, this is the location of the error (only one item).
For global errors (not relative to a file), this is empty.</li>
<li><code>error_message</code> the text message for the error.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>locations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Location'>Location</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>error_message</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnExecutionDone {#fuchsia.shell/Shell.OnExecutionDone}

<p>Signals that the shell has handled all the pending instructions.
This will be called exactly once when the ExecutionContext is completely finished (the
execution starts when ExecuteExecutionContext is received).
Once this event is called, the execution context is destroyed.</p>
<ul>
<li><code>context_id</code> the execution context id.</li>
<li><code>result</code> the result of the execution.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ExecuteResult'>ExecuteResult</a></code>
            </td>
        </tr></table>

### OnResult {#fuchsia.shell/Shell.OnResult}

<p>Called when an execution context has a result (emit_result instruction). If the result is
too big to fit into one message, this event is called several times.
This event can be called several times for one context if several emit_result instructions
are used.</p>
<ul>
<li><code>context_id</code> the execution context id.</li>
<li><code>nodes</code> the nodes of the result. The last node of OnResult for which partial_result is
false is the root node which defines the result (all the other nodes are children of
this node). All nodes are implicitly numbered starting at one for the first node in the
vector.</li>
<li><code>partial_result</code> if true, the result is partial and at least one other event will be
called. All the nodes must be used to reconstruct the original value.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>nodes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Node'>Node</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>partial_result</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### OnTextResult {#fuchsia.shell/Shell.OnTextResult}

<p>Called when an execution context has a textual result. If the result is too big to fit
into one message, this event is called several times.
This method is temporary. We will define something more powerful later (streams like stdio,
typed results, ...).
This method can be called several times.
The execution is done (started with ExecuteExecutionContext) when OnExecutionDone is
received by the client.</p>
<ul>
<li><code>context_id</code> the execution context id.</li>
<li><code>result</code> the text of the result.</li>
<li><code>partial_result</code> if true, the result is partial and at least one other event will be
called. All the results must be concatenated to reconstruct the original text.</li>
</ul>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>context_id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>partial_result</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### Shutdown {#fuchsia.shell/Shell.Shutdown}

<p>Delete the current interpreter. The server will close the other side of the channel.</p>
<ul>
<li><code>errors</code> all the errors found by the interpreter during the shutdown (it should be
empty).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>errors</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### Addition {#Addition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#133)*

<p>Defines an addition.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>with_exceptions</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Throws an exception if we have an overflow or an underflow.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Left term.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Right term.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Assignment {#Assignment}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#125)*

<p>Defines an assignment.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>destination</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The destination. It must be a L Value.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The source. It's an expression.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### IntegerLiteral {#IntegerLiteral}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#88)*

<p>Defines an integer value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>absolute_value</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>The absolute value of the value. The first value in the vector is the less significant 64
bits.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>negative</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the value is negative (-absolute_value).
There is no negative zero. That means that, for zero, negative should be false.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NodeDefinition {#NodeDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#171)*

<p>Defines a node which has to be inserted in the AST. The node will stay pending until it is used
by another node.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>node_id</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Id of the node.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>node</code></td>
            <td>
                <code><a class='link' href='#Node'>Node</a></code>
            </td>
            <td><p>The node to be defined.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>root_node</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, instruction nodes are added to the context's pending instructions and other nodes
are added to the interpreter AST.</p>
<p>For instructions, root_node true means that instructions have to be executed immediately
(in fact when ExecuteExecutionContext will be called).</p>
<p>For other nodes (namespaces, classes, functions, globals) root_node true means that the
node is directly attached to the AST root node. Root nodes stay alive across multiple
executions. They are available each time ExecuteExecutionContext is called even if they
have been defined before another call of ExecuteExecutionContext.</p>
<p>When root_node is false, the node is pending and must be used by another node before
ExecuteExecutionContext is called.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NodeId {#NodeId}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#20)*

<p>Defines a unique identifier for an AST node.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>file_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The id of the file.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>node_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The id of the node for that file.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ObjectDefinition {#ObjectDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#105)*

<p>Defines an object value.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>fields</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeId'>NodeId</a>&gt;</code>
            </td>
            <td><p>A list of nodes of type ObjectFieldDefinition corresponding to the fields of this object.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>object_schema</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ObjectFieldDefinition {#ObjectFieldDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#97)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>object_field_schema</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The schema of this field.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The nodeid containing the value of this field.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ObjectFieldSchemaDefinition {#ObjectFieldSchemaDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#66)*

<p>A definition of a field of an object.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ShellType'>ShellType</a></code>
            </td>
            <td><p>The type of the field.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the field.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ObjectSchemaDefinition {#ObjectSchemaDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>fields</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NodeId'>NodeId</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VariableDefinition {#VariableDefinition}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#113)*

<p>Defines a variable.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the variable.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ShellType'>ShellType</a></code>
            </td>
            <td><p>The type of the variable.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>mutable_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the variable can be modified afterward.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>initial_value</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The node which defines the initial value.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BuiltinType {#BuiltinType}
Type: <code>uint32</code>

*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#34)*

<p>Defines the builtin types.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>BOOL</code></td>
            <td><code>0</code></td>
            <td><p>A Boolean (true/false).</p>
</td>
        </tr><tr>
            <td><code>CHAR</code></td>
            <td><code>1</code></td>
            <td><p>An unicode character.</p>
</td>
        </tr><tr>
            <td><code>STRING</code></td>
            <td><code>2</code></td>
            <td><p>A UTF8 string.</p>
</td>
        </tr><tr>
            <td><code>INT8</code></td>
            <td><code>3</code></td>
            <td><p>8 bit signed integer.</p>
</td>
        </tr><tr>
            <td><code>UINT8</code></td>
            <td><code>4</code></td>
            <td><p>8 bit unsigned integer.</p>
</td>
        </tr><tr>
            <td><code>INT16</code></td>
            <td><code>5</code></td>
            <td><p>16 bit signed integer.</p>
</td>
        </tr><tr>
            <td><code>UINT16</code></td>
            <td><code>6</code></td>
            <td><p>16 bit unsigned integer.</p>
</td>
        </tr><tr>
            <td><code>INT32</code></td>
            <td><code>7</code></td>
            <td><p>32 bit signed integer.</p>
</td>
        </tr><tr>
            <td><code>UINT32</code></td>
            <td><code>8</code></td>
            <td><p>32 bit unsigned integer.</p>
</td>
        </tr><tr>
            <td><code>INT64</code></td>
            <td><code>9</code></td>
            <td><p>64 bit signed integer.</p>
</td>
        </tr><tr>
            <td><code>UINT64</code></td>
            <td><code>10</code></td>
            <td><p>64 bit unsigned integer.</p>
</td>
        </tr><tr>
            <td><code>INTEGER</code></td>
            <td><code>11</code></td>
            <td><p>Infinite precision integer (signed).</p>
</td>
        </tr><tr>
            <td><code>FLOAT32</code></td>
            <td><code>12</code></td>
            <td><p>32 bit floating-point.</p>
</td>
        </tr><tr>
            <td><code>FLOAT64</code></td>
            <td><code>13</code></td>
            <td><p>64 bit floating-point.</p>
</td>
        </tr></table>

### ExecuteResult {#ExecuteResult}
Type: <code>uint32</code>

*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#8)*

<p>Result of a ExecutePendingInstructions.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UNDEF</code></td>
            <td><code>0</code></td>
            <td><p>Only used for fields. This will never be used by ExecutePedningInstructions.</p>
</td>
        </tr><tr>
            <td><code>OK</code></td>
            <td><code>1</code></td>
            <td><p>Execution finished without error.</p>
</td>
        </tr><tr>
            <td><code>EXECUTION_ERROR</code></td>
            <td><code>2</code></td>
            <td><p>Execution finished with errors during the execution.</p>
</td>
        </tr><tr>
            <td><code>ANALYSIS_ERROR</code></td>
            <td><code>3</code></td>
            <td><p>Execution finished with errors during the semantic/analysis passes.</p>
</td>
        </tr></table>



## **TABLES**

### Location {#Location}


*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#28)*

<p>Defines a Location for an error.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>node_id</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Defined for error relative to an AST node. For native methods, this is not defined.</p>
</td>
        </tr></table>



## **UNIONS**

### Node {#Node}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#143)*

<p>Defines a node (expression, instruction, ...).</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>integer_literal</code></td>
            <td>
                <code><a class='link' href='#IntegerLiteral'>IntegerLiteral</a></code>
            </td>
            <td><p>An integer value.</p>
</td>
        </tr><tr>
            <td><code>variable_definition</code></td>
            <td>
                <code><a class='link' href='#VariableDefinition'>VariableDefinition</a></code>
            </td>
            <td><p>A variable.</p>
</td>
        </tr><tr>
            <td><code>object_schema</code></td>
            <td>
                <code><a class='link' href='#ObjectSchemaDefinition'>ObjectSchemaDefinition</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>field_schema</code></td>
            <td>
                <code><a class='link' href='#ObjectFieldSchemaDefinition'>ObjectFieldSchemaDefinition</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code><a class='link' href='#ObjectDefinition'>ObjectDefinition</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>object_field</code></td>
            <td>
                <code><a class='link' href='#ObjectFieldDefinition'>ObjectFieldDefinition</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>string_literal</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A string value.</p>
</td>
        </tr><tr>
            <td><code>variable</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The value of a previously defined variable. It refers to a previously created variable
definition using its name.</p>
</td>
        </tr><tr>
            <td><code>emit_result</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>Emits a result. The value of the expression is sent back to the client using OnResult.</p>
</td>
        </tr><tr>
            <td><code>assignment</code></td>
            <td>
                <code><a class='link' href='#Assignment'>Assignment</a></code>
            </td>
            <td><p>Assign an expression (L Value) with the computed value of another expression.</p>
</td>
        </tr><tr>
            <td><code>addition</code></td>
            <td>
                <code><a class='link' href='#Addition'>Addition</a></code>
            </td>
            <td><p>An addition.</p>
</td>
        </tr></table>

### ShellType {#ShellType}
*Defined in [fuchsia.shell/shell.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/shell/fidl/fuchsia.shell/shell.fidl#78)*

<p>Defines a type used by the shell.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>undef</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Undefined type (can be used when the type can be inferred).</p>
</td>
        </tr><tr>
            <td><code>builtin_type</code></td>
            <td>
                <code><a class='link' href='#BuiltinType'>BuiltinType</a></code>
            </td>
            <td><p>A builtin type.</p>
</td>
        </tr><tr>
            <td><code>object_schema</code></td>
            <td>
                <code><a class='link' href='#NodeId'>NodeId</a></code>
            </td>
            <td><p>The NodeId corresponding to an object schema.</p>
</td>
        </tr></table>







