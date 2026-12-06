# Sign In to the User's Own Accounts

## Check the registry before any submission

- Read your sign-in registry (a file you maintain with one entry per account: the sign-in method for that account, its recovery path, and the date it was last verified) before signing in to any account that belongs to the user rather than to the assistant.

- Follow the method recorded for that exact account, not just for that site, because one site can hold several of the user's accounts with different methods.

- Treat an account with no registry entry as unknown. Establish which account the task targets and which method it uses before submitting anything, and add the entry once the method is verified.

## Confirm the target account before using a saved login

- Name the exact account the sign-in page is asking for and match it against the account the saved credential belongs to before any fill or submission.

- Never assume a saved entry for a site belongs to the account in front of you. A single vault entry for a domain can belong to a different account, and submitting it counts as a wrong password attempt against the target account.

- Prefer a route that does not need the mismatched credential, such as a signed in browser session, an emailed sign-in code, or Google sign-in with the correct account selected.

- Hand the step to the user through browser takeover when the only working route needs a credential the vault does not hold for that exact account.

## Handle a rejection without retrying

- Stop after one rejection. Never retry a rejected password, and never try the same saved value under a different account to see if it fits.

- Mark the rejected credential stale in the registry the same session, with the date and the account it was submitted against.

- Switch to the recovery path recorded in the registry for that account, such as an emailed code, and record the precise blocker when no recorded path works.

- Update the registry entry with the verified date after any successful sign-in, password change, or re-save for that account.

## Alternatives for better results

- Use an official connector or API session for the service when one is already connected, so no password sign-in is needed at all.

- Ask the user to save the missing account login through one secure vault card before the sign-in is urgent, rather than improvising during a live task.
