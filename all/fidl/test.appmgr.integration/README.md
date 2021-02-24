[TOC]

# test.appmgr.integration


## **PROTOCOLS**

## DataFileReaderWriter {#DataFileReaderWriter}
*Defined in [test.appmgr.integration/data_file_reader_writer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/appmgr/integration_tests/util/data_file_reader_writer.fidl;l=12)*


### ReadFile {#test.appmgr.integration/DataFileReaderWriter.ReadFile}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### WriteFile {#test.appmgr.integration/DataFileReaderWriter.WriteFile}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













