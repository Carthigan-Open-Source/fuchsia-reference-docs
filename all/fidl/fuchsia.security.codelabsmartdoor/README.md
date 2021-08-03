<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.security.codelabsmartdoor



## **PROTOCOLS**

## Access {#Access}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=22)*



### AddHomeMember {#Access.AddHomeMember}



#### Request {#Access.AddHomeMember_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[8]</code>
            </td>
        </tr><tr>
            <td><code>passphrase</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#Access.AddHomeMember_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_AddHomeMember_Result'>Access_AddHomeMember_Result</a></code>
            </td>
        </tr></table>

### Close {#Access.Close}



#### Request {#Access.Close_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Open {#Access.Open}



#### Request {#Access.Open_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[8]</code>
            </td>
        </tr><tr>
            <td><code>passphrase</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#Access.Open_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Open_Result'>Access_Open_Result</a></code>
            </td>
        </tr></table>

### SetDebugFlag {#Access.SetDebugFlag}



#### Request {#Access.SetDebugFlag_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Access.SetDebugFlag_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## AccessReset {#AccessReset}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=45)*



### Reset {#AccessReset.Reset}



#### Request {#AccessReset.Reset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccessReset.Reset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Memory {#Memory}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=13)*



### GenerateToken {#Memory.GenerateToken}



#### Request {#Memory.GenerateToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Memory.GenerateToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GenerateToken_Result'>Memory_GenerateToken_Result</a></code>
            </td>
        </tr></table>

### GetReader {#Memory.GetReader}



#### Request {#Memory.GetReader_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Reader'>Reader</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Memory.GetReader_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GetReader_Result'>Memory_GetReader_Result</a></code>
            </td>
        </tr></table>

### GetWriter {#Memory.GetWriter}



#### Request {#Memory.GetWriter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Writer'>Writer</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Memory.GetWriter_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GetWriter_Result'>Memory_GetWriter_Result</a></code>
            </td>
        </tr></table>

## MemoryReset {#MemoryReset}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=33)*



### Reset {#MemoryReset.Reset}



#### Request {#MemoryReset.Reset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MemoryReset.Reset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Reader {#Reader}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=39)*



### Read {#Reader.Read}



#### Request {#Reader.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Reader.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Reader_Read_Result'>Reader_Read_Result</a></code>
            </td>
        </tr></table>

## Writer {#Writer}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=47)*



### Write {#Writer.Write}



#### Request {#Writer.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#Writer.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Writer_Write_Result'>Writer_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Access_AddHomeMember_Response  {#Access_AddHomeMember_Response data-text="Access_AddHomeMember_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_Open_Response  {#Access_Open_Response data-text="Access_Open_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=33)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Access_Open_Response.group">
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#UserGroup'>UserGroup</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Memory_GenerateToken_Response  {#Memory_GenerateToken_Response data-text="Memory_GenerateToken_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Memory_GenerateToken_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Memory_GetReader_Response  {#Memory_GetReader_Response data-text="Memory_GetReader_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Memory_GetWriter_Response  {#Memory_GetWriter_Response data-text="Memory_GetWriter_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=29)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Reader_Read_Response  {#Reader_Read_Response data-text="Reader_Read_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=41)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Reader_Read_Response.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Writer_Write_Response  {#Writer_Write_Response data-text="Writer_Write_Response"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Writer_Write_Response.bytes_written">
            <td><code>bytes_written</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Error.USER_EXISTS">
            <td><code>USER_EXISTS</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Error.INVALID_INPUT">
            <td><code>INVALID_INPUT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Error.WRONG_PASSPHRASE">
            <td><code>WRONG_PASSPHRASE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### UserGroup [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UserGroup}
Type: <code>uint32</code>

*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UserGroup.REGULAR">
            <td><code>REGULAR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="UserGroup.ADMIN">
            <td><code>ADMIN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### Token  {#Token data-text="Token"}


*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=8)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Token.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Access_AddHomeMember_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Access_AddHomeMember_Result data-text="Access_AddHomeMember_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_AddHomeMember_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_AddHomeMember_Response'>Access_AddHomeMember_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Access_AddHomeMember_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Access_Open_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Access_Open_Result data-text="Access_Open_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=33)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Open_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Open_Response'>Access_Open_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Access_Open_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Memory_GenerateToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Memory_GenerateToken_Result data-text="Memory_GenerateToken_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GenerateToken_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GenerateToken_Response'>Memory_GenerateToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Memory_GenerateToken_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Memory_GetReader_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Memory_GetReader_Result data-text="Memory_GetReader_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GetReader_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GetReader_Response'>Memory_GetReader_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Memory_GetReader_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Memory_GetWriter_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Memory_GetWriter_Result data-text="Memory_GetWriter_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GetWriter_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GetWriter_Response'>Memory_GetWriter_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Memory_GetWriter_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Reader_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Reader_Read_Result data-text="Reader_Read_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Reader_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_Read_Response'>Reader_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Reader_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Writer_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Writer_Write_Result data-text="Writer_Write_Result"}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=52)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Writer_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Writer_Write_Response'>Writer_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Writer_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=6">MAX_NAME_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PASSPHRASE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door.fidl;l=7">MAX_PASSPHRASE_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="TOKEN_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/security/codelab/services/smart_door_memory.fidl;l=6">TOKEN_ID_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



