### Table of Contents

- [High precision measurement](#section_category_timings_measurement_highprecision)
- [Low precision measurement](#section_category_timings_measurement_lowprecision)
- [Timeout values](#section_category_timings_measurement_timeouts)
- [Notes](#section_category_timings_measurement_notes)

FPL provides a couple of functions for measuring elapsed time, used for profiling, delta time calculations and timeouts.

> **Note:** These functions are meant for delta measurements only. They are not tied to a calendar date and the starting point is undefined (OS start, system start, etc.).
> 
> To query the current calendar date and time, see
> 
> [Query Date &amp; Time](Query-Date-Time)
> instead.

# <a name="section_category_timings_measurement_highprecision"></a> High precision measurement

For the most precise time measurement, use [fplTimestampQuery()](Timing-functions#ga64870823edd4254e619653c8873b43fe) to capture a [fplTimestamp](fplTimestamp-Union-Reference).

A [fplTimestamp](fplTimestamp-Union-Reference) is an opaque value - it only has meaning when compared against another timestamp.

To get the elapsed time between two timestamps, call [fplTimestampElapsed()](Timing-functions#ga9964f0320cfe60f005ce3bc1b82e3f3b) . It returns the delta in seconds as [fplSeconds](Timing-functions#ga76067a9f854de0457f170d60004253ce) (a 64-bit double).

```c
// Capture the starting timestamp
 start = ();

// ... do some work ...

// Capture the finishing timestamp and compute the delta
 finish = ();
 elapsed = (start, finish);

("Work took %f seconds\n", elapsed);
```

This is the recommended way to compute frame delta times in a game loop:

```c
 last = ();
while (running) {
     now = ();
     deltaTime = (last, now);
    last = now;

    // Update the game using deltaTime
}
```

# <a name="section_category_timings_measurement_lowprecision"></a> Low precision measurement

For simple, less precise measurements you can use [fplMillisecondsQuery()](Timing-functions#gaed9c083aa1a30ae63c557e076e978a28) .

It returns the current system clock in milliseconds as [fplMilliseconds](Timing-functions#ga453566dc2f642c873aaadd393e965cb6) (a 64-bit unsigned integer), counted from some fixed but undefined starting point.

```c
 start = ();

// ... do some work ...

 elapsed = () - start;
("Work took %llu milliseconds\n", elapsed);
```

# <a name="section_category_timings_measurement_timeouts"></a> Timeout values

A number of FPL functions (mutexes, signals, semaphores, etc.) accept a timeout argument expressed as a [fplTimeoutValue](Timing-functions#gad91f3d82ba0b84047164730bb7ae7ebd).

This is a timeout in milliseconds. To wait indefinitely, pass the [FPL_TIMEOUT_INFINITE](Timing-functions#gaf236050575a2727d21fbf32e37329c90) constant.

```c
// Wait at most 500 milliseconds
 timeout = 500;

// Wait forever
 infinite = ;
```

# <a name="section_category_timings_measurement_notes"></a> Notes

- Use [fplTimestampQuery()](Timing-functions#ga64870823edd4254e619653c8873b43fe) / [fplTimestampElapsed()](Timing-functions#ga9964f0320cfe60f005ce3bc1b82e3f3b) when precision matters (profiling, frame delta time).
- Use [fplMillisecondsQuery()](Timing-functions#gaed9c083aa1a30ae63c557e076e978a28) for simple, coarse measurements where high precision is not required.
- A [fplTimestamp](fplTimestamp-Union-Reference) value is platform-dependent and must never be interpreted directly - only compare it with [fplTimestampElapsed()](Timing-functions#ga9964f0320cfe60f005ce3bc1b82e3f3b) .
- The starting point of both clocks is undefined, so only the difference between two queries is meaningful.
