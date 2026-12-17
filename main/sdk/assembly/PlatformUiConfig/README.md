# PlatformUiConfig

Platform configuration options for the UI area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="with_synthetic_device_support">
            <td><code>with_synthetic_device_support</code></td>
            <td><code>bool</code></td>
            <td>Set with_synthetic_device_support true to include input-helper to ui.</td>
            <td></td>
        </tr>
        <tr id="visual_debugging_level">
            <td><code>visual_debugging_level</code></td>
            <td><code><a class='link' href="../VisualDebuggingLevel">VisualDebuggingLevel</code></td>
            <td>Set visual_debugging_level to enable visual debugging features.
See "Config for Fuchsia Visual Debugging": go/config-fuchsia-visual-debugging</td>
            <td></td>
        </tr>
        <tr id="viewing_distance">
            <td><code>viewing_distance</code></td>
            <td><code><a class='link' href="../ViewingDistance">ViewingDistance</code></td>
            <td>The expected viewing distance for the display.</td>
            <td></td>
        </tr>
        <tr id="use_separate_input_thread">
            <td><code>use_separate_input_thread</code></td>
            <td><code>bool</code></td>
            <td>Only use a dedicated input loop/dispatcher/thread if configured to do so.
Otherwise, use the same dispatcher for rendering and input.</td>
            <td></td>
        </tr>
        <tr id="use_flatland2_uberstruct_schema">
            <td><code>use_flatland2_uberstruct_schema</code></td>
            <td><code>bool</code></td>
            <td>Scenic *always* uses the Flatland2 uberstruct schema.
This field is ignored. Delete ASAP.</td>
            <td></td>
        </tr>
        <tr id="supported_input_devices">
            <td><code>supported_input_devices</code></td>
            <td><code>vector</code></td>
            <td>The relevant input device bindings from which to install appropriate
input handlers. Default to an empty set.</td>
            <td></td>
        </tr>
        <tr id="sensor_config">
            <td><code>sensor_config</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>The sensor config to provide to the input pipeline.</td>
            <td></td>
        </tr>
        <tr id="scenic_frame_counter_overlay">
            <td><code>scenic_frame_counter_overlay</code></td>
            <td><code>bool</code></td>
            <td>Enables a frame counter overlay in Scenic.</td>
            <td></td>
        </tr>
        <tr id="renderer">
            <td><code>renderer</code></td>
            <td><code><a class='link' href="../RendererType">RendererType</code></td>
            <td>The renderer Scenic should use.</td>
            <td></td>
        </tr>
        <tr id="prefetch">
            <td><code>prefetch</code></td>
            <td><code>bool</code></td>
            <td>Whether to prefetch binary VMOs.</td>
            <td></td>
        </tr>
        <tr id="pointer_auto_focus">
            <td><code>pointer_auto_focus</code></td>
            <td><code>bool</code></td>
            <td>Scenic shifts focus from view to view as the user interacts with the UI.
Set to false for Smart displays, as they use a different programmatic focus change scheme.</td>
            <td></td>
        </tr>
        <tr id="image_import">
            <td><code>image_import</code></td>
            <td><code><a class='link' href="../ImageImportConfig">ImageImportConfig</code></td>
            <td>Configuration for Scenic client image import worker pool and scheduling policy.</td>
            <td></td>
        </tr>
        <tr id="frame_scheduler_min_predicted_frame_duration_in_us">
            <td><code>frame_scheduler_min_predicted_frame_duration_in_us</code></td>
            <td><code>uint64</code></td>
            <td>The minimum frame duration for frame scheduler.</td>
            <td></td>
        </tr>
        <tr id="frame_prediction_margin_in_us">
            <td><code>frame_prediction_margin_in_us</code></td>
            <td><code>uint64</code></td>
            <td>Safety margin added to prediction time to reduce impact of noise and misprediction.
Unfortunately this means minimum possible latency is increased by the same amount.</td>
            <td></td>
        </tr>
        <tr id="enabled">
            <td><code>enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether UI should be enabled on the product.</td>
            <td></td>
        </tr>
        <tr id="enable_multi_display">
            <td><code>enable_multi_display</code></td>
            <td><code>bool</code></td>
            <td>Enables multi-display discovery, composition, and DisplayRegistry in Scenic and
multi-display mode in foldable display drivers.</td>
            <td></td>
        </tr>
        <tr id="enable_merge_touch_events">
            <td><code>enable_merge_touch_events</code></td>
            <td><code>bool</code></td>
            <td>Enables merging move only touch events in the input pipeline.</td>
            <td></td>
        </tr>
        <tr id="enable_dso">
            <td><code>enable_dso</code></td>
            <td><code>bool</code></td>
            <td>Enables cohosting a subset of ui components in dso_runner, currently scene_manager and
scenic
(https://fxbug.dev/403545512)</td>
            <td></td>
        </tr>
        <tr id="display_rotation">
            <td><code>display_rotation</code></td>
            <td><code>uint64</code></td>
            <td>The rotation of the display, counter-clockwise, in 90-degree increments.</td>
            <td></td>
        </tr>
        <tr id="display_pixel_density">
            <td><code>display_pixel_density</code></td>
            <td><code>string</code></td>
            <td>The density of the display, in pixels per mm.</td>
            <td></td>
        </tr>
        <tr id="display_mode">
            <td><code>display_mode</code></td>
            <td><code><a class='link' href="../DisplayModeConfig">DisplayModeConfig</code></td>
            <td>The constraints on the display mode</td>
            <td></td>
        </tr>
        <tr id="display_composition_enable_heuristics">
            <td><code>display_composition_enable_heuristics</code></td>
            <td><code>bool</code></td>
            <td>Enables direct-to-display check config heuristics in Scenic.</td>
            <td></td>
        </tr>
        <tr id="display_composition">
            <td><code>display_composition</code></td>
            <td><code>bool</code></td>
            <td>Scenic attempts to delegate composition of client images to the display controller, with
GPU/Vulkan composition as the fallback. If false, GPU/Vulkan composition is always used.</td>
            <td></td>
        </tr>
        <tr id="brightness_manager">
            <td><code>brightness_manager</code></td>
            <td><code><a class='link' href="../BrightnessManager">BrightnessManager</code></td>
            <td>Whether to include brightness manager, and the relevant configs.</td>
            <td></td>
        </tr>
        <tr id="attach_a11y_view">
            <td><code>attach_a11y_view</code></td>
            <td><code>bool</code></td>
            <td>Attaches a11y view in SceneManager</td>
            <td></td>
        </tr>
</table>
