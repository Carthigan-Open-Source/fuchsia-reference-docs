[TOC]

# llcpptest.handleraii.test


## **PROTOCOLS**

## HandleProvider {#HandleProvider}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=58)*


### GetArrayOfArrayOfArrayOfHandle {#HandleProvider.GetArrayOfArrayOfArrayOfHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfArrayOfHandleStruct {#HandleProvider.GetArrayOfArrayOfArrayOfHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfHandle {#HandleProvider.GetArrayOfArrayOfHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>

### GetArrayOfArrayOfHandleStruct {#HandleProvider.GetArrayOfArrayOfHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[3]</code>
            </td>
        </tr></table>

### GetArrayOfHandle {#HandleProvider.GetArrayOfHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>event[2]</code>
            </td>
        </tr></table>

### GetArrayOfHandleStruct {#HandleProvider.GetArrayOfHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[2]</code>
            </td>
        </tr></table>

### GetArrayStruct {#HandleProvider.GetArrayStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ArrayStruct'>ArrayStruct</a></code>
            </td>
        </tr></table>

### GetHandle {#HandleProvider.GetHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### GetHandleStruct {#HandleProvider.GetHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### GetHandleStructOptionalStruct {#HandleProvider.GetHandleStructOptionalStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStructOptionalStruct'>HandleStructOptionalStruct</a></code>
            </td>
        </tr></table>

### GetHandleStructStruct {#HandleProvider.GetHandleStructStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStructStruct'>HandleStructStruct</a></code>
            </td>
        </tr></table>

### GetHandleTable {#HandleProvider.GetHandleTable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fields</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTable'>HandleTable</a></code>
            </td>
        </tr></table>

### GetHandleTableStruct {#HandleProvider.GetHandleTableStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fields</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTableStruct'>HandleTableStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnion {#HandleProvider.GetHandleUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
        </tr></table>

### GetHandleUnionOptionalStruct {#HandleProvider.GetHandleUnionOptionalStruct}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionOptionalStruct'>HandleUnionOptionalStruct</a></code>
            </td>
        </tr></table>

### GetHandleUnionStruct {#HandleProvider.GetHandleUnionStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a></code>
            </td>
        </tr></table>

### GetMixed1 {#HandleProvider.GetMixed1}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>[2]</code>
            </td>
        </tr></table>

### GetMixed2 {#HandleProvider.GetMixed2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;array&gt;</code>
            </td>
        </tr></table>

### GetMultiArgs {#HandleProvider.GetMultiArgs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#MultiFieldStruct'>MultiFieldStruct</a></code>
            </td>
        </tr></table>

### GetOptionalHandleStruct {#HandleProvider.GetOptionalHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>defined</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleTableStruct {#HandleProvider.GetOptionalHandleTableStruct}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleTableStruct'>HandleTableStruct</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleUnion {#HandleProvider.GetOptionalHandleUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>field</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a>?</code>
            </td>
        </tr></table>

### GetOptionalHandleUnionStruct {#HandleProvider.GetOptionalHandleUnionStruct}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#HandleUnionStruct'>HandleUnionStruct</a>?</code>
            </td>
        </tr></table>

### GetVectorOfHandle {#HandleProvider.GetVectorOfHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;event&gt;</code>
            </td>
        </tr></table>

### GetVectorOfHandleStruct {#HandleProvider.GetVectorOfHandleStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfHandle {#HandleProvider.GetVectorOfVectorOfHandle}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;event&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfHandleStruct {#HandleProvider.GetVectorOfVectorOfHandleStruct}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfVectorOfHandle {#HandleProvider.GetVectorOfVectorOfVectorOfHandle}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;vector&lt;event&gt;&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorOfVectorOfVectorOfHandleStruct {#HandleProvider.GetVectorOfVectorOfVectorOfHandleStruct}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;vector&lt;vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;&gt;&gt;</code>
            </td>
        </tr></table>

### GetVectorStruct {#HandleProvider.GetVectorStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#VectorStruct'>VectorStruct</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ArrayStruct {#ArrayStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArrayStruct.a">
            <td><code>a</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct {#HandleStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleStructOptionalStruct {#HandleStructOptionalStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStructOptionalStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleStructStruct {#HandleStructStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStructStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleTableStruct {#HandleTableStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleTableStruct.t">
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#HandleTable'>HandleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionOptionalStruct {#HandleUnionOptionalStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionOptionalStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleUnionStruct {#HandleUnionStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleUnionStruct.u">
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#HandleUnion'>HandleUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MultiFieldStruct {#MultiFieldStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MultiFieldStruct.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MultiFieldStruct.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MultiFieldStruct.h2">
            <td><code>h2</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorStruct {#VectorStruct}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorStruct.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HandleStruct'>HandleStruct</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### HandleTable {#HandleTable}


*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=49)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="HandleTable.h1">
            <td>1</td>
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr><tr id="HandleTable.h2">
            <td>2</td>
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### HandleUnion {#HandleUnion}
*Defined in [llcpptest.handleraii.test/handle_raii.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/handle_raii.test.fidl;l=36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="HandleUnion.h1">
            <td><code>h1</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr><tr id="HandleUnion.h2">
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
            <td></td>
        </tr></table>







