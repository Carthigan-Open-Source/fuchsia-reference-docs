[TOC]

# fuchsia.intl.merge








## **TABLES**

### Data {#Data}


*Defined in [fuchsia.intl.merge/merge.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/lib/intl/intl_property_provider_impl/merge.fidl#13)*

<p>Raw inputs for producing a <code>fuchsia.intl.Profile</code>. This is only used
internally in <code>IntlPropertyProviderImpl</code>, for keeping track of incoming
settings before assembling a <code>fuchsia.intl.Profile</code>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>language_tags</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#LocaleId'>LocaleId</a>&gt;[10]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>time_zone_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#TimeZoneId'>TimeZoneId</a>&gt;[10]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>calendar_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#CalendarId'>CalendarId</a>&gt;[10]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code>temperature_unit</code></td>
            <td>
                <code><a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#TemperatureUnit'>TemperatureUnit</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>hour_cycle</code></td>
            <td>
                <code><a class='link' href='../fuchsia.settings/'>fuchsia.settings</a>/<a class='link' href='../fuchsia.settings/#HourCycle'>HourCycle</a></code>
            </td>
            <td></td>
        </tr></table>











