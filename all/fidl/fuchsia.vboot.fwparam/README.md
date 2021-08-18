<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.vboot.fwparam



## **PROTOCOLS**

## FirmwareParam {#FirmwareParam}
*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=123)*



### Get {#FirmwareParam.Get}

<p>Get |key|.
Returns ZX_ERR_NOT_SUPPORTED if the given key is unsupported.
Returns ZX_ERR_INTERNAL if an internal error occurred (e.g.
communicating to the firmware parameter storage).</p>


#### Request {#FirmwareParam.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#Key'>Key</a></code>
            </td>
        </tr></table>


#### Response {#FirmwareParam.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FirmwareParam_Get_Result'>FirmwareParam_Get_Result</a></code>
            </td>
        </tr></table>

### Set {#FirmwareParam.Set}

<p>Set |key| to |value|.
Returns ZX_ERR_NOT_SUPPORTED if the given key is unsupported.
Returns ZX_ERR_IO_REFUSED if the given key is read-only.
Returns ZX_ERR_INVALID_ARGS if the value written to the key is invalid.
Returns ZX_ERR_INTERNAL if an internal error occurred (e.g.
communicating to the firmware parameter storage).</p>


#### Request {#FirmwareParam.Set_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#Key'>Key</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#FirmwareParam.Set_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FirmwareParam_Set_Result'>FirmwareParam_Set_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FirmwareParam_Get_Response  {#FirmwareParam_Get_Response data-text="FirmwareParam_Get_Response"}
*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=130)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FirmwareParam_Get_Response.result">
            <td><code>result</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FirmwareParam_Set_Response  {#FirmwareParam_Set_Response data-text="FirmwareParam_Set_Response"}
*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=143)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### BootTarget [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BootTarget}
Type: <code>uint32</code>

*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=21)*

<p>Boot targets for DEV_DEFAULT_BOOT.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BootTarget.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>0</code></td>
            <td><p>Boot from internal disk by default.</p>

</td>
        </tr><tr id="BootTarget.EXTERNAL">
            <td><code>EXTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>Boot from external disk by default.</p>

</td>
        </tr><tr id="BootTarget.ALTFW">
            <td><code>ALTFW</code></td>
            <td><code>2</code></td>
            <td><p>Boot from altfw by default.</p>

</td>
        </tr></table>

### FirmwareResult [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FirmwareResult}
Type: <code>uint32</code>

*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=9)*

<p>Firmware result codes for NvramKey.FW_RESULT and NvramKey.PREV_RESULT.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FirmwareResult.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td><p>Unknown.</p>

</td>
        </tr><tr id="FirmwareResult.TRYING">
            <td><code>TRYING</code></td>
            <td><code>1</code></td>
            <td><p>Trying a new slot, but haven't reached success/failure.</p>

</td>
        </tr><tr id="FirmwareResult.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>2</code></td>
            <td><p>Successfully booted the OS.</p>

</td>
        </tr><tr id="FirmwareResult.FAILURE">
            <td><code>FAILURE</code></td>
            <td><code>3</code></td>
            <td><p>Known failure.</p>

</td>
        </tr></table>

### Key [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Key}
Type: <code>uint32</code>

*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=33)*

<p>Keys found in nvram.
https://source.chromium.org/chromiumos/chromiumos/codesearch/+/main:src/platform/vboot_reference/firmware/2lib/2nvstorage.c,
vb2_nv_get()</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Key.FIRMWARE_SETTINGS_RESET">
            <td><code>FIRMWARE_SETTINGS_RESET</code></td>
            <td><code>0</code></td>
            <td><p>Parameter values have been reset to defaults (flag for firmware).
0=clear; 1=set.</p>

</td>
        </tr><tr id="Key.KERNEL_SETTINGS_RESET">
            <td><code>KERNEL_SETTINGS_RESET</code></td>
            <td><code>1</code></td>
            <td><p>Parameter values have been reset to defaults (flag for kernel).
0=clear; 1=set.</p>

</td>
        </tr><tr id="Key.DEBUG_RESET_MODE">
            <td><code>DEBUG_RESET_MODE</code></td>
            <td><code>2</code></td>
            <td><p>Request debug reset on next S3-&gt;S0 transition.  0=clear; 1=set.</p>

