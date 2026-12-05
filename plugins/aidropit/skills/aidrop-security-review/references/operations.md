# Guide: operations

Choose an action with lasting effects. Work through it as if it ran twice, at the same moment as another, in the wrong order, and only halfway.

**Business rules**
- Which source decides the price, quantity, balance, usage or plan? Values from a user's browser should not settle them.
- Can a step be skipped, repeated or applied after it was cancelled? If something was approved, can its important details change afterwards?
- Do rounding, units, currencies, refunds and negative amounts follow the intended rules across the whole process?

**Simultaneous and repeated work**
- Can two requests pass the same check before either saves its change? When there are several copies of a service, a lock inside one of them does not protect the others.
- Does a retry have the same effect as one request? Is the action's identity saved together with its result, so that a restart cannot repeat it? Can that identity be reused with different details?
- Can a saved change and the message announcing it get out of step? Could a message be marked as done before its work is safely stored?
- If an outside service times out, does the code treat the result as unknown and find out, rather than assume success or failure?
- Are permissions, cancellations and account status checked again when delayed work starts?

**Limits and failure**
- What can one person make expensive? Consider memory, processing, storage, messages, paid services and work that starts more work.
- Are limits shared across all servers and routes, and applied before the cost is incurred? Can one customer use up the capacity that others need?
- Do waits, retries and queues have limits? After a cancellation, does the work really stop and release what it was using?
- Could small inputs cause slow searches, pattern matching, recursion or large responses?
- If a check fails or a dependency is down, does the protected action stay blocked? Can one bad item stop all the work behind it?

**Records**
- Do important actions record who did what, to which item, and with what result, without recording secrets? Can the person being recorded change or remove the entry?
- If safety depends on noticing a failure, does someone actually receive the alert?

**Before reporting:** look for database constraints, conditional updates and transactions, and make sure that they cover the whole race. Not every action needs a limit. Explain what abuse would cost or whom it would stop.
