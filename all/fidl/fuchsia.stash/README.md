<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.stash



## **PROTOCOLS**

## GetIterator {#GetIterator}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=63)*

<p>The iterator returned when a series of keys are being read. Returns an
empty vector when there are no more remaining KeyValues.</p>


### GetNext {#GetIterator.GetNext}



#### Request {#GetIterator.GetNext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#GetIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>kvs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#KeyValue'>KeyValue</a>&gt;</code>
            </td>
        </tr></table>

## ListIterator {#ListIterator}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=55)*

<p>The iterator returned when a series of keys are being listed. Returns an
empty vector when there are no more remaining ListItems.</p>


### GetNext {#ListIterator.GetNext}



#### Request {#ListIterator.GetNext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ListIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ListItem'>ListItem</a>&gt;</code>
            </td>
        </tr></table>

## SecureStore {#SecureStore}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=149)*

<p>Interface used to interact with a given client's key/value store. The bytes
type is disabled in this store.</p>


### CreateAccessor {#SecureStore.CreateAccessor}

<p>Creates a accessor for interacting with the store. The resulting
interface can be used to inspect and modify the state of the store.</p>


#### Request {#SecureStore.CreateAccessor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>read_only</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>accessor_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StoreAccessor'>StoreAccessor</a>&gt;</code>
            </td>
        </tr></table>



### Identify {#SecureStore.Identify}

<p>Identify should be called at the beginning of a connection to identify
which client service's store is to be accessed. In the future this will
be deprecated in favor of component monikers, and each client will only
be able to access its own store.</p>


#### Request {#SecureStore.Identify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



## Store {#Store}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=122)*

<p>Interface used to interact with a given client's key/value store</p>


### CreateAccessor {#Store.CreateAccessor}

<p>Creates a accessor for interacting with the store. The resulting
interface can be used to inspect and modify the state of the store.</p>


#### Request {#Store.CreateAccessor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>read_only</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>accessor_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StoreAccessor'>StoreAccessor</a>&gt;</code>
            </td>
        </tr></table>



### Identify {#Store.Identify}

<p>Identify should be called at the beginning of a connection to identify
which client service's store is to be accessed. In the future this will
be deprecated in favor of component monikers, and each client will only
be able to access its own store.</p>


#### Request {#Store.Identify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



## Store2 {#Store2}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=142)*

<p>A copy of |Store| in all but name. Behaves identically to |Store|.
See: fxbug.dev/48802</p>


### CreateAccessor {#Store2.CreateAccessor}

<p>Creates a accessor for interacting with the store. The resulting
interface can be used to inspect and modify the state of the store.</p>


#### Request {#Store2.CreateAccessor_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>read_only</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>accessor_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StoreAccessor'>StoreAccessor</a>&gt;</code>
            </td>
        </tr></table>



### Identify {#Store2.Identify}

<p>Identify should be called at the beginning of a connection to identify
which client service's store is to be accessed. In the future this will
be deprecated in favor of component monikers, and each client will only
be able to access its own store.</p>


#### Request {#Store2.Identify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



## StoreAccessor {#StoreAccessor}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=70)*

<p>The interface returned when a new accessor is created.</p>


### Commit {#StoreAccessor.Commit}

<p>Atomically causes all of the state modifications that happened in this
accessor to take place.</p>


#### Request {#StoreAccessor.Commit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### DeletePrefix {#StoreAccessor.DeletePrefix}

<p>Deletes the all keys under a given prefix.</p>


#### Request {#StoreAccessor.DeletePrefix_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### DeleteValue {#StoreAccessor.DeleteValue}

<p>Deletes a single value in the store. Does nothing if the value doesn't
exist. Commit() must be called for this change to take effect.</p>


#### Request {#StoreAccessor.DeleteValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>



### Flush {#StoreAccessor.Flush}

<p>Atomically causes all of the state modifications that happened
in this accessor to take place, returning only when those
modifications were written to disk.
This operation is equivalent to Commit.
Returns a FlushError if this operations could not be committed.</p>


#### Request {#StoreAccessor.Flush_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#StoreAccessor.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StoreAccessor_Flush_Result'>StoreAccessor_Flush_Result</a></code>
            </td>
        </tr></table>

### GetPrefix {#StoreAccessor.GetPrefix}

<p>Reads the values of all keys under a given prefix.</p>


#### Request {#StoreAccessor.GetPrefix_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>it</code></td>
            <td>
                <code>request&lt;<a class='link' href='#GetIterator'>GetIterator</a>&gt;</code>
            </td>
        </tr></table>



### GetValue {#StoreAccessor.GetValue}

<p>Gets a single value from the store.</p>


#### Request {#StoreAccessor.GetValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response {#StoreAccessor.GetValue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a>?</code>
            </td>
        </tr></table>

### ListPrefix {#StoreAccessor.ListPrefix}

<p>Lists all keys under a given prefix.</p>


#### Request {#StoreAccessor.ListPrefix_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>it</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ListIterator'>ListIterator</a>&gt;</code>
            </td>
        </tr></table>



### SetValue {#StoreAccessor.SetValue}

<p>Sets a single value in the store. Overwrites existing values. Commit()
must be called for this change to take effect.</p>


#### Request {#StoreAccessor.SetValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### KeyValue [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#KeyValue data-text="KeyValue"}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=29)*

<p>KeyValue is used when a series of keys are being read, or the default state
for the store is being set.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="KeyValue.key">
            <td><code>key</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="KeyValue.val">
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ListItem  {#ListItem data-text="ListItem"}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=22)*

<p>ListItem is returned when a series of keys are being listed.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListItem.key">
            <td><code>key</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ListItem.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ValueType'>ValueType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StoreAccessor_Flush_Response  {#StoreAccessor_Flush_Response data-text="StoreAccessor_Flush_Response"}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=117)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### FlushError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlushError}
Type: <code>uint32</code>

*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=45)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlushError.READ_ONLY">
            <td><code>READ_ONLY</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FlushError.COMMIT_FAILED">
            <td><code>COMMIT_FAILED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### ValueType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ValueType}
Type: <code>uint8</code>

*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=13)*

<p>ValueType encodes a type for a field in the store</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ValueType.INT_VAL">
            <td><code>INT_VAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ValueType.FLOAT_VAL">
            <td><code>FLOAT_VAL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ValueType.BOOL_VAL">
            <td><code>BOOL_VAL</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ValueType.STRING_VAL">
            <td><code>STRING_VAL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ValueType.BYTES_VAL">
            <td><code>BYTES_VAL</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### StoreAccessor_Flush_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StoreAccessor_Flush_Result data-text="StoreAccessor_Flush_Result"}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StoreAccessor_Flush_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StoreAccessor_Flush_Response'>StoreAccessor_Flush_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StoreAccessor_Flush_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FlushError'>FlushError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Value [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Value data-text="Value"}
*Defined in [fuchsia.stash/stash.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=35)*

<p>Value holds a value for a given key.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Value.intval">
            <td><code>intval</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.floatval">
            <td><code>floatval</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.boolval">
            <td><code>boolval</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.stringval">
            <td><code>stringval</code></td>
            <td>
                <code>string[12000]</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.bytesval">
            <td><code>bytesval</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_KEY_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=10">MAX_KEY_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_STRING_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stash/stash.fidl;l=9">MAX_STRING_SIZE</a></td>
            <td>
                    <code>12000</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Strings over 12 kb will be tossed. This number is chosen arbitrarily, if you
think it should be higher just ask.</p>

</td>
        </tr>
    
</table>



