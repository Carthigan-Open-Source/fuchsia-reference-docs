<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.handleraii.test



## **PROTOCOLS**

## HandleProvider {#HandleProvider}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=56)*



### GetArrayOfArrayOfArrayOfHandle {#HandleProvider.GetArrayOfArrayOfArrayOfHandle}



#### Request {#HandleProvider.GetArrayOfArrayOfArrayOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfArrayOfArrayOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfArrayOfHandleStruct {#HandleProvider.GetArrayOfArrayOfArrayOfHandleStruct}



#### Request {#HandleProvider.GetArrayOfArrayOfArrayOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfArrayOfArrayOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfHandle {#HandleProvider.GetArrayOfArrayOfHandle}



#### Request {#HandleProvider.GetArrayOfArrayOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfArrayOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfHandleStruct {#HandleProvider.GetArrayOfArrayOfHandleStruct}



#### Request {#HandleProvider.GetArrayOfArrayOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfArrayOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>

### GetArrayOfHandle {#HandleProvider.GetArrayOfHandle}



#### Request {#HandleProvider.GetArrayOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>event[2]</code>
            </td>
        </tr></table>

### GetArrayOfHandleStruct {#HandleProvider.GetArrayOfHandleStruct}



#### Request {#HandleProvider.GetArrayOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[2]</code>
            </td>
        </tr></table>

### GetArrayStruct {#HandleProvider.GetArrayStruct}



#### Request {#HandleProvider.GetArrayStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetArrayStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArrayStruct'>ArrayStruct</a></code>
            </td>
        </tr></table>

### GetHandle {#HandleProvider.GetHandle}



#### Request {#HandleProvider.GetHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### GetHandleStruct {#HandleProvider.GetHandleStruct}



#### Request {#HandleProvider.GetHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### GetHandleStructOptionalStruct {#HandleProvider.GetHandleStructOptionalStruct}



#### Request {#HandleProvider.GetHandleStructOptionalStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleStructOptionalStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStructOptionalStruct'>HandleStructOptionalStruct</a></code>
            </td>
        </tr></table>

### GetHandleStructStruct {#HandleProvider.GetHandleStructStruct}



#### Request {#HandleProvider.GetHandleStructStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetHandleStructStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStructStruct'>HandleStructStruct</a></code>
            </td>
        </tr></table>

### GetHandleTable {#HandleProvider.GetHandleTable}



#### Request {#HandleProvider.GetHandleTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fields</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTable'>HandleTable</a></code>
            </td>
        </tr></table>

### GetHandleTableStruct {#HandleProvider.GetHandleTableStruct}



#### Request {#HandleProvider.GetHandleTableStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fields</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleTableStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTableStruct'>HandleTableStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnion {#HandleProvider.GetHandleUnion}



#### Request {#HandleProvider.GetHandleUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
        </tr></table>

### GetHandleUnionOptionalStruct {#HandleProvider.GetHandleUnionOptionalStruct}



#### Request {#HandleProvider.GetHandleUnionOptionalStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleUnionOptionalStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionOptionalStruct'>HandleUnionOptionalStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnionStruct {#HandleProvider.GetHandleUnionStruct}



#### Request {#HandleProvider.GetHandleUnionStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetHandleUnionStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a></code>
            </td>
        </tr></table>

### GetMixed1 {#HandleProvider.GetMixed1}



#### Request {#HandleProvider.GetMixed1_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetMixed1_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[2]</code>
            </td>
        </tr></table>

### GetMixed2 {#HandleProvider.GetMixed2}



#### Request {#HandleProvider.GetMixed2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetMixed2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;array&gt;</code>
            </td>
        </tr></table>

### GetMultiArgs {#HandleProvider.GetMultiArgs}



#### Request {#HandleProvider.GetMultiArgs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetMultiArgs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### GetMultiFieldStruct {#HandleProvider.GetMultiFieldStruct}



#### Request {#HandleProvider.GetMultiFieldStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HandleProvider.GetMultiFieldStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#MultiFieldStruct'>MultiFieldStruct</a></code>
            </td>
        </tr></table>

### GetOptionalHandleStruct {#HandleProvider.GetOptionalHandleStruct}



#### Request {#HandleProvider.GetOptionalHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetOptionalHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleTableStruct {#HandleProvider.GetOptionalHandleTableStruct}



#### Request {#HandleProvider.GetOptionalHandleTableStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>fields</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetOptionalHandleTableStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTableStruct'>HandleTableStruct</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleUnion {#HandleProvider.GetOptionalHandleUnion}



#### Request {#HandleProvider.GetOptionalHandleUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetOptionalHandleUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleUnionStruct {#HandleProvider.GetOptionalHandleUnionStruct}



#### Request {#HandleProvider.GetOptionalHandleUnionStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetOptionalHandleUnionStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a>?</code>
            </td>
        </tr></table>

### GetVectorOfHandle {#HandleProvider.GetVectorOfHandle}



#### Request {#HandleProvider.GetVectorOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;event&gt;</code>
            </td>
        </tr></table>

### GetVectorOfHandleStruct {#HandleProvider.GetVectorOfHandleStruct}



#### Request {#HandleProvider.GetVectorOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfHandle {#HandleProvider.GetVectorOfVectorOfHandle}



#### Request {#HandleProvider.GetVectorOfVectorOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count1</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count2</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfVectorOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;event&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfHandleStruct {#HandleProvider.GetVectorOfVectorOfHandleStruct}



#### Request {#HandleProvider.GetVectorOfVectorOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count1</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count2</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfVectorOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfVectorOfHandle {#HandleProvider.GetVectorOfVectorOfVectorOfHandle}



#### Request {#HandleProvider.GetVectorOfVectorOfVectorOfHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count1</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count2</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count3</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfVectorOfVectorOfHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;vector&lt;event&gt;&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfVectorOfHandleStruct {#HandleProvider.GetVectorOfVectorOfVectorOfHandleStruct}



#### Request {#HandleProvider.GetVectorOfVectorOfVectorOfHandleStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count1</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count2</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>count3</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorOfVectorOfVectorOfHandleStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorStruct {#HandleProvider.GetVectorStruct}



#### Request {#HandleProvider.GetVectorStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#HandleProvider.GetVectorStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorStruct'>VectorStruct</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ArrayStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ArrayStruct data-text="ArrayStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=30)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArrayStruct.a">
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStruct data-text="HandleStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleStructOptionalStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStructOptionalStruct data-text="HandleStructOptionalStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStructOptionalStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleStructStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStructStruct data-text="HandleStructStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStructStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleTableStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleTableStruct data-text="HandleTableStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleTableStruct.t">
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#HandleTable'>HandleTable</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionOptionalStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleUnionOptionalStruct data-text="HandleUnionOptionalStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionOptionalStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleUnionStruct data-text="HandleUnionStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=39)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MultiFieldStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#MultiFieldStruct data-text="MultiFieldStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MultiFieldStruct.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MultiFieldStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MultiFieldStruct.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VectorStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VectorStruct data-text="VectorStruct"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorStruct.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### HandleTable [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleTable data-text="HandleTable"}


*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=47)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HandleTable.h1">
            <td>1</td>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="HandleTable.h2">
            <td>2</td>
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### HandleUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleUnion data-text="HandleUnion"}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="HandleUnion.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="HandleUnion.h2">
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td>
</td>
        </tr></table>







