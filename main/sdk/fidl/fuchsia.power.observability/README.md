<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.observability

<p>Cross-language shared constants for tracking observability in inspect.</p>
<p>The constants below are inspect keys. We name them so that the names shown
in Inspect output associate well with their meaning.</p>
<p>Some conventions used for uniform reporting:</p>
<ul>
<li>All timestamps are expressed in nanoseconds, and suffixed with "_ns".</li>
<li>All durations are expressed in nanoseconds, and suffixed with "_ns".</li>
<li>All plain counters are suffixed with <code>_count</code>.</li>
<li>All node constant names are suffixed with <code>_NODE</code>.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>








## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="BOOT_MONO_DIFF">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=204">BOOT_MONO_DIFF</a></td>
                    <td><code>boot_monotonic_difference_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The delta between the boot and monotonic clocks after resuming from
suspend, in nanoseconds.
Formula: mono_time_ns = boot_time_ns - boot_monotonic_difference_ns</p>
</td>
        </tr>
        <tr id="BOOT_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=199">BOOT_TIME</a></td>
                    <td><code>boot_time_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The boot time captured after resuming from suspend, in nanoseconds.</p>
</td>
        </tr>
        <tr id="BOOT_TO_MONO_NODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=27">BOOT_TO_MONO_NODE</a></td>
                    <td><code>boot_to_monotonic_timeline</code></td>
                    <td><code>String</code></td>
            <td><p>Label of an inspect node tracking boot vs monotonic timestamps.</p>
</td>
        </tr>
        <tr id="RESUME_CALLBACK_PHASE_END_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=190">RESUME_CALLBACK_PHASE_END_AT</a></td>
                    <td><code>resume_callbacks_ended_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos, for the end of resume callback processing.
Resume is not gated on phase completion.
Event is recorded in SUSPEND_EVENTS_NODE.</p>
</td>
        </tr>
        <tr id="RESUME_CALLBACK_PHASE_START_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=185">RESUME_CALLBACK_PHASE_START_AT</a></td>
                    <td><code>resume_callbacks_started_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos, for the start of resume callback processing.
Resume is not gated on phase completion.
Event is recorded in SUSPEND_EVENTS_NODE.</p>
</td>
        </tr>
        <tr id="SUSPEND_ATTEMPTED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=64">SUSPEND_ATTEMPTED_AT</a></td>
                    <td><code>attempted_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos at which suspend was attempted.</p>
</td>
        </tr>
        <tr id="SUSPEND_ATTEMPT_BLOCKED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=78">SUSPEND_ATTEMPT_BLOCKED_AT</a></td>
                    <td><code>attempt_blocked_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a suspend attempt was blocked internally.
Suspend may be repeatedly blocked until all suspend locks and suspend
blockers have been dropped.</p>
</td>
        </tr>
        <tr id="SUSPEND_BLOCKER_ACQUIRED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=37">SUSPEND_BLOCKER_ACQUIRED_AT</a></td>
                    <td><code>suspend_blocker_acquired_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when at least one suspend blocker is acquired.
This occurs when an internal procedure needs to prevent suspension.
For example, when servicing a wake lease request, system-activity-governor
will acquire a suspend blocker for the lifetime of the wake lease token.
This prevents suspension even while the underlying power broker lease is
pending.</p>
</td>
        </tr>
        <tr id="SUSPEND_BLOCKER_DROPPED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=40">SUSPEND_BLOCKER_DROPPED_AT</a></td>
                    <td><code>suspend_blocker_dropped_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when the last suspend blocker is dropped.</p>
</td>
        </tr>
        <tr id="SUSPEND_CALLBACK_PHASE_END_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=180">SUSPEND_CALLBACK_PHASE_END_AT</a></td>
                    <td><code>suspend_callbacks_ended_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos, for the end of suspend callback processing.
Suspend is gated on phase completion.
Event is recorded in SUSPEND_EVENTS_NODE.</p>
</td>
        </tr>
        <tr id="SUSPEND_CALLBACK_PHASE_START_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=175">SUSPEND_CALLBACK_PHASE_START_AT</a></td>
                    <td><code>suspend_callbacks_started_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos, for the start of suspend callback processing.
Suspend is gated on phase completion.
Event is recorded in SUSPEND_EVENTS_NODE.</p>
</td>
        </tr>
        <tr id="SUSPEND_CUMULATIVE_DURATION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=84">SUSPEND_CUMULATIVE_DURATION</a></td>
                    <td><code>total_time_in_suspend_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The total cumulative duration of time spent in suspend since boot.</p>
</td>
        </tr>
        <tr id="SUSPEND_EVENTS_NODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=21">SUSPEND_EVENTS_NODE</a></td>
                    <td><code>suspend_events</code></td>
                    <td><code>String</code></td>
            <td><p>Label of an inspect node tallying suspend events.</p>
</td>
        </tr>
        <tr id="SUSPEND_FAILED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=73">SUSPEND_FAILED_AT</a></td>
                    <td><code>failed_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for resume, after an unsuccessful suspend.</p>
