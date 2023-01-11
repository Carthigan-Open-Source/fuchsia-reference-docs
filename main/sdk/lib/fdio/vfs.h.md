# \<lib/fdio/vfs.h\> in fdio

[Header source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h)

## ATTR_ATIME macro {:#ATTR_ATIME}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#46)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">ATTR_ATIME</span> 0000004  // not yet implemented
</pre>


## ATTR_CTIME macro {:#ATTR_CTIME}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#44)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">ATTR_CTIME</span> 0000001
</pre>

mask that identifies what fields to set in setattr

## ATTR_MTIME macro {:#ATTR_MTIME}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#45)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">ATTR_MTIME</span> 0000002
</pre>


## DTYPE_TO_VTYPE(…) macro {:#DTYPE_TO_VTYPE}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#75)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">DTYPE_TO_VTYPE</span>(type) (((type)&15) << 12)
</pre>


## FS_HANDLE_BLOCK_DEVICE_ID macro {:#FS_HANDLE_BLOCK_DEVICE_ID}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#22)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">FS_HANDLE_BLOCK_DEVICE_ID</span> PA_HND(PA_USER0, 1)
</pre>


## FS_HANDLE_ROOT_ID macro {:#FS_HANDLE_ROOT_ID}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#21)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">FS_HANDLE_ROOT_ID</span> PA_HND(PA_USER0, 0)
</pre>


## VNATTR_BLKSIZE macro {:#VNATTR_BLKSIZE}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#29)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">VNATTR_BLKSIZE</span> 512
</pre>

POSIX defines st_blocks to be the number of 512 byte blocks allocated to the file. The "blkcnt"
field of vnattr attempts to accomplish this same goal, but by indirecting through VNATTR_BLKSIZE,
we reserve the right to change this "block size unit" (which is distinct from "blksize", because
POSIX) whenever we want.

## VTYPE_TO_DTYPE(…) macro {:#VTYPE_TO_DTYPE}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#74)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">VTYPE_TO_DTYPE</span>(mode) (((mode)&V_TYPE_MASK) >> 12)
</pre>


## V_IRGRP macro {:#V_IRGRP}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#66)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IRGRP</span> 0000040
</pre>


## V_IROTH macro {:#V_IROTH}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#70)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IROTH</span> 0000004
</pre>


## V_IRUSR macro {:#V_IRUSR}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#62)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IRUSR</span> 0000400
</pre>


## V_IRWXG macro {:#V_IRWXG}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#65)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IRWXG</span> 0000070
</pre>


## V_IRWXO macro {:#V_IRWXO}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#69)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IRWXO</span> 0000007
</pre>


## V_IRWXU macro {:#V_IRWXU}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#61)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IRWXU</span> 0000700
</pre>


## V_ISGID macro {:#V_ISGID}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#59)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_ISGID</span> 0002000
</pre>


## V_ISUID macro {:#V_ISUID}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#58)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_ISUID</span> 0004000
</pre>


## V_ISVTX macro {:#V_ISVTX}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#60)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_ISVTX</span> 0001000
</pre>


## V_IWGRP macro {:#V_IWGRP}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#67)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IWGRP</span> 0000020
</pre>


## V_IWOTH macro {:#V_IWOTH}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#71)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IWOTH</span> 0000002
</pre>


## V_IWUSR macro {:#V_IWUSR}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#63)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IWUSR</span> 0000200
</pre>


## V_IXGRP macro {:#V_IXGRP}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#68)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IXGRP</span> 0000010
</pre>


## V_IXOTH macro {:#V_IXOTH}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#72)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IXOTH</span> 0000001
</pre>


## V_IXUSR macro {:#V_IXUSR}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#64)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_IXUSR</span> 0000100
</pre>


## V_TYPE_BDEV macro {:#V_TYPE_BDEV}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#53)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_BDEV</span> 0060000
</pre>


## V_TYPE_CDEV macro {:#V_TYPE_CDEV}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#55)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_CDEV</span> 0020000
</pre>


## V_TYPE_DIR macro {:#V_TYPE_DIR}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#54)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_DIR</span> 0040000
</pre>


## V_TYPE_FILE macro {:#V_TYPE_FILE}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#52)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_FILE</span> 0100000
</pre>


## V_TYPE_LINK macro {:#V_TYPE_LINK}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#51)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_LINK</span> 0120000
</pre>


## V_TYPE_MASK macro {:#V_TYPE_MASK}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#49)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_MASK</span> 0170000
</pre>

bits compatible with POSIX stat

## V_TYPE_PIPE macro {:#V_TYPE_PIPE}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#56)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_PIPE</span> 0010000
</pre>


## V_TYPE_SOCK macro {:#V_TYPE_SOCK}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#50)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">#define</span> <span class="lit">V_TYPE_SOCK</span> 0140000
</pre>


## vnattr_t typedef {:#vnattr_t}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#31)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">typedef</span> <span class="typ">struct vnattr</span> <span class="typ">vnattr_t</span>;
</pre>


## vdirent_t typedef {:#vdirent_t}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#77)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">typedef</span> <span class="typ">struct vdirent</span> <span class="typ">vdirent_t</span>;
</pre>


## vdirent struct {:#vdirent}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#77)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">struct</span> vdirent {
    <span class="typ">uint64_t</span> ino;
    <span class="typ">uint8_t</span> size;
    <span class="typ">uint8_t</span> type;
    <span class="typ">char[0]</span> name;
};
</pre>

## vnattr struct {:#vnattr}

[Declaration source code](https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/sdk/lib/fdio/include/lib/fdio/vfs.h#31)

<pre class="devsite-disable-click-to-copy">
<span class="kwd">struct</span> vnattr {
    <span class="typ">uint32_t</span> valid;
    <span class="typ">uint32_t</span> mode;
    <span class="typ">uint64_t</span> inode;
    <span class="typ">uint64_t</span> size;
    <span class="typ">uint64_t</span> blksize;
    <span class="typ">uint64_t</span> blkcount;
    <span class="typ">uint64_t</span> nlink;
    <span class="typ">uint64_t</span> create_time;
    <span class="typ">uint64_t</span> modify_time;
};
</pre>

### valid

Mask of which bits to set for setattr.

### blksize

Block size for filesystem I/O.

### blkcount

Number of `VNATTR_BLKSIZE` byte blocks allocated.

### create_time

POSIX time (seconds since epoch).

### modify_time

POSIX time (seconds since epoch).

