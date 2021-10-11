<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.examples



## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fuchsia.examples/echo.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/echo.test.fidl;l=12)*



### EchoString {#Echo.EchoString}



#### Request {#Echo.EchoString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#Echo.EchoString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### OnString {#Echo.OnString}





#### Response {#Echo.OnString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### SendString {#Echo.SendString}



#### Request {#Echo.SendString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>



## EchoLauncher {#EchoLauncher}
*Defined in [fuchsia.examples/echo.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/echo.test.fidl;l=29)*



### GetEcho {#EchoLauncher.GetEcho}



#### Request {#EchoLauncher.GetEcho_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>echo_prefix</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#EchoLauncher.GetEcho_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo'>Echo</a></code>
            </td>
        </tr></table>

### GetEchoPipelined {#EchoLauncher.GetEchoPipelined}



#### Request {#EchoLauncher.GetEchoPipelined_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>echo_prefix</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Echo'>Echo</a>&gt;</code>
            </td>
        </tr></table>



## TicTacToe {#TicTacToe}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=88)*



### MakeMove {#TicTacToe.MakeMove}



#### Request {#TicTacToe.MakeMove_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>row</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr><tr>
            <td><code>col</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#TicTacToe.MakeMove_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>new_state</code></td>
            <td>
                <code><a class='link' href='#GameState'>GameState</a>?</code>
            </td>
        </tr></table>

### OnOpponentMove {#TicTacToe.OnOpponentMove}





#### Response {#TicTacToe.OnOpponentMove_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_state</code></td>
            <td>
                <code><a class='link' href='#GameState'>GameState</a></code>
            </td>
        </tr></table>

### StartGame {#TicTacToe.StartGame}



#### Request {#TicTacToe.StartGame_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_first</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>





## **STRUCTS**

### Color  {#Color data-text="Color"}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=51)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Color.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Color.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
            <td>red</td>
        </tr>
</table>

### GameState  {#GameState data-text="GameState"}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=82)*




&lt;EMPTY&gt;



## **ENUMS**

### FlexibleLocationType [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleLocationType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleLocationType.MUSEUM">
            <td><code>MUSEUM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FlexibleLocationType.AIRPORT">
            <td><code>AIRPORT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FlexibleLocationType.RESTAURANT">
            <td><code>RESTAURANT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### LocationType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LocationType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LocationType.MUSEUM">
            <td><code>MUSEUM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="LocationType.AIRPORT">
            <td><code>AIRPORT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="LocationType.RESTAURANT">
            <td><code>RESTAURANT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### User  {#User data-text="User"}


*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=74)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="User.">
            <td>1</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="User.age">
            <td>2</td>
            <td><code>age</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr><tr id="User.name">
            <td>3</td>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### FlexibleJsonValue [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FlexibleJsonValue data-text="FlexibleJsonValue"}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=66)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="FlexibleJsonValue.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="FlexibleJsonValue.int_value">
            <td>2</td>
            <td><code>int_value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="FlexibleJsonValue.string_value">
            <td>3</td>
            <td><code>string_value</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
        </tr></table>

### JsonValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#JsonValue data-text="JsonValue"}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=58)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="JsonValue.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="JsonValue.int_value">
            <td>2</td>
            <td><code>int_value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="JsonValue.string_value">
            <td>3</td>
            <td><code>string_value</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### FileMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FileMode}
Type: <code>uint16</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FileMode.READ">
            <td>READ</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="FileMode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="FileMode.EXECUTE">
            <td>EXECUTE</td>
            <td>4</td>
            <td>
</td>
        </tr></table>

### FlexibleFileMode [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleFileMode}
Type: <code>uint16</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=27)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleFileMode.READ">
            <td>READ</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="FlexibleFileMode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="FlexibleFileMode.EXECUTE">
            <td>EXECUTE</td>
            <td>4</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BOARD_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=14">BOARD_SIZE</a></td>
            <td>
                    <code>9</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/echo.test.fidl;l=7">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples/types.test.fidl;l=15">NAME</a></td>
            <td><code>Tic-Tac-Toe</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    
</table>



