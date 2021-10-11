<link rel="stylesheet" href="../style.css" />

[TOC]

# measuretape





## **STRUCTS**

### AnotherTopLevelThing  {#AnotherTopLevelThing data-text="AnotherTopLevelThing"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AnotherTopLevelThing.just_a_simple_example">
            <td><code>just_a_simple_example</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithAVector  {#StructWithAVector data-text="StructWithAVector"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=95)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithAVector.vector_of_strings">
            <td><code>vector_of_strings</code></td>
            <td>
                <code>vector&lt;string&gt;[5]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithOneHandle [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StructWithOneHandle data-text="StructWithOneHandle"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=75)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithOneHandle.tiny1">
            <td><code>tiny1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithOneHandle.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithOneHandle.tiny2">
            <td><code>tiny2</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithOptString  {#StructWithOptString data-text="StructWithOptString"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=46)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithOptString.opt_string">
            <td><code>opt_string</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithString  {#StructWithString data-text="StructWithString"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=41)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithString.string">
            <td><code>string</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithTwoArrays  {#StructWithTwoArrays data-text="StructWithTwoArrays"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=69)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithTwoArrays.array_of_twelve_bytes">
            <td><code>array_of_twelve_bytes</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithTwoArrays.array_of_three_strings">
            <td><code>array_of_three_strings</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithTwoHandles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StructWithTwoHandles data-text="StructWithTwoHandles"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=82)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithTwoHandles.tiny1">
            <td><code>tiny1</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithTwoHandles.vmo1">
            <td><code>vmo1</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithTwoHandles.vmo2">
            <td><code>vmo2</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StructWithTwoVectors  {#StructWithTwoVectors data-text="StructWithTwoVectors"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=89)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StructWithTwoVectors.vector_of_bytes">
            <td><code>vector_of_bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StructWithTwoVectors.vector_of_strings">
            <td><code>vector_of_strings</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### Table [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Table data-text="Table"}


*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=51)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Table.primitive">
            <td>5</td>
            <td><code>primitive</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="Table.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="Table.">
            <td>1</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="Table.string">
            <td>3</td>
            <td><code>string</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="Table.handle">
            <td>4</td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### FlexibleUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FlexibleUnion data-text="FlexibleUnion"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=64)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="FlexibleUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr></table>

### TopLevelUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#TopLevelUnion data-text="TopLevelUnion"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TopLevelUnion.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.handle">
            <td>2</td>
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.struct_with_string">
            <td>3</td>
            <td><code>struct_with_string</code></td>
            <td>
                <code><a class='link' href='#StructWithString'>StructWithString</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.struct_with_opt_string">
            <td>4</td>
            <td><code>struct_with_opt_string</code></td>
            <td>
                <code><a class='link' href='#StructWithOptString'>StructWithOptString</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.table">
            <td>5</td>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#Table'>Table</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_twelve_bytes">
            <td>6</td>
            <td><code>array_of_twelve_bytes</code></td>
            <td>
                <code>uint8[12]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_three_strings">
            <td>7</td>
            <td><code>array_of_three_strings</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_three_handles">
            <td>8</td>
            <td><code>array_of_three_handles</code></td>
            <td>
                <code>handle[3]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_two_tables">
            <td>9</td>
            <td><code>array_of_two_tables</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_two_unions">
            <td>10</td>
            <td><code>array_of_two_unions</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.struct_with_two_arrays">
            <td>11</td>
            <td><code>struct_with_two_arrays</code></td>
            <td>
                <code><a class='link' href='#StructWithTwoArrays'>StructWithTwoArrays</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_three_structs_with_one_handle">
            <td>12</td>
            <td><code>array_of_three_structs_with_one_handle</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.array_of_three_structs_with_two_handles">
            <td>21</td>
            <td><code>array_of_three_structs_with_two_handles</code></td>
            <td>
                <code>[3]</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_bytes">
            <td>13</td>
            <td><code>vector_of_bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_strings">
            <td>14</td>
            <td><code>vector_of_strings</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_handles">
            <td>15</td>
            <td><code>vector_of_handles</code></td>
            <td>
                <code>vector&lt;handle&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_tables">
            <td>16</td>
            <td><code>vector_of_tables</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Table'>Table</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_unions">
            <td>17</td>
            <td><code>vector_of_unions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Union'>Union</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.struct_with_two_vectors">
            <td>18</td>
            <td><code>struct_with_two_vectors</code></td>
            <td>
                <code><a class='link' href='#StructWithTwoVectors'>StructWithTwoVectors</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_structs_with_one_handle">
            <td>19</td>
            <td><code>vector_of_structs_with_one_handle</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructWithOneHandle'>StructWithOneHandle</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.vector_of_structs_with_two_handles">
            <td>20</td>
            <td><code>vector_of_structs_with_two_handles</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StructWithTwoHandles'>StructWithTwoHandles</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.flexible_union">
            <td>22</td>
            <td><code>flexible_union</code></td>
            <td>
                <code><a class='link' href='#FlexibleUnion'>FlexibleUnion</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TopLevelUnion.struct_with_a_vector">
            <td>23</td>
            <td><code>struct_with_a_vector</code></td>
            <td>
                <code><a class='link' href='#StructWithAVector'>StructWithAVector</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Union [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Union data-text="Union"}
*Defined in [measuretape/measuretape.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/fidl/measure-tape/testdata/measuretape.test.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Union.primitive">
            <td>1</td>
            <td><code>primitive</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr></table>







