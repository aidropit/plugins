# Guide: agents

Assume that the model will sometimes follow hostile text. Then find out what the rest of the system would let happen.

**Influence and authority**
- What can outsiders place in front of the model? Include web pages, documents, messages, search results, tool descriptions, tool results and saved memory.
- Do ordinary program checks decide which user, tool, target and values are allowed? Instructions in a prompt cannot enforce permissions.
- Is model output checked like any other outside input before it reaches a page, query, command, file or address?
- If a person must approve an action, do they see its real details, and is exactly that action carried out? Can old or changed approvals be reused?
- Do resumed or scheduled tasks check whether access is still valid?

**Information**
- Is private content limited to what this user may see before it reaches the model? Asking the model to hide it afterwards is too late.
- Can memory, search or shared conversations mix different customers' data?
- Could data leave through a tool call, link, automatically loaded image or an outside service?

**Running supplied code**
- When the product runs generated code, plugins or customer code, is that code kept apart from secrets, other customers, the host and unneeded networks?
- Can it reach its supervisor through a shared folder, socket or service? Does every process it started end with the task?
- Are time, memory, processes, storage and output all limited?

**Cost**
- Can repeated steps, tool calls or agents that start other agents run without a limit?
- Is the total budget reserved before the work begins, even when tasks run at the same time? Are unfinished tasks and retries counted?

**Before reporting:** strange model text alone is not a security issue. Show which permission, data, action or cost it could affect.
