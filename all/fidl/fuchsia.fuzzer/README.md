[TOC]

# fuchsia.fuzzer

<p>A library of cross-process fuzzing protocols.</p>
<p>A fuzzer can be described in three parts:</p>
<ol>
<li>The code under test.</li>
<li>A fuzz target client that maps each test input to the interface of the code under test.</li>
<li>A fuzzing engine that generates new test inputs.</li>
</ol>
<p>Each execution of the code under test with a test input is a single fuzzing iteration. A fuzzer
will perform iterations repeatedly until a defect is found or some other stopping condition is
reached (e.g. a time limit).</p>
<p>In coverage-guided fuzzing, the code under test is instrumented to provide code coverage
information back to the fuzzing engine. The engine maintains a set of coverage-increasing inputs
called a corpus, and mutates these inputs to create new ones.</p>
<p>Source-based instrumentation can be added by the compiler, but this generally assumes all three
parts are combined into a single process. For general-purpose FIDL fuzzing on Fuchsia, these
parts need to be able to reside in different processes. The protocols in this library allow
the interactions between those parts to happen over FIDL interfaces.</p>
<p>For more details, see https://fuchsia.dev/fuchsia-src/development/testing/fuzzing/overview</p>

## **PROTOCOLS**

## Coverage {#Coverage}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=71)*

<p>Aggregated sanitizer coverage data proxied from other processes.</p>
<p>For cross-process fuzzing. the code under test needs to proxy its code coverage data back to
fuzzing engine. The Coverage protocol describes this action, with the code under test as the
client and the fuzzing engine as the server. There are two types of methods:</p>
<ol>
<li>Some coverage, such as inline 8-bit counters and PC tables, is written to specific memory
locations. This data is forwarded to engine by setting up shared buffers. These methods
correspond to the LLVM compiler_rt <code>__sanitizer_cov_*_init</code> functions supported by
libFuzzer.</li>
<li>Other coverage is associated with specific machine instructions being called, e.g. CMP
instructions. Rather than provide each traced instruction to the engine in a separate FIDL
call, a shared buffer is set up and the instructions are batched. The traced instructions
correspond to the LLVM compiler_rt <code>__sanitizer_cov_trace_*</code> functions.</li>
</ol>

### AddInline8BitCounters {#fuchsia.fuzzer/Coverage.AddInline8BitCounters}

<p>Registers the provided VMO to be used for inline 8-bit edge counters.</p>
<p>This should be called for each element in a process's DSO map, i.e. for the process itself
and any shared objects it loads. On error, the fuzzing engine will close the channel with an
epitaph.</p>
<p>See https://clang.llvm.org/docs/SanitizerCoverage.html#inline-8bit-counters</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>inline_8bit_counters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AddPcTable {#fuchsia.fuzzer/Coverage.AddPcTable}

<p>Registers the provided VMO to be used for a table of instrumented PCs.</p>
<p>This should be called for each element in a process's DSO map, i.e. for the process itself
and any shared objects it loads. On error, the fuzzing engine will close the channel with an
epitaph.</p>
<p>See https://clang.llvm.org/docs/SanitizerCoverage.html#pc-table</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pcs</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### AddTraces {#fuchsia.fuzzer/Coverage.AddTraces}

<p>Registers the provided VMO to be used as a circular buffer of traced instructions.</p>
<p>This should be called once per client. Subsequent calls will replace the previous VMO.
On error, the fuzzing engine will close the channel with an epitaph.</p>
<p>See https://clang.llvm.org/docs/SanitizerCoverage.html#tracing-data-flow</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>instruction_traces</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## DataProvider {#DataProvider}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=112)*

<p>Partitions fuzzer test inputs for multiple consumers based on in-place labels.</p>
<p>For traditional single-process fuzzers, the fuzzing engine generates a sequence of bytes known
as a test input that the fuzz target function uses to exercise the interface to the code under
test. For multi-process FIDL fuzzing, it may need to provide data to fake dependencies of the
code under test in addition to the fuzz target function. To achieve this, the fuzzing engine can
acts as a server for this protocol with the fuzz target function and one or more of the proxies
as clients.</p>
<p>Implementations should split the single test input between the different consumers in a way that
is &quot;fuzzer-stable&quot;, i.e. most mutations such as adding or removing bytes shouldn't radically
alter what data the consumers receive.</p>