</td>
        </tr>
        <tr id="SUSPEND_FAIL_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=107">SUSPEND_FAIL_COUNT</a></td>
                    <td><code>fail_count</code></td>
                    <td><code>String</code></td>
            <td><p>The number of failed suspends.</p>
</td>
        </tr>
        <tr id="SUSPEND_LAST_DURATION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=91">SUSPEND_LAST_DURATION</a></td>
                    <td><code>last_time_in_suspend_operations</code></td>
                    <td><code>String</code></td>
            <td><p>The duration of time last spent in operations leading to suspend,
excluding the time actually spent suspended.</p>
<p>TODO: b/354239403 - make this string also end with <code>_ns</code> to be consistent
with the conventions above.</p>
</td>
        </tr>
        <tr id="SUSPEND_LAST_FAILED_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=99">SUSPEND_LAST_FAILED_ERROR</a></td>
                    <td><code>last_failed_error</code></td>
                    <td><code>String</code></td>
            <td><p>The error code related to the last suspend operation.</p>
</td>
        </tr>
        <tr id="SUSPEND_LAST_TIMESTAMP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=81">SUSPEND_LAST_TIMESTAMP</a></td>
                    <td><code>last_time_in_suspend_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The duration of time last spent in suspend.</p>
</td>
        </tr>
        <tr id="SUSPEND_LOCK_ACQUIRED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=57">SUSPEND_LOCK_ACQUIRED_AT</a></td>
                    <td><code>suspend_lock_acquired_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when suspend requests will be blocked because a
suspend lock is acquired. This event occurs right before a request to the
suspend HAL is made.</p>
</td>
        </tr>
        <tr id="SUSPEND_LOCK_DROPPED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=61">SUSPEND_LOCK_DROPPED_AT</a></td>
                    <td><code>suspend_lock_dropped_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a suspend lock is dropped. This event occurs
after a response from the suspend HAL is received and handled by SAG.</p>
</td>
        </tr>
        <tr id="SUSPEND_REQUESTED_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=94">SUSPEND_REQUESTED_STATE</a></td>
                    <td><code>requested_power_state</code></td>
                    <td><code>String</code></td>
            <td><p>The requested future system state.</p>
</td>
        </tr>
        <tr id="SUSPEND_RESUMED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=67">SUSPEND_RESUMED_AT</a></td>
                    <td><code>resumed_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for resume, after a successful suspend.</p>
</td>
        </tr>
        <tr id="SUSPEND_RESUME_REASON">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=70">SUSPEND_RESUME_REASON</a></td>
                    <td><code>resume_reason</code></td>
                    <td><code>String</code></td>
            <td><p>Resume reason after a successful suspend.</p>
</td>
        </tr>
        <tr id="SUSPEND_STATS_NODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=24">SUSPEND_STATS_NODE</a></td>
                    <td><code>suspend_stats</code></td>
                    <td><code>String</code></td>
            <td><p>Label of an inspect node keeping suspend statistics.</p>
</td>
        </tr>
        <tr id="SUSPEND_SUCCESS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=104">SUSPEND_SUCCESS_COUNT</a></td>
                    <td><code>success_count</code></td>
                    <td><code>String</code></td>
            <td><p>The number of successful suspends.</p>
</td>
        </tr>
        <tr id="WAKEUP_SOURCES_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=194">WAKEUP_SOURCES_NAME</a></td>
                    <td><code>wakeup_sources</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="WAKE_LEASES_NODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=115">WAKE_LEASES_NODE</a></td>
                    <td><code>wake_leases</code></td>
                    <td><code>String</code></td>
            <td><p>The current state of wake leases, as tracked by SAG.
The wake lease event history is tracked separately in SUSPEND_EVENTS_NODE.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_CREATED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=43">WAKE_LEASE_CREATED_AT</a></td>
                    <td><code>wake_lease_created_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a wake lease was created.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_DROPPED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=52">WAKE_LEASE_DROPPED_AT</a></td>
                    <td><code>wake_lease_dropped_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for a wake lease is dropped.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_CLIENT_TOKEN_KOID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=141">WAKE_LEASE_ITEM_CLIENT_TOKEN_KOID</a></td>
                    <td><code>wake_lease_client_token_koid</code></td>
                    <td><code>String</code></td>
            <td><p>The kernel object ID of the token vended to the client.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=159">WAKE_LEASE_ITEM_ERROR</a></td>
                    <td><code>error</code></td>
                    <td><code>String</code></td>
            <td><p>The error message. For example, if the underlying power broker lease failed
to be satisfied.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=121">WAKE_LEASE_ITEM_ID</a></td>
                    <td><code>wake_lease_id</code></td>
                    <td><code>String</code></td>
            <td><p>The ID of the wake lease, as tracked by SAG.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=118">WAKE_LEASE_ITEM_NAME</a></td>
                    <td><code>wake_lease_name</code></td>
                    <td><code>String</code></td>
            <td><p>The name of the wake lease as requested by the client.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_NODE_CREATED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=128">WAKE_LEASE_ITEM_NODE_CREATED_AT</a></td>
                    <td><code>wake_lease_created_at</code></td>
                    <td><code>String</code></td>
            <td><p>The time since boot when the wake lease was created in nanoseconds.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_REPLACES_LEASE_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=125">WAKE_LEASE_ITEM_REPLACES_LEASE_ID</a></td>
                    <td><code>replaces_lease_id</code></td>
                    <td><code>String</code></td>
            <td><p>The ID of the predecessor wake lease that this wake lease was exchanged for,
