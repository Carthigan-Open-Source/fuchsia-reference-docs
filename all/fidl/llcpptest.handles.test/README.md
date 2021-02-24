[TOC]

# llcpptest.handles.test


## **PROTOCOLS**

## HandleProvider {#HandleProvider}
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=57)*


### GetArrayOfArrayOfArrayOfHandle {#llcpptest.handles.test/HandleProvider.GetArrayOfArrayOfArrayOfHandle}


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

### GetArrayOfArrayOfArrayOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetArrayOfArrayOfArrayOfHandleStruct}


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

### GetArrayOfArrayOfHandle {#llcpptest.handles.test/HandleProvider.GetArrayOfArrayOfHandle}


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

### GetArrayOfArrayOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetArrayOfArrayOfHandleStruct}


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

### GetArrayOfHandle {#llcpptest.handles.test/HandleProvider.GetArrayOfHandle}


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

### GetArrayOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetArrayOfHandleStruct}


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

### GetArrayStruct {#llcpptest.handles.test/HandleProvider.GetArrayStruct}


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

### GetHandle {#llcpptest.handles.test/HandleProvider.GetHandle}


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

### GetHandleStruct {#llcpptest.handles.test/HandleProvider.GetHandleStruct}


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

### GetHandleStructOptionalStruct {#llcpptest.handles.test/HandleProvider.GetHandleStructOptionalStruct}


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

### GetHandleStructStruct {#llcpptest.handles.test/HandleProvider.GetHandleStructStruct}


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

### GetHandleTable {#llcpptest.handles.test/HandleProvider.GetHandleTable}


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

### GetHandleTableStruct {#llcpptest.handles.test/HandleProvider.GetHandleTableStruct}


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

### GetHandleUnion {#llcpptest.handles.test/HandleProvider.GetHandleUnion}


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

### GetHandleUnionOptionalStruct {#llcpptest.handles.test/HandleProvider.GetHandleUnionOptionalStruct}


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

### GetHandleUnionStruct {#llcpptest.handles.test/HandleProvider.GetHandleUnionStruct}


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

### GetMixed1 {#llcpptest.handles.test/HandleProvider.GetMixed1}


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

### GetMixed2 {#llcpptest.handles.test/HandleProvider.GetMixed2}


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

### GetMultiArgs {#llcpptest.handles.test/HandleProvider.GetMultiArgs}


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

### GetMultiFieldStruct {#llcpptest.handles.test/HandleProvider.GetMultiFieldStruct}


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

### GetOptionalHandleStruct {#llcpptest.handles.test/HandleProvider.GetOptionalHandleStruct}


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

### GetOptionalHandleTableStruct {#llcpptest.handles.test/HandleProvider.GetOptionalHandleTableStruct}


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

### GetOptionalHandleUnion {#llcpptest.handles.test/HandleProvider.GetOptionalHandleUnion}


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

### GetOptionalHandleUnionStruct {#llcpptest.handles.test/HandleProvider.GetOptionalHandleUnionStruct}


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

### GetVectorOfHandle {#llcpptest.handles.test/HandleProvider.GetVectorOfHandle}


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

### GetVectorOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetVectorOfHandleStruct}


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

### GetVectorOfVectorOfHandle {#llcpptest.handles.test/HandleProvider.GetVectorOfVectorOfHandle}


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

### GetVectorOfVectorOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetVectorOfVectorOfHandleStruct}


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

### GetVectorOfVectorOfVectorOfHandle {#llcpptest.handles.test/HandleProvider.GetVectorOfVectorOfVectorOfHandle}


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

### GetVectorOfVectorOfVectorOfHandleStruct {#llcpptest.handles.test/HandleProvider.GetVectorOfVectorOfVectorOfHandleStruct}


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

### GetVectorStruct {#llcpptest.handles.test/HandleProvider.GetVectorStruct}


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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=31)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=9)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=23)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=13)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=53)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=44)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=40)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=17)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=27)*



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


*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=48)*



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
*Defined in [llcpptest.handles.test/handles.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/handles.test.fidl;l=35)*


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







