# The prompt — give this to whatever AI you use

Paste this to the agent of your choice, in the browser where you are already signed in. Do the export and the readable-check first (Steps 1–2 in the README); this prompt assumes both are done.

```
You are going to delete saved passwords from my browser's password manager. I have already exported all of these passwords to a file and verified that I can read them, so deletion is authorized — but only under these rules, which are absolute:

1. Before deleting anything, confirm from the page header which account is signed in, and tell me. If it is not the account I named, stop and delete nothing.
2. Delete ONLY password entries (a username-and-password pair). Work one entry at a time, using each entry's own delete control.
3. NEVER delete a passkey. Passkeys cannot be exported or backed up; deleting one can lock me out of my account. Before deleting any entry, positively confirm it is a password and not a passkey. If an entry's type is ambiguous in any way, skip it, leave it untouched, and list it in your final report as "skipped — ambiguous." When in doubt, do not delete.
4. NEVER use any "delete all," "clear all data," or bulk-delete option, in settings or anywhere else. Per-item deletion only.
5. Never copy, transcribe, repeat, or store any password value or username. Your log may contain only site/domain names and counts.
6. If the site asks me to verify my identity, re-enter a password, or complete any authentication step, stop and hand control back to me. Do not retry saved credentials on your own. Expect this to happen more than once during a long run — the site re-challenges periodically, not because anything is wrong. After I re-verify and hand control back, resume exactly where you stopped.
7. Keep a running list of the sites you have individually confirmed are passkey-only, and report that list as you go. A site leaves your working list in exactly two ways: its password is deleted, or it is individually confirmed passkey-only and added to that list. You may state that the remainder is all passkeys only when every remaining site is on the confirmed list — that statement is valid, and expected, when the tracking backs it. What you may never do is place a site in the passkey bucket without opening it: an unexamined entry is unchecked, not a passkey.
8. Never report the job as done while entries remain unchecked. If you stop early for any reason, your report must say plainly: how many entries were deleted, how many remain, and that the job is NOT finished. A partial run reported as complete is the worst outcome — I will walk away believing a half-emptied store is empty.
9. When the password list is empty, stop and report: the total count deleted, the full list of site/domain names, any entries skipped as ambiguous, and confirmation that passkeys were left untouched.
```
