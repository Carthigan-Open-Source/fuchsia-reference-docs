[TOC]

# fuchsia.storage.metrics




## **STRUCTS**

### CallStatRaw {#CallStatRaw}
*Defined in [fuchsia.storage.metrics/storage-metrics.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-storage-metrics/storage-metrics.fidl#10)*

<p>Stats for calls. These stats track completed calls - they may or may not have
succeeded. Unless specified otherwise , time units are in nanoseconds and
data transferred is in bytes</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>minimum_latency</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Minimum time taken by a request to be served.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>maximum_latency</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Maximum time taken by a request to be served.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>total_time_spent</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total time spent to serve requests.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>total_calls</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Total number of calls.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes_transferred</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>byte_transferred may mean different things in different context. For
example, read and write may use it for bytes read/written, whereas
create/lseek may use bytes_transferred for file name length or number
of bytes lseek-ed from current position.
bytes_transferred has special meaning if the succeeded or failed.
On success:
Partitally succeeded calls, bytes fetched is less than bytes requested,
can be considered as successful. To keep latency and time_spent numbers
accurate, on success, bytes transferred is number bytes returned to
caller. It is NOT the number of bytes fetched from underlying subsystem
and it is NOT number of bytes requested by the caller.
On failure:
On failure, bytes_transferred is the number of bytes requested by the
caller.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CallStat {#CallStat}
*Defined in [fuchsia.storage.metrics/storage-metrics.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-storage-metrics/storage-metrics.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>success</code></td>
            <td>
                <code><a class='link' href='#CallStatRaw'>CallStatRaw</a></code>
            </td>
            <td><p>CallStat keeps track of the successful commands and failed commands
seperately as successful commands may generate completely different stats
than failed commands - a write() to read-only file handle may fail
in nanoseconds and if the stats tracked together, it will skew the
numbers.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>failure</code></td>
            <td>
                <code><a class='link' href='#CallStatRaw'>CallStatRaw</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FsMetrics {#FsMetrics}
*Defined in [fuchsia.storage.metrics/storage-metrics.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-storage-metrics/storage-metrics.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>create</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for create</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>read</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for read</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>write</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for write</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>truncate</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for truncate</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>unlink</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for unlink</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>rename</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for rename</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>lookup</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for directory lookups</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>open</code></td>
            <td>
                <code><a class='link' href='#CallStat'>CallStat</a></code>
            </td>
            <td><p>Call stats for open. This may or may
not include directory lookup during open</p>
</td>
            <td>No default</td>
        </tr>
</table>













