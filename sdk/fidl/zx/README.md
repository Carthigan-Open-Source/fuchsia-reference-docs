[TOC]

# zx






## **ENUMS**

### obj_type {#obj_type}
Type: <code>uint32</code>

*Defined in [zx/zx_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=60)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="obj_type.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="obj_type.PROCESS">
            <td><code>PROCESS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="obj_type.THREAD">
            <td><code>THREAD</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="obj_type.VMO">
            <td><code>VMO</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="obj_type.CHANNEL">
            <td><code>CHANNEL</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="obj_type.EVENT">
            <td><code>EVENT</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="obj_type.PORT">
            <td><code>PORT</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="obj_type.INTERRUPT">
            <td><code>INTERRUPT</code></td>
            <td><code>9</code></td>
            <td></td>
        </tr><tr id="obj_type.PCI_DEVICE">
            <td><code>PCI_DEVICE</code></td>
            <td><code>11</code></td>
            <td></td>
        </tr><tr id="obj_type.LOG">
            <td><code>LOG</code></td>
            <td><code>12</code></td>
            <td></td>
        </tr><tr id="obj_type.SOCKET">
            <td><code>SOCKET</code></td>
            <td><code>14</code></td>
            <td></td>
        </tr><tr id="obj_type.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>15</code></td>
            <td></td>
        </tr><tr id="obj_type.EVENTPAIR">
            <td><code>EVENTPAIR</code></td>
            <td><code>16</code></td>
            <td></td>
        </tr><tr id="obj_type.JOB">
            <td><code>JOB</code></td>
            <td><code>17</code></td>
            <td></td>
        </tr><tr id="obj_type.VMAR">
            <td><code>VMAR</code></td>
            <td><code>18</code></td>
            <td></td>
        </tr><tr id="obj_type.FIFO">
            <td><code>FIFO</code></td>
            <td><code>19</code></td>
            <td></td>
        </tr><tr id="obj_type.GUEST">
            <td><code>GUEST</code></td>
            <td><code>20</code></td>
            <td></td>
        </tr><tr id="obj_type.VCPU">
            <td><code>VCPU</code></td>
            <td><code>21</code></td>
            <td></td>
        </tr><tr id="obj_type.TIMER">
            <td><code>TIMER</code></td>
            <td><code>22</code></td>
            <td></td>
        </tr><tr id="obj_type.IOMMU">
            <td><code>IOMMU</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr><tr id="obj_type.BTI">
            <td><code>BTI</code></td>
            <td><code>24</code></td>
            <td></td>
        </tr><tr id="obj_type.PROFILE">
            <td><code>PROFILE</code></td>
            <td><code>25</code></td>
            <td></td>
        </tr><tr id="obj_type.PMT">
            <td><code>PMT</code></td>
            <td><code>26</code></td>
            <td></td>
        </tr><tr id="obj_type.SUSPEND_TOKEN">
            <td><code>SUSPEND_TOKEN</code></td>
            <td><code>27</code></td>
            <td></td>
        </tr><tr id="obj_type.PAGER">
            <td><code>PAGER</code></td>
            <td><code>28</code></td>
            <td></td>
        </tr><tr id="obj_type.EXCEPTION">
            <td><code>EXCEPTION</code></td>
            <td><code>29</code></td>
            <td></td>
        </tr><tr id="obj_type.CLOCK">
            <td><code>CLOCK</code></td>
            <td><code>30</code></td>
            <td></td>
        </tr><tr id="obj_type.STREAM">
            <td><code>STREAM</code></td>
            <td><code>31</code></td>
            <td></td>
        </tr><tr id="obj_type.MSI_ALLOCATION">
            <td><code>MSI_ALLOCATION</code></td>
            <td><code>32</code></td>
            <td></td>
        </tr><tr id="obj_type.MSI_INTERRUPT">
            <td><code>MSI_INTERRUPT</code></td>
            <td><code>33</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CHANNEL_MAX_MSG_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=55">CHANNEL_MAX_MSG_BYTES</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="CHANNEL_MAX_MSG_HANDLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=56">CHANNEL_MAX_MSG_HANDLES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CPUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=58">MAX_CPUS</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=57">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="duration">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=23">duration</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr><tr id="gpaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=41">gpaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr><tr id="koid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=29">koid</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr><tr id="off">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=44">off</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr><tr id="paddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=35">paddr</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr><tr id="paddr32">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=38">paddr32</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr><tr id="procarg">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=47">procarg</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr><tr id="signals">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=50">signals</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr><tr id="status">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=16">status</a></td>
            <td>
                <code>int32</code></td>
            <td></td>
        </tr><tr id="ticks">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=26">ticks</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr><tr id="time">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=20">time</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr><tr id="vaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:zircon/vdso/zx_common.fidl;l=32">vaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr></table>

