[TOC]

# fuchsia.examples


## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fuchsia.examples/echo.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/echo.test.fidl;l=11)*


### EchoString {#fuchsia.examples/Echo.EchoString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### OnString {#fuchsia.examples/Echo.OnString}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>

### SendString {#fuchsia.examples/Echo.SendString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>



## EchoLauncher {#EchoLauncher}
*Defined in [fuchsia.examples/echo.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/echo.test.fidl;l=20)*


### GetEcho {#fuchsia.examples/EchoLauncher.GetEcho}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>echo_prefix</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Echo'>Echo</a></code>
            </td>
        </tr></table>

### GetEchoPipelined {#fuchsia.examples/EchoLauncher.GetEchoPipelined}


#### Request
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
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=94)*


### MakeMove {#fuchsia.examples/TicTacToe.MakeMove}


#### Request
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


#### Response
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

### OnOpponentMove {#fuchsia.examples/TicTacToe.OnOpponentMove}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_state</code></td>
            <td>
                <code><a class='link' href='#GameState'>GameState</a></code>
            </td>
        </tr></table>

### StartGame {#fuchsia.examples/TicTacToe.StartGame}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_first</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>





## **STRUCTS**

### Color {#Color}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=56)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Color.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Color.name">
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
            <td>red</td>
        </tr>
</table>

### GameState {#GameState}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### FlexibleLocationType {#FlexibleLocationType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleLocationType.MUSEUM">
            <td><code>MUSEUM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FlexibleLocationType.AIRPORT">
            <td><code>AIRPORT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="FlexibleLocationType.RESTAURANT">
            <td><code>RESTAURANT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### LocationType {#LocationType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=38)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LocationType.MUSEUM">
            <td><code>MUSEUM</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="LocationType.AIRPORT">
            <td><code>AIRPORT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="LocationType.RESTAURANT">
            <td><code>RESTAURANT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### User {#User}


*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=79)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="User.">
            <td>1</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="User.age">
            <td>2</td>
            <td><code>age</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr><tr id="User.name">
            <td>3</td>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### FlexibleJsonValue {#FlexibleJsonValue}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=71)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleJsonValue.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="FlexibleJsonValue.int_value">
            <td><code>int_value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="FlexibleJsonValue.string_value">
            <td><code>string_value</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
        </tr></table>

### JsonValue {#JsonValue}
*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=63)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="JsonValue.">
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="JsonValue.int_value">
            <td><code>int_value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="JsonValue.string_value">
            <td><code>string_value</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### FileMode {#FileMode}
Type: <code>uint16</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=20)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FileMode.READ">
            <td>READ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="FileMode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td></td>
        </tr><tr id="FileMode.EXECUTE">
            <td>EXECUTE</td>
            <td>4</td>
            <td></td>
        </tr></table>

### FlexibleFileMode {#FlexibleFileMode}
Type: <code>uint16</code>

*Defined in [fuchsia.examples/types.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleFileMode.READ">
            <td>READ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="FlexibleFileMode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td></td>
        </tr><tr id="FlexibleFileMode.EXECUTE">
            <td>EXECUTE</td>
            <td>4</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BOARD_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=15">BOARD_SIZE</a></td>
            <td>
                    <code>9</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_STRING_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/echo.test.fidl;l=7">MAX_STRING_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples/types.test.fidl;l=16">NAME</a></td>
            <td><code>Tic-Tac-Toe</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
    
</table>