</td>
        </tr><tr id="Key.TRY_NEXT">
            <td><code>TRY_NEXT</code></td>
            <td><code>3</code></td>
            <td><p>Firmware slot to try next.  0=A; 1=B</p>

</td>
        </tr><tr id="Key.TRY_COUNT">
            <td><code>TRY_COUNT</code></td>
            <td><code>4</code></td>
            <td><p>Number of times to try booting RW firmware slot B before slot A.
Valid range: 0-15.</p>
<p>For VB2; number of times to try booting the slot indicated by
TRY_NEXT.  On a 1-&gt;0 transition of try count; TRY_NEXT
will be set to the other slot.</p>

</td>
        </tr><tr id="Key.RECOVERY_REQUEST">
            <td><code>RECOVERY_REQUEST</code></td>
            <td><code>5</code></td>
            <td><p>Request recovery mode on next boot; see 2recovery_reason.h for
currently defined reason codes.  8-bit value.</p>

</td>
        </tr><tr id="Key.LOCALIZATION_INDEX">
            <td><code>LOCALIZATION_INDEX</code></td>
            <td><code>6</code></td>
            <td><p>Localization index for screen bitmaps displayed by firmware.
8-bit value.</p>

</td>
        </tr><tr id="Key.KERNEL_FIELD">
            <td><code>KERNEL_FIELD</code></td>
            <td><code>7</code></td>
            <td><p>Field reserved for kernel/user-mode use; 16-bit value.</p>

</td>
        </tr><tr id="Key.DEV_BOOT_EXTERNAL">
            <td><code>DEV_BOOT_EXTERNAL</code></td>
            <td><code>8</code></td>
            <td><p>Allow booting from external disk in developer mode.  0=no; 1=yes.</p>

</td>
        </tr><tr id="Key.DEV_BOOT_ALTFW">
            <td><code>DEV_BOOT_ALTFW</code></td>
            <td><code>9</code></td>
            <td><p>Allow booting of legacy OSes in developer mode.  0=no; 1=yes.</p>

</td>
        </tr><tr id="Key.DEV_BOOT_SIGNED_ONLY">
            <td><code>DEV_BOOT_SIGNED_ONLY</code></td>
            <td><code>10</code></td>
            <td><p>Only boot Google-signed images in developer mode.  0=no; 1=yes.</p>

</td>
        </tr><tr id="Key.DEV_DEFAULT_BOOT">
            <td><code>DEV_DEFAULT_BOOT</code></td>
            <td><code>11</code></td>
            <td><p>Set default boot mode (see BootTarget)</p>

</td>
        </tr><tr id="Key.DEV_ENABLE_UDC">
            <td><code>DEV_ENABLE_UDC</code></td>
            <td><code>12</code></td>
            <td><p>Enable USB Device Controller</p>

</td>
        </tr><tr id="Key.DISABLE_DEV_REQUEST">
            <td><code>DISABLE_DEV_REQUEST</code></td>
            <td><code>13</code></td>
            <td><p>Set by userspace to request that RO firmware disable dev-mode on the
next boot. This is likely only possible if the dev-switch is
virtual.</p>

</td>
        </tr><tr id="Key.DISPLAY_REQUEST">
            <td><code>DISPLAY_REQUEST</code></td>
            <td><code>14</code></td>
            <td><p>Set and cleared by vboot to request that display be initialized
at boot time, so that BIOS screens can be displayed. 0=no, 1=yes.</p>

</td>
        </tr><tr id="Key.CLEAR_TPM_OWNER_REQUEST">
            <td><code>CLEAR_TPM_OWNER_REQUEST</code></td>
            <td><code>15</code></td>
            <td><p>Request that the firmware clear the TPM owner on the next boot.</p>

</td>
        </tr><tr id="Key.CLEAR_TPM_OWNER_DONE">
            <td><code>CLEAR_TPM_OWNER_DONE</code></td>
            <td><code>16</code></td>
            <td><p>Flag that TPM owner was cleared on request.</p>

</td>
        </tr><tr id="Key.TPM_REQUESTED_REBOOT">
            <td><code>TPM_REQUESTED_REBOOT</code></td>
            <td><code>17</code></td>
            <td><p>TPM requested a reboot already.</p>

</td>
        </tr><tr id="Key.RECOVERY_SUBCODE">
            <td><code>RECOVERY_SUBCODE</code></td>
            <td><code>18</code></td>
            <td><p>More details on recovery reason</p>

