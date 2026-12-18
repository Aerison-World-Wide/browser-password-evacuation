# Get your passwords out of the browser — the explainer

*From Paul Aerison's session, December 17, 2026. Written after he took over a stranger's Facebook account by accident through a recycled phone number, and then evacuated his own browser password stores the same evening.*

The problem: your passwords are sitting inside individual browser identities — this Chrome profile, that Google account, an Edge here, a Firefox there. Each store is one signed-in session away from a full plaintext export, and the recovery flows guarding those accounts can be weaker than the passwords themselves. For anyone holding hundreds of passwords, there is only one way through this: get them out of the browsers and into a real password vault — 1Password or any equivalent — one that is cross-device and cross-browser, so the vault is the single home and the browsers hold nothing.

## The steps

**Step 1 — Export your passwords.** From each browser and each browser identity, export the saved passwords to a file. Keep the exports separated and labeled by source; you will want to know which store each password came from later.

**Step 2 — Verify you can read all the passwords.** Open the export and confirm the passwords are actually there and actually readable. This step is critically important and it is the one people skip: an export you cannot read is not a backup, and everything after this step destroys the originals. If an export comes out empty, garbled, or locked, stop — fix that first.

**Step 3 — Log in and let the AI delete them.** Sign in to the password manager for that browser identity and delete the passwords **one entry at a time**. If you have more than a few dozen, hand this to an AI agent — it iterates the list far faster than you can, and it can be told to log only site names and counts, never the password values. A few at a time, do it yourself; hundreds, delegate it.

**Do not use "Delete all."** The bulk delete in Google Password Manager takes your **passkeys** with it — and a passkey cannot be exported or backed up to a file; it lives only in the platform it was registered to. Delete all and you may lock yourself out of your own accounts, at least for a while. Per-item deletion is slower and it is the only version that leaves the passkeys standing. When an agent does the deleting, the rule is absolute: every entry positively confirmed to be a password before it is deleted; anything that is a passkey, or anything ambiguous, gets skipped and reported.

## The prompt — give this to whatever AI you use

You do not need any particular AI for step 3. Paste this to the agent of your choice, in the browser where you are already signed in:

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

Two field notes from the first live run of this prompt (December 17, 2026 — one account, 89 sites, completed same evening: 116 password entries deleted across 80 sites, 10 passkeys across 9 sites left standing, zero skipped as ambiguous): the site re-challenged the owner's identity roughly every 10 minutes of deletions, so budget for several short pauses where the human re-verifies and hands control back — the run still finishes unattended between them. And the agent stalled at xcelenergy.com — an ordinary password entry that had never been individually confirmed as a passkey — apparently sweeping it into the passkey bucket unexamined; the owner caught it from a screenshot. (The agent's passkey tracking itself was sound: it correctly predicted the five passkey-only sites that would remain at the end.) Rules 7 and 8 exist because of that stall.

## Step 4 — Replace the passkeys too

The passkeys the deletion leaves standing are still held by the browser identity — the same session-possession problem as the passwords, one layer down. The evacuation is not complete until they move as well. Modern password managers (1Password and equivalents) can hold passkeys themselves, outside the browser's control, and sync them across your devices. So, at each site where a passkey remains in the browser store:

1. Sign in and register a **new** passkey at the site, choosing your password manager as where it is stored.
2. Sign out and sign back in **with the new passkey** to prove it works.
3. Only then delete the old, browser-held passkey.

Same discipline as the passwords: the replacement is verified working before the original is destroyed, one site at a time, never in bulk. When this step is done, the browser identity holds nothing — no passwords, no passkeys — and a hijacked session has nothing left to export.

## Why this order

Export before delete, readable before destroyed, passkeys never touched. The browser was never a vault — it was a convenience cache that quietly became the vault. Moving the passwords into a system built for the job, and emptying the caches, is the whole fix.

---

## About this repository

This repository packages the explainer and the agent prompt as a worked exemplar: what the human does (export, verify readable, re-verify when challenged, replace passkeys) and what the AI agent does (per-item deletion under the nine rules, site names and counts only in its log).

- `PROMPT.md` — the standalone, copy-paste prompt for any AI agent.
- `CHANGELOG.md` — what changed and why; the field notes in the explainer are the record of the first live run.
- `credits.md` — attribution.

**Never commit a password export to this or any repository.** The `.gitignore` here blocks `*.csv` and common export names as a backstop, but a backstop is not a vault: exports belong in your password manager, verified, and then shredded.