if provided via <code>AcquireWakeLease2</code>.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_STATUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=144">WAKE_LEASE_ITEM_STATUS</a></td>
                    <td><code>wake_lease_status</code></td>
                    <td><code>String</code></td>
            <td><p>The status of the wake lease.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_STATUS_AWAITING_SATISFACTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=148">WAKE_LEASE_ITEM_STATUS_AWAITING_SATISFACTION</a></td>
                    <td><code>pending</code></td>
                    <td><code>String</code></td>
            <td><p>Lease requested in power broker is awaiting satisfaction in the power
topology.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_STATUS_FAILED_SATISFACTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=155">WAKE_LEASE_ITEM_STATUS_FAILED_SATISFACTION</a></td>
                    <td><code>failed</code></td>
                    <td><code>String</code></td>
            <td><p>Lease requested in power broker failed to be satisfied.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_STATUS_SATISFIED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=152">WAKE_LEASE_ITEM_STATUS_SATISFIED</a></td>
                    <td><code>satisfied</code></td>
                    <td><code>String</code></td>
            <td><p>Lease requested in power broker is satisfied by the current state of the
power topology.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=131">WAKE_LEASE_ITEM_TYPE</a></td>
                    <td><code>wake_lease_type</code></td>
                    <td><code>String</code></td>
            <td><p>The type of wake lease.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_TYPE_APPLICATION_ACTIVITY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=138">WAKE_LEASE_ITEM_TYPE_APPLICATION_ACTIVITY</a></td>
                    <td><code>application_activity</code></td>
                    <td><code>String</code></td>
            <td><p>Lease that blocks the system from dropping below the Application Activity
'Active' state.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_ITEM_TYPE_WAKE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=134">WAKE_LEASE_ITEM_TYPE_WAKE</a></td>
                    <td><code>wake</code></td>
                    <td><code>String</code></td>
            <td><p>Lease that blocks suspension of the hardware platform.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_SAMPLE_ACTIVE_FRACTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=165">WAKE_LEASE_SAMPLE_ACTIVE_FRACTION</a></td>
                    <td><code>active_fraction</code></td>
                    <td><code>String</code></td>
            <td><p>Fraction of a wake lease sample interval during which the lease was active.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_SAMPLE_DURATION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=168">WAKE_LEASE_SAMPLE_DURATION</a></td>
                    <td><code>sample_duration_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Duration of a wake lease sample interval in nanoseconds.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_SAMPLE_END">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=162">WAKE_LEASE_SAMPLE_END</a></td>
                    <td><code>sample_end_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a wake lease sample interval ended.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_SATISFACTION_FAILED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=46">WAKE_LEASE_SATISFACTION_FAILED_AT</a></td>
                    <td><code>wake_lease_satisfaction_failed_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a wake lease failed to be satisfied by power broker.</p>
</td>
        </tr>
        <tr id="WAKE_LEASE_SATISFIED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=49">WAKE_LEASE_SATISFIED_AT</a></td>
                    <td><code>wake_lease_satisfied_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>Timestamp in nanos for when a wake lease is satisfaction with power broker.</p>
</td>
        </tr>
        <tr id="WAKE_REASONS_REPORTED_AT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=220">WAKE_REASONS_REPORTED_AT</a></td>
                    <td><code>wake_reason_reported_at_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The key for the timestamp when the wake reason was reported at.</p>
</td>
        </tr>
        <tr id="WAKE_REASONS_WAKE_VECTOR_PREFIX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=223">WAKE_REASONS_WAKE_VECTOR_PREFIX</a></td>
                    <td><code>wake_reason</code></td>
                    <td><code>String</code></td>
            <td><p>A key prefix for a wake reason.</p>
</td>
        </tr>
        <tr id="WAKE_REASON_REPORT_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=208">WAKE_REASON_REPORT_TIME</a></td>
                    <td><code>wake_reason_last_report_time_ns</code></td>
                    <td><code>String</code></td>
            <td><p>The boot timestamp in nanoseconds at which the wake reason report was
generated.</p>
</td>
        </tr>
        <tr id="WAKE_REASON_WAKE_SOURCES_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=212">WAKE_REASON_WAKE_SOURCES_COUNT</a></td>
                    <td><code>wake_reason_last_wake_sources_count</code></td>
                    <td><code>String</code></td>
            <td><p>The last reported number of potential wake sources for the last successful
wake.</p>
</td>
        </tr>
        <tr id="WAKE_REASON_WAKE_SOURCES_UNREPORTED_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.observability/constants.fidl;l=216">WAKE_REASON_WAKE_SOURCES_UNREPORTED_COUNT</a></td>
                    <td><code>wake_reason_last_wake_sources_unreported_count</code></td>
                    <td><code>String</code></td>
            <td><p>The last number of UNreported potential wake sources for the last successful
wake.</p>
</td>
        </tr>
</table>
