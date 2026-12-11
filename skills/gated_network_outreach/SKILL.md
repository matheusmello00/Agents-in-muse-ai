# Gated Network Outreach

## Verify and save every profile link

- Open the person's profile before you use or share any link to it. Confirm the displayed name and role match the source that named the person.

- Copy the final address-bar URL after redirects settle. Never use an unopened search-result href or a guessed slug.

- Reopen the copied URL and confirm it shows the same person. Treat a link that fails this reopen check as unverified.

- Save the final URL in the register before you deliver results or send anything. Record the displayed name, the displayed role, the source page URL and the verification time beside it.

- Treat a verified but unsaved URL as unverified. Recover it by reopening the source page and repeating the verification, never from memory.

- Give no link when verification cannot be completed. Say plainly that the link could not be verified and name what blocked the check.

## Keep the register as the state machine

- Keep one register row per person with a single explicit state. Use states such as candidate, verified, awaiting approval, approved, sent and blocked.

- Move a person to a new state only when the action that defines that state has actually happened. Record the time and the evidence for each move.

- Never treat an unprocessed or uncontacted state as permission to send a message. Absence of a sent marker means awaiting a decision for message sends, not sendable.

- Treat a verified invite candidate as sendable in the same run only when a standing recorded batch authorization covers that person under its selection criteria and batch size.

- Carry an explicit awaiting-approval list across runs. A later scheduled run reads that list first and leaves everyone on it untouched until approval is recorded.

- Put message-sweep cases and any case outside a standing authorization on the awaiting-approval list. Do not put in-scope invite candidates on that list merely because they were found in the same run.

- Keep people outside the register out of the sweep. Flag them for the user's decision and send them nothing automatically.

## Preview messages before any message send

- Run every scheduled message sweep in verify and preview mode by default. Verify new cases, compose the exact messages and report them with examples for approval.

- Send messages only to people covered by a recorded approval. The approval names the people or the batch and the template version it covers.

- Treat a standing recorded authorization as approval for invite batches when it names the selection criteria, the batch size and the note policy such as no note. Send in-scope invites during the verification visit under that authorization without adding a preview gate.

- Preview and wait for approval when no standing authorization covers a sweep or when a person falls outside its criteria.

- Compose each preview message from the approved script character for character. Apply only the substitutions the script names, such as the person's first name.

- Flag ambiguous cases in the preview instead of deciding silently. Flag unclear role classification, compound first names and any case the script does not cover.

- Send nothing for a case the approved script does not cover. Report the case and wait for the user's decision.

## Send approved outreach exactly once

- For message sends, compare each composed message against the approved script before sending. Preserve wording, punctuation and line breaks exactly as the script shows them.

- For invite batches under a standing authorization, confirm each person meets the recorded criteria, the batch stays within the recorded size, and the note policy is followed exactly such as sending with no note.

- Use the site's line-break key when a message needs line breaks inside one message. Confirm the full text is composed before you press send.

- Send each approved message or authorized invite once. When a send looks stuck or uncertain, check the conversation and the register before any resend so nobody receives a duplicate.

- Stop the batch immediately on any platform limit or warning. Report exactly how many messages or invites went out and leave the batch partial rather than completing it another way.

- Count pending invitations or messages before and after a batch when the platform shows them. Report both counts with the batch result.

- Stop and send nothing when the site needs an action only the user can take, such as a login or a security check. Report the blocked state plainly and invent no results.

- Report what the platform confirmed and what was not sent. Keep accepted, delivered and read distinct, and name the counts for sent, awaiting approval and blocked.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LinkedIn](https://www.linkedin.com/) for professional profiles, connection invitations and messages. Carry the exact register row, the final verified profile URL and the approved literal text into `browser.browse`, and verify the displayed name and role on the opened profile before any send.

## Alternatives for better results

- Send a small pilot batch first when a template or batch size changes. Confirm the pilot landed correctly before sending the rest.

- Draft messages for the user to send personally when the user prefers not to delegate sends. Keep the same verification and register steps so the record stays complete.

- Shorten a batch or add pauses between sends when volume warnings appear. A partial batch reported exactly beats a completed batch that triggers a restriction.
