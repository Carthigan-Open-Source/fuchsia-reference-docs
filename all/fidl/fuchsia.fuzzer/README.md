<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fuzzer

<p>A library of cross-process fuzzing protocols.</p>
<p>A fuzzer can be described in three parts:</p>
<ol>
<li>The code under test.</li>
<li>A fuzz target function that maps each test input to the interface of the code under test.</li>
<li>A fuzzing engine that generates new test inputs.
For more details, see https://fuchsia.dev/fuchsia-src/development/testing/fuzzing/overview</li>
</ol>
<p>LLVM's libFuzzer is a coverage-guided fuzzing engine. It includes a pair of interfaces for
coordinating test execution and coverage collection from one or more remote processes. LibFuzzer
refers to the methods invoked by the engine process and executed in a remote process as the
&quot;FuzzerRemote&quot; interface, and to the methods invoked by remote processes and executed in the
engine processto the &quot;FuzzerProxy&quot; interface.</p>
<p>Notably, these interfaces do NOT specify how calls are forwarded from the one process to the
other. Instead, the libFuzzer runtime (in the engine process) and the libFuzzerRemote runtime
(in the remote processes) both assume they will be linked against a transport library that
implements the each interface in the other process, i.e.:</p>
<ul>
<li>The engine process is linked against an implementation of the FuzzerRemote interface that
forwards to the remote process.</li>
<li>The remote process is linked against an implementation of the FuzzerProxy interface that
forwards to the engine process.</li>
</ul>
<p>The protocols in this library are designed to match these interfaces expectations and provide
a compatible Fuchsia transport library for libFuzzer using FIDL and Zircon objects.</p>
<p>See also:
https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/fuzzer/FuzzerRemoteInterface.h</p>


## **PROTOCOLS**

## DataProvider {#DataProvider}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=152)*

<p>Splits the engine process's fuzzer test input between multiple remote processes.</p>
<p>For traditional single-process fuzzers, the fuzzing engine generates a sequence of bytes known
as a test input that the fuzz target function uses to exercise the interface to the code under
test. For multi-process FIDL fuzzing, it may also need to provide data to fake dependencies of
the code under test, or &quot;fakes&quot;, in addition to the fuzz target function.</p>
<p>When possible, these fakes should be implemented within the engine process itself and draw
directly from the provided test input. If the fakes must be executed in a separate process, they
can consume a portion of the test input using this protocol.</p>
<p>Implementations should split the single test input between the different consumers in a way that
is &quot;fuzzer-stable&quot;, i.e. most mutations such as adding or removing bytes shouldn't radically
alter what data the consumers receive.</p>


### Register {#DataProvider.Register}

<p>Associates a shared VMO with a partition label.</p>
<p>Registers the provided VMO to be used for transferring the test input of an additional data
consumer. The DataProvider implementation must provide a way to add labels before consumers
connect, and fuzzer authors must add them during initialization. This is required for the
DataProvider to be able to partition the test input in the same manner regardless of when
a data consumer connects. The provided eventpair should be used to signal when test input
data is available.</p>
<p>The channel is closed on error. Clients should not attempt to reconnect.</p>


#### Request {#DataProvider.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>label</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr><tr>
            <td><code>ep</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr><tr>
            <td><code>buf</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#DataProvider.Register_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Proxy {#Proxy}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=64)*

<p>Underlying transport for libFuzzer's FuzzerProxy interface on Fuchsia.</p>
<p>This protocol provides methods that remote processes can use to register themselves, their
coverage data, and any encountered errors with the fuzzing engine process. These methods should
only be used during set-up (Connect, AddCoverage) or tear-down (HandleError). All other
coordination between processes during fuzzing should use the objects shared during set-up, e.g.
the eventpair and VMOs.</p>


### AddCoverage {#Proxy.AddCoverage}

<p>Registers the provided VMOs to be used for inline 8-bit edge counters and PC tables.</p>
<p>This should be called for each element in a process's DSO map, i.e. for the process itself
and any shared objects it loads. The fuzzing engine will exit if it encounters any errors in
setting up the shared coverage.</p>
<p>The channel is closed on error. Clients should not attempt to reconnect.</p>
<p>See also:
https://clang.llvm.org/docs/SanitizerCoverage.html#inline-8bit-counters
https://clang.llvm.org/docs/SanitizerCoverage.html#pc-table</p>