</td>
        </tr><tr id="Key.BACKUP_NVRAM_REQUEST">
            <td><code>BACKUP_NVRAM_REQUEST</code></td>
            <td><code>19</code></td>
            <td><p>Request that NVRAM be backed up at next boot if possible.</p>

</td>
        </tr><tr id="Key.FW_TRIED">
            <td><code>FW_TRIED</code></td>
            <td><code>20</code></td>
            <td><p>Firmware slot tried this boot (0=A, 1=B)</p>

</td>
        </tr><tr id="Key.FW_RESULT">
            <td><code>FW_RESULT</code></td>
            <td><code>21</code></td>
            <td><p>Result of trying that firmware (see FirmwareResult)</p>

</td>
        </tr><tr id="Key.FW_PREV_TRIED">
            <td><code>FW_PREV_TRIED</code></td>
            <td><code>22</code></td>
            <td><p>Firmware slot tried previous boot (0=A, 1=B)</p>

</td>
        </tr><tr id="Key.FW_PREV_RESULT">
            <td><code>FW_PREV_RESULT</code></td>
            <td><code>23</code></td>
            <td><p>Result of trying that firmware (see FirmwareResult)</p>

</td>
        </tr><tr id="Key.REQ_WIPEOUT">
            <td><code>REQ_WIPEOUT</code></td>
            <td><code>24</code></td>
            <td><p>Request wipeout of the device by the app.</p>

</td>
        </tr><tr id="Key.BOOT_ON_AC_DETECT">
            <td><code>BOOT_ON_AC_DETECT</code></td>
            <td><code>25</code></td>
            <td><p>Boot system when AC detected (0=no, 1=yes).</p>

</td>
        </tr><tr id="Key.TRY_RO_SYNC">
            <td><code>TRY_RO_SYNC</code></td>
            <td><code>26</code></td>
            <td><p>Try to update the EC-RO image after updating the EC-RW image
(0=no, 1=yes).</p>

</td>
        </tr><tr id="Key.BATTERY_CUTOFF_REQUEST">
            <td><code>BATTERY_CUTOFF_REQUEST</code></td>
            <td><code>27</code></td>
            <td><p>Cut off battery and shutdown on next boot.</p>

</td>
        </tr><tr id="Key.KERNEL_MAX_ROLLFORWARD">
            <td><code>KERNEL_MAX_ROLLFORWARD</code></td>
            <td><code>28</code></td>
            <td><p>Maximum kernel version to roll forward to</p>

</td>
        </tr><tr id="Key.FW_MAX_ROLLFORWARD">
            <td><code>FW_MAX_ROLLFORWARD</code></td>
            <td><code>29</code></td>
            <td><p>Maximum firmware version to roll forward to.  Returns
VB2_MAX_ROLLFORWARD_MAX_V1_DEFAULT for V1.</p>

</td>
        </tr><tr id="Key.POST_EC_SYNC_DELAY">
            <td><code>POST_EC_SYNC_DELAY</code></td>
            <td><code>30</code></td>
            <td><p>Add a short delay after EC software sync for any interaction
with EC-RW (persistent).  Formerly used for programmatically
testing Alt OS booting.</p>

</td>
        </tr><tr id="Key.DIAG_REQUEST">
            <td><code>DIAG_REQUEST</code></td>
            <td><code>31</code></td>
            <td><p>Request booting of diagnostic rom.  0=no, 1=yes.</p>

</td>
        </tr><tr id="Key.MINIOS_PRIORITY">
            <td><code>MINIOS_PRIORITY</code></td>
            <td><code>32</code></td>
            <td><p>Priority of miniOS partition to load: 0=MINIOS-A, 1=MINIOS-B.</p>

</td>
        </tr></table>





## **UNIONS**

### FirmwareParam_Get_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FirmwareParam_Get_Result data-text="FirmwareParam_Get_Result"}
*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=130)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FirmwareParam_Get_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FirmwareParam_Get_Response'>FirmwareParam_Get_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FirmwareParam_Get_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FirmwareParam_Set_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FirmwareParam_Set_Result data-text="FirmwareParam_Set_Result"}
*Defined in [fuchsia.vboot.fwparam/fwparam.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.vboot.fwparam/fwparam.fidl;l=143)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FirmwareParam_Set_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FirmwareParam_Set_Response'>FirmwareParam_Set_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FirmwareParam_Set_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







