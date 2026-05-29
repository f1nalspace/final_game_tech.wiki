### Table of Contents

- [Query the current date and time](#section_category_timings_datetime_query)
- [Extract the date and time components](#section_category_timings_datetime_format)
- [Create a date and time](#section_category_timings_datetime_create)
- [Notes](#section_category_timings_datetime_notes)

FPL provides a couple of functions for querying and constructing calendar date and time values.

A date time is stored in the [fplDateTime](fplDateTime-Struct-Reference) structure, which holds the Unix epoch (seconds since 1970-01-01), additional milliseconds and the UTC offset in minutes.

> **Note:** Pre-1970 dates are not supported. The epoch field is unsigned and
> 
> [fplDateTimeCreate()](Timing-functions#ga19fc45fb6928f176a23341e51bc0f20f)
> rejects any year below 1970.
> 
> For pure delta/profiling measurements, use the functions described in
> 
> [Time Measurement &amp; Profiling](Time-Measurement-Profiling)
> instead.

# <a name="section_category_timings_datetime_query"></a> Query the current date and time

You can query the current date and time by calling [fplDateTimeQuery()](Timing-functions#ga3494fd08a05bf7703e86947f75c9d14f) and passing a [fplDateTimeType](Timing-functions#gafa14df57b3b3f4048874c78b7ccafff1) value.

Pass [fplDateTimeType_UTC](Timing-functions#ggafa14df57b3b3f4048874c78b7ccafff1a2335c413ae0422f1ef3cf26bc036a533) to get the time in UTC (+0) or [fplDateTimeType_Local](Timing-functions#ggafa14df57b3b3f4048874c78b7ccafff1a015d69e3e48a5d65a10c1d8339563bef) to get the local time including the current UTC offset.

```c
// Query the current local date time
 now = ();

// Query the current UTC date time
 utcNow = ();
```

The returned [fplDateTime](fplDateTime-Struct-Reference) is not directly human readable - it stores the epoch, milliseconds and UTC offset only.

To get the individual date and time components, use [fplFormatDateTime()](Timing-functions#gad8fbbda17eb19651b3235af11158f04a) (see [Extract the date and time components](#section_category_timings_datetime_format)).

# <a name="section_category_timings_datetime_format"></a> Extract the date and time components

To break a [fplDateTime](fplDateTime-Struct-Reference) into its individual fields (year, month, day, hour, etc.), call [fplFormatDateTime()](Timing-functions#gad8fbbda17eb19651b3235af11158f04a) .

It returns a [fplDateTimeResult](fplDateTimeResult-Struct-Reference), which contains the year, month, day, hour, minute, second and millisecond.

The [fplDateTimeType](Timing-functions#gafa14df57b3b3f4048874c78b7ccafff1) argument controls whether the components are computed in UTC or local time.

```c
 now = ();

// Compute the individual components in local time
 fields = (now, );

("%04d-%02d-%02d %02d:%02d:%02d.%03d\n",
    fields., fields., fields.,
    fields., fields., fields., fields.);
```

# <a name="section_category_timings_datetime_create"></a> Create a date and time

You can construct a [fplDateTime](fplDateTime-Struct-Reference) from individual components by calling [fplDateTimeCreate()](Timing-functions#ga19fc45fb6928f176a23341e51bc0f20f) .

It takes the year, month, day, hour, minute, second, millisecond and the UTC offset in minutes.

The result is returned as a [fplDateTimeCreationResult](fplDateTimeCreationResult-Struct-Reference). Always check the success field before using the resulting date time.

If the creation fails, the errors field contains a combination of [fplDateTimeErrors](Timing-functions#gac4fcb2442ccecf56701ce972c62c5ab7) flags describing which component was invalid.

```c
// Create the date time 2026-05-16 13:45:00.000 in UTC (+0)
 result = (2026, 5, 16, 13, 45, 0, 0, 0);
if (result.) {
     dateTime = result.;
    // Do something with the date time
} else {
    if (result. & ) {
        // The year was out of range (expected 1970 or higher)
    }
}
```

> **Note:** If invalid arguments are passed, an empty date time is returned and
> 
> success
> is set to false.

# <a name="section_category_timings_datetime_notes"></a> Notes

- The [fplDateTime](fplDateTime-Struct-Reference) structure is the canonical storage format - convert it with [fplFormatDateTime()](Timing-functions#gad8fbbda17eb19651b3235af11158f04a) only when you need the individual fields.
- The utcOffset field is zero when the date time is UTC or +0, otherwise it holds the offset in minutes used to convert back into UTC.
- [fplDateTimeQuery()](Timing-functions#ga3494fd08a05bf7703e86947f75c9d14f) and [fplFormatDateTime()](Timing-functions#gad8fbbda17eb19651b3235af11158f04a) are platform functions, while [fplDateTimeCreate()](Timing-functions#ga19fc45fb6928f176a23341e51bc0f20f) is a common function available on all platforms.
