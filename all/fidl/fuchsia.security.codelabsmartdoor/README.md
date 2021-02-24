[TOC]

# fuchsia.security.codelabsmartdoor


## **PROTOCOLS**

## Access {#Access}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=23)*


### AddHomeMember {#fuchsia.security.codelabsmartdoor/Access.AddHomeMember}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_AddHomeMember_Result'>Access_AddHomeMember_Result</a></code>
            </td>
        </tr></table>

### Close {#fuchsia.security.codelabsmartdoor/Access.Close}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Open {#fuchsia.security.codelabsmartdoor/Access.Open}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Access_Open_Result'>Access_Open_Result</a></code>
            </td>
        </tr></table>

### SetDebugFlag {#fuchsia.security.codelabsmartdoor/Access.SetDebugFlag}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## AccessReset {#AccessReset}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=38)*


### Reset {#fuchsia.security.codelabsmartdoor/AccessReset.Reset}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Memory {#Memory}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=14)*


### GenerateToken {#fuchsia.security.codelabsmartdoor/Memory.GenerateToken}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GenerateToken_Result'>Memory_GenerateToken_Result</a></code>
            </td>
        </tr></table>

### GetReader {#fuchsia.security.codelabsmartdoor/Memory.GetReader}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GetReader_Result'>Memory_GetReader_Result</a></code>
            </td>
        </tr></table>

### GetWriter {#fuchsia.security.codelabsmartdoor/Memory.GetWriter}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Memory_GetWriter_Result'>Memory_GetWriter_Result</a></code>
            </td>
        </tr></table>

## MemoryReset {#MemoryReset}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=26)*


### Reset {#fuchsia.security.codelabsmartdoor/MemoryReset.Reset}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Reader {#Reader}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=32)*


### Read {#fuchsia.security.codelabsmartdoor/Reader.Read}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Reader_Read_Result'>Reader_Read_Result</a></code>
            </td>
        </tr></table>

## Writer {#Writer}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=38)*


### Write {#fuchsia.security.codelabsmartdoor/Writer.Write}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Writer_Write_Result'>Writer_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Access_AddHomeMember_Response {#Access_AddHomeMember_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Access_Open_Response {#Access_Open_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Access_Open_Response.group">
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#UserGroup'>UserGroup</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Memory_GenerateToken_Response {#Memory_GenerateToken_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Memory_GenerateToken_Response.token">
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Memory_GetReader_Response {#Memory_GetReader_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Memory_GetWriter_Response {#Memory_GetWriter_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Reader_Read_Response {#Reader_Read_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Reader_Read_Response.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Writer_Write_Response {#Writer_Write_Response}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Writer_Write_Response.bytes_written">
            <td><code>bytes_written</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Error.USER_EXISTS">
            <td><code>USER_EXISTS</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Error.INVALID_INPUT">
            <td><code>INVALID_INPUT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="Error.WRONG_PASSPHRASE">
            <td><code>WRONG_PASSPHRASE</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>

### UserGroup {#UserGroup}
Type: <code>uint32</code>

*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UserGroup.REGULAR">
            <td><code>REGULAR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="UserGroup.ADMIN">
            <td><code>ADMIN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### Token {#Token}


*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Token.id">
            <td>1</td>
            <td><code>id</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Access_AddHomeMember_Result {#Access_AddHomeMember_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=27)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_AddHomeMember_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_AddHomeMember_Response'>Access_AddHomeMember_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_AddHomeMember_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Access_Open_Result {#Access_Open_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Access_Open_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Access_Open_Response'>Access_Open_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Access_Open_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Memory_GenerateToken_Result {#Memory_GenerateToken_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GenerateToken_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GenerateToken_Response'>Memory_GenerateToken_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Memory_GenerateToken_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Memory_GetReader_Result {#Memory_GetReader_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GetReader_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GetReader_Response'>Memory_GetReader_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Memory_GetReader_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Memory_GetWriter_Result {#Memory_GetWriter_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Memory_GetWriter_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Memory_GetWriter_Response'>Memory_GetWriter_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Memory_GetWriter_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Reader_Read_Result {#Reader_Read_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=34)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Reader_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Reader_Read_Response'>Reader_Read_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Reader_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Writer_Write_Result {#Writer_Write_Result}
*Defined in [fuchsia.security.codelabsmartdoor/smart_door_memory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Writer_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Writer_Write_Response'>Writer_Write_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Writer_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=7">MAX_NAME_SIZE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PASSPHRASE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door.fidl;l=8">MAX_PASSPHRASE_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="TOKEN_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/security/codelab/services/smart_door_memory.fidl;l=7">TOKEN_ID_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



