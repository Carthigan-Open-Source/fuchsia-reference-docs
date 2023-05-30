# Fuchsia fdio Library

The core Fuchsia method for talking about files and other I/O primitives are
FIDL protocols over Zircon channels. But since most applications are written
against Unix integer file descriptors ("FD"s), Fuchsia provides the FDIO library
to adapt the core protocols to POSIX-like file descriptors.

To see how FDIO fits into the overall I/O stack, see [life of an
open](/docs/concepts/filesystems/life_of_an_open.md).

## Conceptual overview

### Converting between FDs and kernel handles

The main functions to convert between channels and file descriptors are:

  * <code><a href="fd.h.md#fdio_fd_create">fdio_fd_create</a>()</code> creates a file descriptor from a channel.
  * <code><a href="fdio.h.md#fdio_get_service_handle">fdio_get_service_handle</a>()</code> converts from a file descriptor to a kernel
    handle. This is normally used to connect to FIDL services in the `/svc`
    directory.

These other variants also create handles from file descriptors. A "transfer"
means that the source file descriptor is closed and ownership transferred to the
`out_handle` (this is identical to <code><a href="fdio.h.md#fdio_get_service_handle">fdio_get_service_handle</a>()</code>. However, if a
file descriptor has been `dup()`ed and there are more than one descriptor
representing the kernel handle, it can not be simply closed. In these cases, the
file descriptor can be "cloned" meaning that the original file descriptor is not
modified. The output handle is a new handle that the caller owns.

  * <code><a href="fd.h.md#fdio_fd_clone">fdio_fd_clone</a>()</code> creates a handle for the given FD.
  * <code><a href="fd.h.md#fdio_fd_transfer">fdio_fd_transfer</a>()</code> closes the FD (if possible) and returns the handle.
  * <code><a href="fd.h.md#fdio_fd_transfer_or_clone">fdio_fd_transfer_or_clone</a>()</code> transfers with a clone fallback.
  * <code><a href="fd.h.md#fdio_cwd_clone">fdio_cwd_clone</a>()</code> creates a handle to the current working directory.

Internally, FDIO uses the opaque `fdio_t` type to refer to a file descriptor.
These can be separately created and bound to channels and FDs:

  * <code><a href="fdio.h.md#fdio_create">fdio_create</a>()</code>
  * <code><a href="fdio.h.md#fdio_default_create">fdio_default_create</a>()</code>
  * <code><a href="fdio.h.md#fdio_null_create">fdio_null_create</a>()</code>
  * <code><a href="fdio.h.md#fdio_fd_create_null">fdio_fd_create_null</a>()</code>
  * <code><a href="fdio.h.md#fdio_bind_to_fd">fdio_bind_to_fd</a>()</code>
  * <code><a href="fdio.h.md#fdio_unbind_from_fd">fdio_unbind_from_fd</a>()</code>

### zxio integration

The fdio library is built on top of the zxio library. These functions provide
integration between fdio and zxio.

  * <code><a href="fdio.h.md#fdio_get_zxio">fdio_get_zxio</a>()</code>
  * <code><a href="fdio.h.md#fdio_zxio_create">fdio_zxio_create</a>()</code>

### Waiting

  * <code><a href="io.h.md#fdio_wait_fd">fdio_wait_fd</a>()</code> waits for events on a file descriptor.
  * <code><a href="io.h.md#fdio_handle_fd">fdio_handle_fd</a>()</code> creates a file descriptor from a kernel handle
    specifically for waiting (via `select()`, `epoll()`, etc.).

### Watching

Clients can use watch for changes in a given directory. This does not watch
for changes in subdirectories of the given directory.

  * <code><a href="watcher.h.md#fdio_watch_directory">fdio_watch_directory</a>()</code>

### VMO functions

Most standard Fuchsia files are represented by an underlying [virtual memory
object](/docs/reference/kernel_objects/vm_object.md) (VMO). FDIO provides access
to the kernel handle for this VMO when low-level operations are required.

These functions (which all have the same signature) convert a FDIO file handle
to a kernel handle to a VMO. They differ by the handling of error conditions and
the type of VMO provided. Since not all FDIO file handles represent normal files
and filesystems are not obligated to provide a VMO representation of a file,
callers should consider what behavior they want in such cases.

  * <code><a href="io.h.md#fdio_get_vmo_exact">fdio_get_vmo_exact</a>()</code>
  * <code><a href="io.h.md#fdio_get_vmo_clone">fdio_get_vmo_clone</a>()</code>
  * <code><a href="io.h.md#fdio_get_vmo_copy">fdio_get_vmo_copy</a>()</code>
  * <code><a href="io.h.md#fdio_get_vmo_exec">fdio_get_vmo_exec</a>()</code>

### Directories

These functions provide ways to open files or connect to services in
directories. To open or connect, a client will create a channel and send the
handle to the server end of that channel (the `request` parameters)
to the service for the directory (identified here either by handle file
descriptor, or by name bound in the current process' installed namespace).

There are also variants that automatically create the channel and register the
client end as a file descriptor in the current process.

  * <code><a href="directory.h.md#fdio_service_connect">fdio_service_connect</a>()</code>
  * <code><a href="directory.h.md#fdio_service_connect_at">fdio_service_connect_at</a>()</code>
  * <code><a href="directory.h.md#fdio_service_connect_by_name">fdio_service_connect_by_name</a>()</code>
  * <code><a href="directory.h.md#fdio_open">fdio_open</a>()</code>
  * <code><a href="directory.h.md#fdio_open_at">fdio_open_at</a>()</code>
  * <code><a href="directory.h.md#fdio_open_fd">fdio_open_fd</a>()</code>
  * <code><a href="directory.h.md#fdio_open_fd_at">fdio_open_fd_at</a>()</code>
  * <code><a href="directory.h.md#fdio_service_clone">fdio_service_clone</a>()</code>
  * <code><a href="directory.h.md#fdio_service_clone_to">fdio_service_clone_to</a>()</code>

### Namespaces

A namespace represents an application's view of a filesystem. The application's
view into the rest of the system is constructed by binding services (such as a
directory in a filesystem) to names in the namespace (such as "/data").
Typically applications only interact with their installed but other namespaces
can be constructed and destroyed if desired.

  * <code><a href="namespace.h.md#fdio_ns_get_installed">fdio_ns_get_installed</a>()</code> returns the application-global "installed" namespace.
  * <code><a href="namespace.h.md#fdio_ns_create">fdio_ns_create</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_destroy">fdio_ns_destroy</a>()</code>

An application can bind or unbind names in a namespace:

  * <code><a href="namespace.h.md#fdio_ns_bind_fd">fdio_ns_bind_fd</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_bind">fdio_ns_bind</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_unbind">fdio_ns_unbind</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_is_bound">fdio_ns_is_bound</a>()</code>

Namespaces support basic filesystem-like operations. These functions are used as
the basis for higher-level functions in FDIO like the directory functions:

  * <code><a href="namespace.h.md#fdio_ns_opendir">fdio_ns_opendir</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_chdir">fdio_ns_chdir</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_open">fdio_ns_open</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_service_connect">fdio_ns_service_connect</a>()</code>

Namespaces can be converted into parallel arrays of path/handle/type. This
flat namespace structure is typically used to communicate a namespace between
processes:

  * <code><a href="namespace.h.md#fdio_ns_export">fdio_ns_export</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_export_root">fdio_ns_export_root</a>()</code>
  * <code><a href="namespace.h.md#fdio_ns_free_flat_ns">fdio_ns_free_flat_ns</a>()</code>

### Process spawning

The fdio library provides process spawning functions that allow some or all of
the current process' environment to be shared. The spawned executable can be
identified either by a `path` in the current process' installed namespace or by
a VMO containing the binary.

  * <code><a href="spawn.h.md#fdio_spawn">fdio_spawn</a>()</code>
  * <code><a href="spawn.h.md#fdio_spawn_etc">fdio_spawn_etc</a>()</code>
  * <code><a href="spawn.h.md#fdio_spawn_vmo">fdio_spawn_vmo</a>()</code>

### Other functions

These interfaces exist to allow integration of FDIO file descriptors with
handle-centric message loops. If used incorrectly they can corrupt the internal
FDIO state.

  * <code><a href="unsafe.h.md#fdio_unsafe_fd_to_io">fdio_unsafe_fd_to_io</a>()</code>
  * <code><a href="unsafe.h.md#fdio_unsafe_borrow_channel">fdio_unsafe_borrow_channel</a>()</code>
  * <code><a href="unsafe.h.md#fdio_unsafe_release">fdio_unsafe_release</a>()</code>
  * <code><a href="unsafe.h.md#fdio_unsafe_wait_begin">fdio_unsafe_wait_begin</a>()</code>
  * <code><a href="unsafe.h.md#fdio_unsafe_wait_end">fdio_unsafe_wait_end</a>()</code>

This function assists in creating POSIX-style pipes that will be shared with
other processes:

  * <code><a href="io.h.md#fdio_pipe_half">fdio_pipe_half</a>()</code>

## Header files

  - [lib/fdio/directory.h](directory.h.md)
  - [lib/fdio/fd.h](fd.h.md)
  - [lib/fdio/fdio.h](fdio.h.md)
  - [lib/fdio/io.h](io.h.md)
  - [lib/fdio/namespace.h](namespace.h.md)
  - [lib/fdio/spawn.h](spawn.h.md)
  - [lib/fdio/unsafe.h](unsafe.h.md)
  - [lib/fdio/vfs.h](vfs.h.md)
  - [lib/fdio/watcher.h](watcher.h.md)

## Classes and structures

  - [fdio_flat_namespace](namespace.h.md#fdio_flat_namespace) struct
  - [fdio_spawn_action](spawn.h.md#fdio_spawn_action) struct
  - [vdirent](vfs.h.md#vdirent) struct
  - [vnattr](vfs.h.md#vnattr) struct

## Functions

  - [fdio_bind_to_fd(…)](fdio.h.md#fdio_bind_to_fd)
  - [fdio_create(…)](fdio.h.md#fdio_create)
  - [fdio_currently_allocated_fd_count()](fdio.h.md#fdio_currently_allocated_fd_count)
  - [fdio_cwd_clone(…)](fd.h.md#fdio_cwd_clone)
  - [fdio_default_create()](fdio.h.md#fdio_default_create)
  - [fdio_fd_clone(…)](fd.h.md#fdio_fd_clone)
  - [fdio_fd_create(…)](fd.h.md#fdio_fd_create)
  - [fdio_fd_create_null()](fdio.h.md#fdio_fd_create_null)
  - [fdio_fd_transfer(…)](fd.h.md#fdio_fd_transfer)
  - [fdio_fd_transfer_or_clone(…)](fd.h.md#fdio_fd_transfer_or_clone)
  - [fdio_get_service_handle(…)](fdio.h.md#fdio_get_service_handle)
  - [fdio_get_vmo_clone(…)](io.h.md#fdio_get_vmo_clone)
  - [fdio_get_vmo_copy(…)](io.h.md#fdio_get_vmo_copy)
  - [fdio_get_vmo_exact(…)](io.h.md#fdio_get_vmo_exact)
  - [fdio_get_vmo_exec(…)](io.h.md#fdio_get_vmo_exec)
  - [fdio_get_zxio(…)](fdio.h.md#fdio_get_zxio)
  - [fdio_handle_fd(…)](io.h.md#fdio_handle_fd)
  - [fdio_ns_bind(…)](namespace.h.md#fdio_ns_bind)
  - [fdio_ns_bind_fd(…)](namespace.h.md#fdio_ns_bind_fd)
  - [fdio_ns_bind_local(…)](namespace.h.md#fdio_ns_bind_local)
  - [fdio_ns_chdir(…)](namespace.h.md#fdio_ns_chdir)
  - [fdio_ns_connect(…)](namespace.h.md#fdio_ns_connect)
  - [fdio_ns_create(…)](namespace.h.md#fdio_ns_create)
  - [fdio_ns_destroy(…)](namespace.h.md#fdio_ns_destroy)
  - [fdio_ns_export(…)](namespace.h.md#fdio_ns_export)
  - [fdio_ns_export_root(…)](namespace.h.md#fdio_ns_export_root)
  - [fdio_ns_free_flat_ns(…)](namespace.h.md#fdio_ns_free_flat_ns)
  - [fdio_ns_get_installed(…)](namespace.h.md#fdio_ns_get_installed)
  - [fdio_ns_is_bound(…)](namespace.h.md#fdio_ns_is_bound)
  - [fdio_ns_open(…)](namespace.h.md#fdio_ns_open)
  - [fdio_ns_opendir(…)](namespace.h.md#fdio_ns_opendir)
  - [fdio_ns_service_connect(…)](namespace.h.md#fdio_ns_service_connect)
  - [fdio_ns_unbind(…)](namespace.h.md#fdio_ns_unbind)
  - [fdio_null_create()](fdio.h.md#fdio_null_create)
  - [fdio_open(…)](directory.h.md#fdio_open)
  - [fdio_open_at(…)](directory.h.md#fdio_open_at)
  - [fdio_open_fd(…)](directory.h.md#fdio_open_fd)
  - [fdio_open_fd_at(…)](directory.h.md#fdio_open_fd_at)
  - [fdio_pipe_half(…)](io.h.md#fdio_pipe_half)
  - [fdio_service_clone(…)](directory.h.md#fdio_service_clone)
  - [fdio_service_clone_to(…)](directory.h.md#fdio_service_clone_to)
  - [fdio_service_connect(…)](directory.h.md#fdio_service_connect)
  - [fdio_service_connect_at(…)](directory.h.md#fdio_service_connect_at)
  - [fdio_service_connect_by_name(…)](directory.h.md#fdio_service_connect_by_name)
  - [fdio_spawn(…)](spawn.h.md#fdio_spawn)
  - [fdio_spawn_etc(…)](spawn.h.md#fdio_spawn_etc)
  - [fdio_spawn_vmo(…)](spawn.h.md#fdio_spawn_vmo)
  - [fdio_unbind_from_fd(…)](fdio.h.md#fdio_unbind_from_fd)
  - [fdio_unsafe_borrow_channel(…)](unsafe.h.md#fdio_unsafe_borrow_channel)
  - [fdio_unsafe_fd_to_io(…)](unsafe.h.md#fdio_unsafe_fd_to_io)
  - [fdio_unsafe_release(…)](unsafe.h.md#fdio_unsafe_release)
  - [fdio_unsafe_wait_begin(…)](unsafe.h.md#fdio_unsafe_wait_begin)
  - [fdio_unsafe_wait_end(…)](unsafe.h.md#fdio_unsafe_wait_end)
  - [fdio_wait_fd(…)](io.h.md#fdio_wait_fd)
  - [fdio_watch_directory(…)](watcher.h.md#fdio_watch_directory)
  - [fdio_zxio_create(…)](fdio.h.md#fdio_zxio_create)

## Typedefs and aliases

  - [fdio_flat_namespace_t](namespace.h.md#fdio_flat_namespace_t)
  - [fdio_ns_t](namespace.h.md#fdio_ns_t)
  - [fdio_open_local_func_t](namespace.h.md#fdio_open_local_func_t)
  - [fdio_spawn_action_t](spawn.h.md#fdio_spawn_action_t)
  - [fdio_t](fdio.h.md#fdio_t)
  - [vdirent_t](vfs.h.md#vdirent_t)
  - [vnattr_t](vfs.h.md#vnattr_t)
  - [watchdir_func_t](watcher.h.md#watchdir_func_t)
  - [zxio_ops_t](namespace.h.md#zxio_ops_t)
  - [zxio_storage_t](fdio.h.md#zxio_storage_t)
  - [zxio_t](fdio.h.md#zxio_t)

## Macros

  - [ATTR_ATIME](vfs.h.md#ATTR_ATIME)
  - [ATTR_CTIME](vfs.h.md#ATTR_CTIME)
  - [ATTR_MTIME](vfs.h.md#ATTR_MTIME)
  - [DTYPE_TO_VTYPE](vfs.h.md#DTYPE_TO_VTYPE)
  - [FDIO_EVT_ALL](io.h.md#FDIO_EVT_READABLE)
  - [FDIO_EVT_ERROR](io.h.md#FDIO_EVT_READABLE)
  - [FDIO_EVT_PEER_CLOSED](io.h.md#FDIO_EVT_READABLE)
  - [FDIO_EVT_READABLE](io.h.md#FDIO_EVT_READABLE)
  - [FDIO_EVT_WRITABLE](io.h.md#FDIO_EVT_READABLE)
  - [FDIO_FLAG_USE_FOR_STDIO](io.h.md#FDIO_FLAG_USE_FOR_STDIO)
  - [FDIO_SPAWN_ACTION_ADD_HANDLE](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_ACTION_ADD_NS_ENTRY](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_ACTION_CLONE_DIR](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_ACTION_CLONE_FD](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_ACTION_SET_NAME](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_ACTION_TRANSFER_FD](spawn.h.md#FDIO_SPAWN_ACTION_CLONE_FD)
  - [FDIO_SPAWN_CLONE_ALL](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_CLONE_ENVIRON](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_CLONE_JOB](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_CLONE_NAMESPACE](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_CLONE_STDIO](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_CLONE_UTC_CLOCK](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_DEFAULT_LDSVC](spawn.h.md#FDIO_SPAWN_CLONE_JOB)
  - [FDIO_SPAWN_ERR_MSG_MAX_LENGTH](spawn.h.md#FDIO_SPAWN_ERR_MSG_MAX_LENGTH)
  - [FS_HANDLE_BLOCK_DEVICE_ID](vfs.h.md#FS_HANDLE_BLOCK_DEVICE_ID)
  - [FS_HANDLE_ROOT_ID](vfs.h.md#FS_HANDLE_ROOT_ID)
  - [V_IRGRP](vfs.h.md#V_IRGRP)
  - [V_IROTH](vfs.h.md#V_IROTH)
  - [V_IRUSR](vfs.h.md#V_IRUSR)
  - [V_IRWXG](vfs.h.md#V_IRWXG)
  - [V_IRWXO](vfs.h.md#V_IRWXO)
  - [V_IRWXU](vfs.h.md#V_IRWXU)
  - [V_ISGID](vfs.h.md#V_ISGID)
  - [V_ISUID](vfs.h.md#V_ISUID)
  - [V_ISVTX](vfs.h.md#V_ISVTX)
  - [V_IWGRP](vfs.h.md#V_IWGRP)
  - [V_IWOTH](vfs.h.md#V_IWOTH)
  - [V_IWUSR](vfs.h.md#V_IWUSR)
  - [V_IXGRP](vfs.h.md#V_IXGRP)
  - [V_IXOTH](vfs.h.md#V_IXOTH)
  - [V_IXUSR](vfs.h.md#V_IXUSR)
  - [V_TYPE_BDEV](vfs.h.md#V_TYPE_BDEV)
  - [V_TYPE_CDEV](vfs.h.md#V_TYPE_CDEV)
  - [V_TYPE_DIR](vfs.h.md#V_TYPE_DIR)
  - [V_TYPE_FILE](vfs.h.md#V_TYPE_FILE)
  - [V_TYPE_LINK](vfs.h.md#V_TYPE_LINK)
  - [V_TYPE_MASK](vfs.h.md#V_TYPE_MASK)
  - [V_TYPE_PIPE](vfs.h.md#V_TYPE_PIPE)
  - [V_TYPE_SOCK](vfs.h.md#V_TYPE_SOCK)
  - [VNATTR_BLKSIZE](vfs.h.md#VNATTR_BLKSIZE)
  - [VTYPE_TO_DTYPE](vfs.h.md#VTYPE_TO_DTYPE)
  - [WATCH_EVENT_ADD_FILE](watcher.h.md#WATCH_EVENT_ADD_FILE)
  - [WATCH_EVENT_REMOVE_FILE](watcher.h.md#WATCH_EVENT_REMOVE_FILE)
  - [WATCH_EVENT_WAITING](watcher.h.md#WATCH_EVENT_WAITING)

