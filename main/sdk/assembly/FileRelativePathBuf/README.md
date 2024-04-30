# FileRelativePathBuf

Failed to generate docs for complex FileRelativePathBuf enum: b/332348955

A Utf8PathBuf which can be either file-relative, or has been resolved with the path to the containing file.

The &#x27;serde::Deserialize&#x27; implementation results in these path being in the file-relative state.

The FileRelativePathBuf has &#x27;From&#x27; implementations that create it in the &quot;resolved&quot; state when converting from path formats that are used by an application (str, String, Utf8Path, Utf8PathBuf, etc.)

&#x60;&#x60;&#x60; use assembly_file_relative_path::FileRelativePathBuf;

let path: FileRelativePathBuf &#x3D; &quot;some/path/to/file_1.json&quot;.into(); assert_eq!( path, FileRelativePathBuf::Resolved(&quot;some/path/to/file_1.json&quot;.into()) );

let relative &#x3D; path.make_relative_to_dir(&quot;some/path&quot;)?; assert_eq!( relative, FileRelativePathBuf::FileRelative(&quot;to/file_1.json&quot;.into()) ); &#x60;&#x60;&#x60;

<table>
    <tr><th>Variant</th></tr>
</table>
