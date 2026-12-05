# Guide: access

Pick several important actions. For each one, imagine four callers: someone signed out, an ordinary user, a user from another customer, and a user whose access was just removed. Follow each of them through the code.

**Permission**
- Does the server decide before it reads or changes anything, on every route to the action? Check bulk operations, exports, older API versions and background jobs. Hiding a button protects nothing.
- Does the decision cover this particular record, and not just this type of record? Swap in another customer's ID, including IDs nested inside a request.
- Can a caller set fields meant for the system, such as role, owner, price, plan or status?
- When one record is linked to another, or moved, is the caller allowed to use both?
- Can anyone give out more access than the rules let them give? Follow invitations, role changes and "act as this user" features.
- If access is removed, when do open sessions, saved links, queued work and cached decisions stop working?

**Signing in**
- Can a failed, missing or unfinished sign-in still end up as a valid identity? Check optional sign-in and fallback code.
- Are passwords stored with a slow, salted password hash that is still considered sound? Are attempts limited in a way that does not let strangers lock people out?
- Are recovery links and one-time codes hard to guess, short-lived, usable once, and tied to one account and one purpose?
- If a second factor is required, can recovery, an older route or a settings change avoid it?
- For signed tokens, does the code verify the signature, expiry, issuer and audience, and make sure that the token was made for this use? Reading a token's contents proves nothing.
- When another provider signs users in, is the reply tied to the browser that began the process, and are return addresses restricted? A matching email address alone should not join two accounts.

**Before reporting:** look for protection in shared middleware, query filters and database rules. Confirm that it runs for this route. Some access is meant to be public, so check the product's rules.
