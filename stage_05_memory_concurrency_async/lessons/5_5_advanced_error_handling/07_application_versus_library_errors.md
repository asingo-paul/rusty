# Application versus library errors

A **library** doesn't know what its caller will do, so it should return specific error types the caller can match on. `thiserror` helps here.

An **application** mostly needs to report the problem clearly, so one general type with context is convenient. `anyhow` helps here.

A backend often uses both: precise errors inside, translated to an HTTP response at the edge. This is a guideline, not a rule.
