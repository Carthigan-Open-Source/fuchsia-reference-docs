<link rel="stylesheet" href="../style.css" />

[TOC]

# test.appmgr.integration



## **PROTOCOLS**

## DataFileReaderWriter {#DataFileReaderWriter}
*Defined in [test.appmgr.integration/data_file_reader_writer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/appmgr/integration_tests/util/data_file_reader_writer.fidl;l=11)*



### ReadFile {#DataFileReaderWriter.ReadFile}



#### Request {#DataFileReaderWriter.ReadFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#DataFileReaderWriter.ReadFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### ReadTmpFile {#DataFileReaderWriter.ReadTmpFile}



#### Request {#DataFileReaderWriter.ReadTmpFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#DataFileReaderWriter.ReadTmpFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### WriteFile {#DataFileReaderWriter.WriteFile}



#### Request {#DataFileReaderWriter.WriteFile_Request}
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


#### Response {#DataFileReaderWriter.WriteFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WriteTmpFile {#DataFileReaderWriter.WriteTmpFile}



#### Request {#DataFileReaderWriter.WriteTmpFile_Request}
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


#### Response {#DataFileReaderWriter.WriteTmpFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













