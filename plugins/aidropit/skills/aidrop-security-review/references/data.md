# Guide: data

Choose one secret and one kind of private record. Follow each from the moment it appears until every copy is gone.

**Secrets**
- Can credentials reach source code, browser bundles, build output, addresses, logs, error reports, monitoring tools or AI prompts?
- Can each part of the system read only the secrets it needs? Can a secret be replaced, and does the old one then stop working?
- If a required secret is missing, does the feature stop? Look for empty values, shared defaults and test credentials used as a fallback.
- A secret removed in a later commit may still be in the history. Say whether you looked at the history. Suggest replacing an exposed credential, because deleting the line does not withdraw it.

**Encryption and random values**
- Does each method fit its job? Hiding data, detecting changes, storing passwords and creating tokens are separate jobs.
- Is the code using well-known libraries as intended? Check key handling, values that must never repeat, secure random sources, and whether protected data is verified before use.

**Private data**
- Do responses, exports, counts and errors contain only what this person may see? Check nested objects and fields that the interface hides.
- Are files, backups, temporary copies and search indexes protected like the original?
- Which outside companies receive the data? Does that include analytics, support tools and AI providers, and does it fit the product's stated rules?
- When data is deleted or expires, what happens to its copies?

**Caches**
- Does the cache key include everything that changes the answer, such as the user, customer, role and language?
- Is access checked when a cached answer is returned? Can one visitor store a harmful or private answer that another visitor receives?

**Before reporting:** decide whether the value is really secret. Public keys, sample values and identifiers often are not. Encrypted storage does not help if the wrong person can ask the application for the decrypted data.
