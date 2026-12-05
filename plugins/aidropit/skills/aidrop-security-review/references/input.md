# Guide: input

Choose a value that an outsider controls and follow it to the place where something interprets it. Do the same for values that are stored first and used later.

**Meaning**
- What does the final consumer receive after decoding, conversion and cleanup? Could a check and its consumer read the same value differently?
- What happens with missing, empty, repeated, negative, enormous or unexpected values? Do combinations of values make sense together, as well as one by one?
- Are size limits applied before the expensive work? Include unpacked archives, deep nesting, long lists and large images.

**Places where data can become instructions**
- **Databases and search:** are values passed separately from the query? Column names, sort orders and operators need a fixed set of choices. Separating values from the query does not add a missing ownership rule.
- **Programs:** can a value choose the program, add an option, or be interpreted by a shell? Quoting does not stop a value from being read as an option.
- **Templates, expressions and dynamic loading:** can a value become code rather than content?
- **Object loading and document parsing:** can the format create arbitrary objects, run code, or fetch files and addresses?
- **Object merging:** can input change shared object behaviour, or overwrite fields that the program relies on?
- **Generated output:** can a value add a header, log entry, spreadsheet formula or configuration line?

**Files**
- Can a path, archive entry or link reach outside the intended folder? Can the target be swapped between the check and its use?
- Does the server judge an upload by its content as well as its name? Are uploads kept away from places that could run them?
- Are uploads and downloads allowed only for the right people?

**Incoming messages**
- For a webhook, is the signature checked over the exact bytes received, before anything happens? Can an old message be sent again, or be applied to the wrong customer?
- A genuine sender can still send invalid data. Are its contents checked too?

**Native code:** if memory is managed by hand, check sizes, bounds, object lifetimes and number conversions.

**Before reporting:** find the actual interpreter and the safeguard nearest to it. Safe defaults in a framework count if the code has not turned them off. A filter for a few known bad strings is usually weak protection, but you still need to show a working path.
