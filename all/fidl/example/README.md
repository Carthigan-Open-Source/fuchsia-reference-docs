[TOC]

# example


## **PROTOCOLS**

## ExampleProtocol {#ExampleProtocol}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#22)*


### Method {#example/ExampleProtocol.Method}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>arg</code></td>
            <td>
                <code><a class='link' href='../exampleusing/'>exampleusing</a>/<a class='link' href='../exampleusing/#Empty'>Empty</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### ExampleOfUseOfAliases {#ExampleOfUseOfAliases}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleOfUseOfAliases.field_of_u32">
            <td><code>field_of_u32</code></td>
            <td>
                <code><a class='link' href='#u32'>u32</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_at_most_five_of_string">
            <td><code>field_of_vec_at_most_five_of_string</code></td>
            <td>
                <code><a class='link' href='#vec_at_most_five'>vec_at_most_five</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_at_most_five_of_uint32">
            <td><code>field_of_vec_at_most_five_of_uint32</code></td>
            <td>
                <code><a class='link' href='#vec_at_most_five'>vec_at_most_five</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_of_strings">
            <td><code>field_of_vec_of_strings</code></td>
            <td>
                <code><a class='link' href='#vec_of_strings'>vec_of_strings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_of_strings_at_most_nine">
            <td><code>field_of_vec_of_strings_at_most_nine</code></td>
            <td>
                <code><a class='link' href='#vec_of_strings'>vec_of_strings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_of_strings_at_most_5">
            <td><code>field_of_vec_of_strings_at_most_5</code></td>
            <td>
                <code><a class='link' href='#vec_of_strings_at_most_5'>vec_of_strings_at_most_5</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_vec_at_most_5_of_reference_me">
            <td><code>field_of_vec_at_most_5_of_reference_me</code></td>
            <td>
                <code><a class='link' href='#vec_at_most_5'>vec_at_most_5</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_channel">
            <td><code>field_of_channel</code></td>
            <td>
                <code><a class='link' href='#channel'>channel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_client_end">
            <td><code>field_of_client_end</code></td>
            <td>
                <code><a class='link' href='#client_end'>client_end</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleOfUseOfAliases.field_of_nullable_client_end">
            <td><code>field_of_nullable_client_end</code></td>
            <td>
                <code><a class='link' href='#client_end'>client_end</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ExampleStruct {#ExampleStruct}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct.member">
            <td><code>member</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Foo {#Foo}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/struct_default_value_enum_library_reference/example.test.fidl#5)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Foo.field">
            <td><code>field</code></td>
            <td>
                <code><a class='link' href='../dependent/'>dependent</a>/<a class='link' href='../dependent/#MyEnum'>MyEnum</a></code>
            </td>
            <td></td>
            <td><a class='link' href='../dependent/'>dependent</a>/<a class='link' href='../dependent/#MyEnum.A'>MyEnum.A</a></td>
        </tr>
</table>



## **ENUMS**

### ExampleEnum {#ExampleEnum}
Type: <code>uint32</code>

*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#16)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleEnum.MEMBER">
            <td><code>MEMBER</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### obj_type {#obj_type}
Type: <code>uint32</code>

*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="obj_type.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="obj_type.CHANNEL">
            <td><code>CHANNEL</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ExampleTable {#ExampleTable}


*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#34)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExampleTable.member">
            <td>1</td>
            <td><code>member</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ExampleUnion {#ExampleUnion}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#43)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleUnion.variant">
            <td><code>variant</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### ExampleXUnion {#ExampleXUnion}
*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleXUnion.variant">
            <td><code>variant</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### ExampleBits {#ExampleBits}
Type: <code>uint32</code>

*Defined in [example/example.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleBits.MEMBER">
            <td>MEMBER</td>
            <td>1</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="EXAMPLE_CONST">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#13">EXAMPLE_CONST</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TypeAlias">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/placement_of_attributes/example.test.fidl#40">TypeAlias</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr><tr id="channel">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#24">channel</a></td>
            <td>
                <code>handle</code></td>
            <td></td>
        </tr><tr id="client_end">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#25">client_end</a></td>
            <td>
                <code>handle</code></td>
            <td></td>
        </tr><tr id="u32">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#19">u32</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr><tr id="vec_at_most_5">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#23">vec_at_most_5</a></td>
            <td>
                <code>example/vector</code>[<code>5</code>]</td>
            <td></td>
        </tr><tr id="vec_at_most_five">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#20">vec_at_most_five</a></td>
            <td>
                <code>example/vector</code>[<code>5</code>]</td>
            <td></td>
        </tr><tr id="vec_of_strings">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#21">vec_of_strings</a></td>
            <td>
                <code>vector</code></td>
            <td></td>
        </tr><tr id="vec_of_strings_at_most_5">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/testdata/type_aliases/example.test.fidl#22">vec_of_strings_at_most_5</a></td>
            <td>
                <code>vector</code>[<code>5</code>]</td>
            <td></td>
        </tr></table>