#### Request {#Proxy.AddCoverage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>inline_8bit_counters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr><tr>
            <td><code>pcs</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#Proxy.AddCoverage_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Connect {#Proxy.Connect}

<p>Registers the remote process with the fuzzing engine.</p>
<p>This method is called once per connection by the remote process to register its process ID,
as used by the libFuzzer interfaces, and an eventpair by which the engine and remote
processes can signal each other. The engine returns the subset of the fuzzing options that
are needed by the remote process.</p>
<p>The channel is closed on error. Clients should not attempt to reconnect.</p>


#### Request {#Proxy.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>paired</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>


#### Response {#Proxy.Connect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#FuzzerProxiedOptions'>FuzzerProxiedOptions</a></code>
            </td>
        </tr></table>

### HandleError {#Proxy.HandleError}

<p>Reports detection of a monitored error condition.</p>
<p>libFuzzer has a number of error conditions it monitors. It will halt fuzzing and report
detailed error information when these conditions are detected. With this method, the remote
process can notify the engine process of one of these errors. It also includes a generic
parameter used by some of the libFuzzer error callbacks (e.g. FuzzerMallocLimitCallback),
and a tear-off protocol for requesting further diagnostic information from the remote
process.</p>
<p>The channel is closed on error. Clients should not attempt to reconnect.</p>
<p>See also:
https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/fuzzer/FuzzerMonitor.h</p>


#### Request {#Proxy.HandleError_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#FuzzerError'>FuzzerError</a></code>
            </td>
        </tr><tr>
            <td><code>param</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>diagnostics</code></td>
            <td>
                <code><a class='link' href='#RemoteDiagnostics'>RemoteDiagnostics</a></code>
            </td>
        </tr></table>



## RemoteDiagnostics {#RemoteDiagnostics}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=124)*

<p>Tear-off protocol for requesting diagnostics from a remote process.</p>
<p>When handling errors, libFuzzer will request that the remote process print certain types of
information as part of dumping detailed information related to the error. This protocol provides
the engine process a means to send these requests back to the remote process.</p>
<p>Implementations should take care to track the thread and/or other execution context that
instantiates the service, as requests should be satisfied from the same context.</p>


### PrintMemoryProfile {#RemoteDiagnostics.PrintMemoryProfile}

<p>Prints the memory statistics from the thread that invoked Proxy.HandleError to the remote
process's standard output, which is either the engine process's stdout or logfile.</p>


#### Request {#RemoteDiagnostics.PrintMemoryProfile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RemoteDiagnostics.PrintMemoryProfile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### PrintStackTrace {#RemoteDiagnostics.PrintStackTrace}

<p>Prints the call stack from the thread that invoked Proxy.HandleError to the remote process's
standard output, which is either the engine process's stdout or logfile.</p>


#### Request {#RemoteDiagnostics.PrintStackTrace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RemoteDiagnostics.PrintStackTrace_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### FuzzerError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FuzzerError}
Type: <code>uint8</code>

*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FuzzerError.CRASH">
            <td><code>CRASH</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FuzzerError.DEATH">
            <td><code>DEATH</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FuzzerError.EXIT">
            <td><code>EXIT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="FuzzerError.LEAK">
            <td><code>LEAK</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="FuzzerError.MALLOC_LIMIT">
            <td><code>MALLOC_LIMIT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="FuzzerError.RSS_LIMIT">
            <td><code>RSS_LIMIT</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_LABEL_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=135">MAX_LABEL_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_OPTIONS_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=42">MAX_OPTIONS_SIZE</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>int32</code></td>
            <td><p>libFuzzer's FuzzerProxiedOptions are sent from the FuzzerProxy to the FuzzerRemote as an opaque
sequence of bytes.</p>
<p>See also:
https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/fuzzer/FuzzerRemoteInterface.h</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FuzzerProxiedOptions">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fuzzing/fidl/fuzzer.fidl;l=43">FuzzerProxiedOptions</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_OPTIONS_SIZE'>MAX_OPTIONS_SIZE</a></code>]</td>
            <td>
</td>
        </tr></table>

