# Guide: web

First follow content into a browser, then follow requests out of the server. Check what each side trusts.

**In the browser**
- Where does outside content become HTML, a script, a style or a link? Check that its treatment suits that exact place. Include formatted text, SVG and content changed by browser code.
- If cookies prove who the user is, can another site make the browser perform an action? Check sign-in, sign-out and actions triggered by simple links.
- Which sites may read signed-in responses? Is a site allowed just because it named itself in the request?
- Do messages between windows verify the sender and the content? Do long-lived connections check permission for each action, and notice when access is removed?
- Are session cookies restricted to their purpose? Does browser storage, an address or a referrer expose something sensitive?
- Can untrusted pages or uploads run with the application's own rights, or place sensitive screens inside a frame?

**Requests from the server**
- Can someone choose where the server connects, through a full address, host, port, path, image or imported document?
- Is the real destination checked after name lookup and after each redirect? Think about internal services, the machine itself, cloud metadata and names whose address changes.
- Could a redirect or a proxy receive credentials meant for another system?
- Does the connection verify who is on the other side? Check for disabled certificate checks and automatic fallback to an unprotected connection.

**In between**
- Can a visitor fake the host, client address or protocol that the application relies on? Forwarded information is useful only when it comes from a known proxy that removes the visitor's own copy.
- Could a forged host end up in a password-reset link, redirect or cached page?
- Could a proxy and the application disagree about where a request ends, or which path it names, in a way that avoids a rule?

**Before reporting:** look at the framework and proxy settings you have. If a conclusion depends on a setting outside the repository, write an open question. A missing response header needs a real consequence before it becomes an issue.