### AddConsumer {#fuchsia.fuzzer/DataProvider.AddConsumer}

<p>Associates a shared VMO with a partition label.</p>
<p>Registers the provided VMO to be used for transferring the test input of an additional data
consumer. The labels are typically provided as command-line arguments to the engine.</p>
<p>Returns ZX_ERR_INVALID_ARGS if the engine does not recognize the label.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>label</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr><tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Engine {#Engine}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=45)*

<p>Fuzzing engine interface to FIDL framework</p>
<p>When started, the fuzzing engine provides the |Coverage| and |DataProvider| interfaces, and
invokes the |LlvmFuzzer| interface to set up and begin fuzzing. This interface allows the
framework to provide the overall fuzzer configuration and wait for the engine to exit.</p>

### Start {#fuchsia.fuzzer/Engine.Start}

<p>Starts the fuzzing engine.</p>
<p>This method takes the data consumer labels and libFuzzer options described in |Arguments|
above. It performs fuzzing iterations repeatedly in a loop, and does not return until:</p>
<ul>
<li>The engine reaches a stopping condition, e.g. <code>-max_total_time=3600</code>.</li>
<li>The engine detects an error, e.g. libFuzzer's crash handler is invoked.</li>
</ul>
<p>This method can only be called once. Additional calls will return an error.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EngineOptions'>EngineOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## LlvmFuzzer {#LlvmFuzzer}
*Defined in [fuchsia.fuzzer/fuzzer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=131)*

<p>FIDL interface for the libFuzzer interface function.</p>
<p>This protocol is the analogue of the LLVMFuzzer* C ABI defined by
https://github.com/llvm/llvm-project/blob/HEAD/compiler-rt/lib/fuzzer/FuzzerInterface.h.
Currently, only the method corresponding to the mandatory fuzz target function is defined, i.e.
<code>extern &quot;C&quot; int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size);</code></p>
<p>The fuzzing engine is the client of this protocol.</p>

### Initialize {#fuchsia.fuzzer/LlvmFuzzer.Initialize}

<p>FIDL equivalent of the startup initializtion function.</p>
<p>The provided VMO will be used by the |DataProvider| to provide test input data for each
fuzzing iteration.</p>
<p>The libFuzzer options, as described by https://llvm.org/docs/LibFuzzer.html#options are also
provided so that the client may modify and return them as described in
https://llvm.org/docs/LibFuzzer.html#startup-initialization.</p>
<p>It is an error to call this method more than once. The channel is closed on error.</p>
<p>This method should always return 0. The C ABI has reserved non-zero return values for future
use.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EngineOptions'>EngineOptions</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EngineOptions'>EngineOptions</a></code>
            </td>
        </tr></table>

### TestOneInput {#fuchsia.fuzzer/LlvmFuzzer.TestOneInput}

<p>FIDL equivalent of the fuzz target function.</p>
<p>See https://llvm.org/docs/LibFuzzer.html#fuzz-target for the C ABI equivalent. This method
should use the data provided by the |DataProvider| protocol above to invoke one or more FIDL
methods for the service under test.</p>
<p>As with C ABI function, the fuzzing engine will invoke this protocol and method many
times with each invocation corresponding to a different fuzzing iteration. For each
iteration inputs, the engine's |DataProvider| will generate a test input by examining the
coverage data returned by the proxy associated with the code under test.</p>
<p>This method should always return 0, even if the code under test encounters a recoverable
error. The C ABI has reserved non-zero return values for future use.</p>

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
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_LABEL_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=32">MAX_LABEL_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_OPTION_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=37">MAX_OPTION_COUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_OPTION_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=36">MAX_OPTION_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EngineOptions">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fuzzing/fidl/fuzzer.fidl;l=35">EngineOptions</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_OPTION_COUNT'>MAX_OPTION_COUNT</a></code>]</td>
            <td><p>A list of libFuzzer options, as defined in https://llvm.org/docs/LibFuzzer.html#options.</p>
</td>
        </tr></table>

