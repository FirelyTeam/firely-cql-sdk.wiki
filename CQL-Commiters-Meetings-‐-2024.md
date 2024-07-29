## Notes
(most recent notes at the top)

************************************************************************

**Date:** 2024‐03‐28

**Attendees:** [Paul](https://github.com/baseTwo), [Evan](https://github.com/EvanMachusak), [Ewout](https://github.com/ewoutkramer)

**Notes:**

Need for regular meetings - must be short. 8am EST suitable. Every 2 weeks.

Ideas on library loader, file watcher. Some work done to load libraries in LibrarySet in develop-2.0 branch

Cql to Elm - Aspects - Converter and solving a library

Library resolution by versioning when 4.0.001 = 4.0.1 (need to split by dot and remove leading zeroes) 

Cql to Elm should always emit the result types
Shouldnt have to do type and overload resolution 
Respect signature if it is in the elm file

cql to elm pick same overload

deprecate the ExpressionBuilder.Lambda from the public api. The delegate visitor mutates the expressions and sometimes the delegates produces different outcomes. Also impossible to debug.