# Guide: delivery

Follow the code from its source to the running service, and note who can influence each step.

**Dependencies**
- Find the exact versions in lock files. Include tools used only during a build, because they can affect what ships.
- Check exact versions in a current public advisory source, and note the source and date. Your own memory is not a current source. If you could not look them up, write "known vulnerabilities not checked".
- Is the vulnerable part used, and can an attacker reach it? An advisory alone does not prove that the application is affected.
- Could a package come from the wrong registry, be replaced under the same name, or run an unexpected installation script? Are downloaded programs verified?

**Build and release**
- Can less trusted code, such as an outside contribution, reach release credentials, deployment rights or a cache that releases use?
- Does the release use the code that was reviewed? Look for moving tags, steps outside review, and files replaced between build and release.
- Could secrets end up in build logs, image layers or published files?

**Running environment**
- Combine defaults, files and environment settings to find out what is used. Are debug tools, administration pages or internal ports exposed?
- If a security setting is missing or misspelled, does the feature stop, or does it run unprotected?
- Does the service have more power than it needs? Check its user, database account, cloud rights, mounted folders, container controls and network access. A container is not a complete barrier by default.

**Data changes and recovery**
- Do migrations change only the intended rows and access rights? What happens if one stops halfway or runs again?
- Is there a believable way back from a destructive change? Restoring code does not restore deleted data, and restoring data can bring back access that was removed.

**Before reporting:** files describe an intended environment, not necessarily the live one. Say which you examined. Do not scan or contact the live service to fill a gap.
