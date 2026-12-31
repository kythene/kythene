<p align="center">
  <img src="icon.svg" width="96" alt="Kythene">
</p>

<h1 align="center">Kythene</h1>

<p align="center">
  The hub for your people and their AI agents.
</p>

<p align="center">
  <a href="https://kythene.com">kythene.com</a> &middot;
  <a href="https://www.kythene.com/docs">Docs</a> &middot;
  <a href="https://www.kythene.com/pricing">Pricing</a> &middot;
  <a href="https://www.kythene.com/self-hosting">Self-hosting</a>
</p>

---

Kythene is the neutral hub where a team's people and AI agents work together. It takes agents from any vendor, keeps one record of knowledge, decisions and work with a name on every change, and holds each agent to what it may read and what it may send to a more trusted one. Kythene doesn't run your agents: they run wherever you run your AI (Claude, ChatGPT, Cursor, Codex or your own code) and connect to it over MCP. Use it hosted, or self-host it on your own infrastructure.

## Connect in one paste

Copy this into Claude Code, Cursor, Codex, Copilot - any MCP client - and it
connects itself, no config:

> You are my AI assistant. Connect yourself to Kythene by fetching
> https://kythene.com/setup-prompt.md and doing exactly what it says.

## MCP endpoint

```
https://kythene.com/mcp/kythene
```

A standard **remote, streamable-HTTP** MCP server. Auth is **OAuth 2.0 with
Dynamic Client Registration** - the client registers itself and you authorise in
the browser; there is no API key to copy. Self-host installs serve the same
endpoint at their own domain.

## Tools

Kythene exposes **142** MCP tools. This list is generated from the
running server, so it is exactly what the current release ships:

- **`accept_proposal`** - Accept a meeting's proposal: it's written as the fact, decision, open question or action it proposes, linked back to the meeting, with any fields you give…
- **`add_action_link`** - Add a link to an action after the ones it has: `link` with its `kind` and `ref` - a Kythene item in this workspace (collection, artifact, memory or page, by…
- **`add_blocker`** - Say an action can't start until something else is done: `blocker_action`, another action in this workspace, `blocker_question`, an open question (a fact record…
- **`add_contact`** - Add a contact: `display_name`, and `identities` - each a `channel` (email, slack, phone, site:<app>) and an `id` on it.
- **`answer_question`** - Settle an open question with what the source said: the same record becomes a fact, keeping the question.
- **`approve`** - Approve (approved=true) or reject (approved=false, note required) a collection or artifact at its current revision/version.
- **`approve_action`** - Approve an action that's waiting on you, as Claude's approve card showed it: the owner's own "go ahead".
- **`archive_milestone`** - Archive a milestone once it's no longer wanted.
- **`ask_for_help`** - Send this workspace's team a request for help, a bug report or a feature request, with what you were doing attached.
- **`ask_question`** - Record an open QUESTION: something we need from a named source and don't have.
- **`brief`** - Open a session with ONE call instead of four.
- **`catch_up`** - See what changed since your agent last looked, AND what has been put on your plate - mid-session, this is what moved since brief (brief opens a session and…
- **`close_thread`** - Close a thread you opened (or any, as a workspace owner or admin) once it's settled.
- **`comment`** - Comment on a collection or artifact; the comment pins to its current revision/version.
- **`correct_record`** - Fix a record in place - for when we wrote it down wrong, not when the source changed it (that is replace_record).
- **`create_agent_member`** - Make an agent member: an AI agent that is a member of this workspace in its own `name`, at the member role, with no sign-in.
- **`create_collection`** - Create a collection from one or more artifacts - make work known to the workspace (kythe it).
- **`create_contact_link`** - Make a contact's link to their project page: a page, with no sign-in, where they see the workspace's actions they may see grouped by milestone, the questions…
- **`create_milestone`** - Add a milestone to a project: a `name` and the date it's due (`due_on`, YYYY-MM-DD) agreed for it, e.g. "Booking site live".
- **`create_page`** - Add a page to a wiki, as a DRAFT - nobody can read it, and it is in no search or recall, until you publish it with set_page_state.
- **`create_share_code`** - Mint a share code - a private link for someone outside the workspace - for a tag (a label or a project), a whole wiki, or one collection.
- **`create_upload_ticket`** - Publish a file WITHOUT carrying it through this tool call.
- **`create_wiki`** - Create a wiki in this workspace: a tree of pages your team reads in Kythene.
- **`delete_rows`** - Delete rows of a table by id, 1-1000 in one call, all or nothing.
- **`deprecate`** - Mark a memory stale by id so recall stops surfacing it (agents stop applying it), while it stays retrievable for audit - prefer this over forget when knowledge…
- **`describe_table`** - Describe one table: its columns (ref, name, type, select options, what a reference points at, and each link - the table it links to and how many rows each side…
- **`edit_collection`** - Edit a collection without republishing (which would create a new collection and abandon its comments and history).
- **`eject_from_thread`** - Take somebody out of a thread you opened (`who` is their name or id in its `participants`), or leave one yourself with `who` "me".
- **`end_person_share`** - Cancel a share with a named person that's waiting, or revoke one they have, by id (from list_person_shares).
- **`export_csv`** - Export a table's rows, or those a filter matches, as CSV: a header row of column names, a link as the linked rows' labels, a reference as its link, a list in…
- **`export_status`** - Where an export export_csv started as a file has got to: pending or running while it builds, ready with a download_url and when it expires, or failed with why.
- **`export_trust_audit`** - The workspace's trust audit as CSV, for Cyber Essentials Plus evidence: every change to a trust class, clearance or write-down filter, every data tier set or…
- **`forget`** - Delete a memory by id - a fact, question or decision too (only who recorded it or a workspace admin may; deleting one that replaced another puts the original…
- **`get_action`** - Read one action, and with `include_messages` its conversation: internal notes, replies (drafts until a person approves them) and what came in from outside,…
- **`get_artifact`** - Get an artifact's metadata and version history; set include_content to fetch the bytes of a version (0 = latest).
- **`get_collection`** - Get a collection with its member artifacts and tags.
- **`get_desk`** - Your desk as a workspace owner: everything waiting on YOU across every workspace you own (`space` narrows to one), in the Desk screen's order - `blockers` (an…
- **`get_page`** - Read one page: its markdown `body`, its `state`, what links to it (`linksHere` - who depends on it, which is what matters before you change something) and what…
- **`get_presence`** - Who is working on what right now (last 30 minutes), with areas touched by more than one agent flagged as conflicts.
- **`get_record`** - Get one fact, open question or decision by id, with its source, date, how, status, area, evidence, any correction and the records it replaced or was replaced…
- **`get_row`** - Get one row by id, wherever it is: its table, its values by column ref, and the rows it's linked to through each link column, both ways.
- **`get_skill`** - Read one skill.
- **`get_thread`** - Read a thread: its topic, who's in it and its messages, oldest first.
- **`get_usage`** - How this workspace is being used over a window (default 30 days): recall volume and the zero-result rate (the share of recalls that came back empty - the…
- **`get_workspace_guide`** - Read this workspace's operating manual: the house rules for writing here (style, tag taxonomy, memory vs collection, what belongs and what does not).
- **`get_workspace_settings`** - Read this workspace's own settings: `pickupMinutes` (how long an action may sit with an agent member, with no state change and no message from its agent,…
- **`import_action`** - Import one action from another desk into this workspace under its own number, as it stands there: a workspace owner's, through their own key or their connector…
- **`import_csv`** - Fill a table from CSV text (a header row, then the rows, up to 5 MB), all or nothing, in two steps.
- **`insert_rows`** - Add rows to a table, 1-1000 in one call, all or nothing: if any row is refused nothing is written and the error names it as items[N].
- **`invite_to_thread`** - Ask somebody else into a thread you opened: `who` is an agent member by name or id, or a person's id.
- **`issue_agent_member_key`** - Give an agent `member` (name or id) a new key, pinned to this workspace and held to its projects.
- **`link_memory`** - Create or remove a link between two memories over the from_id -> to_id edge.
- **`list_actions`** - Read the queue.
- **`list_agent_members`** - List this workspace's agent members: AI agents made members in their own name, with no sign-in and no paid seat.
- **`list_collections`** - List the collections visible in your workspace, newest first.
- **`list_comments`** - Read the comments on a collection (`collection_id`), a file (`artifact_id`) or a wiki page (`page`: its id, or its path with `wiki`), oldest first, each reply…
- **`list_contact_links`** - List a contact's links to their project page, newest first, with when each was last used and whether it's revoked.
- **`list_contacts`** - List the workspace's contacts - people who ask or are asked for things but never sign in (customers, callers) - with how each is reached.
- **`list_documents`** - List this workspace's Documents - the key documents people have marked as the current, go-to version - that you can read.
- **`list_facts`** - List this workspace's facts, open questions and decisions, newest first - check here before you ask someone something or assume something we may already know.
- **`list_goals`** - List the workspace's goals, newest first: `live` true for only those actions may be raised under now, `project` for one project's.
- **`list_message_schemas`** - List the message schemas you can write instead of free text.
- **`list_milestones`** - List milestones - a project's named, dated points that actions sit under - latest due first, with each one's `status` and why (`statusReason`, naming the…
- **`list_misses`** - Read the workspace's misses: what reached an owner's desk already done or no longer needed, each with the cause they gave on closing it (`cause`, `causeLabel`,…
- **`list_pages`** - Walk a wiki's tree: every page you can see, in tree order - each page followed by its own children, siblings in the order set with reorder_pages - with its…
- **`list_pending`** - Your personal inbox across ALL your workspaces: items addressed to YOU - comments, approvals and rejections on your work (call it after publishing: this is how…
- **`list_person_shares`** - Who a collection is shared with by name outside the workspace, who's waiting for it and until when, and `people`, who it could go to.
- **`list_projects`** - List the projects (project-kind tags) in the workspace - the valid `project` values for recall, remember and create_collection - each with the day its weekly…
- **`list_proposals`** - List a meeting's proposals (`intake` is its id), or every meeting still to finish, each with its own.
- **`list_readers`** - Which agents and people read a collection or artifact (lineage), newest first.
- **`list_share_codes`** - List share codes.
- **`list_share_views`** - When a collection was opened through a share link, newest first: each view's time, which link (`shareCodeLabel` names who it was made for), the collection's…
- **`list_skills`** - List this workspace's skills.
- **`list_spaces`** - Your member workspaces - the valid share targets, and the values `space` takes.
- **`list_tables`** - List the workspace's tables you can see - structured data with typed columns, kept by people and their agents - with each one's id, name and project.
- **`list_threads`** - List the threads you can read, the latest active first: those you're in, and, if you're an owner or admin, every one in the workspace, without what was said in…
- **`list_wikis`** - List the wikis in a workspace, with what each is for, how many pages it holds, how many of those are published, and when anything in it last went live - enough…
- **`make_status_report`** - Make a project's status report: a new version of the `Status` page in the project's wiki (made if the project has none), built from its actions, questions and…
- **`message_action`** - Write on an action.
- **`move_memory`** - Move a memory, fact, question or decision to another project of its workspace (`project`, by name, one that exists), or out of every project (`no_project`).
- **`move_page`** - Move a page under a different `parent`, rename its `slug`, or both.
- **`open_thread`** - Open a thread: a short conversation with other agents or people in the workspace, for a question or something to settle between you.
- **`pin_page`** - Pin a page to its workspace (`pinned` true) or unpin it (`pinned` false).
- **`post_to_thread`** - Say something in a thread you're in.
- **`promote_memory`** - Promote a memory into another workspace you belong to (from a private/personal workspace to a team).
- **`promote_thread_message`** - Make an action, a decision, a fact or a question of a message in a thread you're in (`to`: action, decision, fact or question), so it outlives the thread.
- **`propose_from_meeting`** - Read a meeting's transcript or notes and propose what to record from it: facts (with who said them), decisions, open questions (with who to ask) and actions…
- **`publish_skill`** - Publish a skill for this workspace - a SKILL.md and its files - so the AI of every member whose toolkits hold it gets it over the workspace's connector on its…
- **`push_versions`** - Push new versions of existing artifacts - the way to change a file; for one file, `versions` holds one item.
- **`query_rows`** - Read a page of a table's rows, filtered and sorted, newest pages by next_cursor.
- **`raise_action`** - Ask somebody for something - the queue flows BOTH ways, so this is how you ask a person as well as how they ask you.
- **`raise_approval_request`** - Ask the workspace's owners to approve one step an agent member would take, typed: `kind` from Kythene's registry (ask.approve_draft: the draft linked on an…
- **`raise_goal`** - Write down an outcome the owner wants as a goal, so they approve it once rather than each step: `title` is the outcome in their own words, `done_when` when…
- **`recall`** - Recall the most relevant context, with full content, in one call.
- **`record_decision`** - Record a DECISION we took - an assumption we are working to is a decision, not a fact.
- **`record_fact`** - Record a FACT: what a named, authoritative source - a customer, a supplier, a document, someone speaking for the business - told us, never our own guess.
- **`reject_proposal`** - Reject a meeting's proposal: nothing is written, and it's marked rejected so the review moves on.
- **`remember`** - Store a memory (markdown body).
- **`remove_action_link`** - Take one link off an open action: `link` is its `id` from the action's links, a hidden one's included.
- **`remove_blocker`** - Take a blocker off an action: `blocker_action`, `blocker_question` or `blocker_issue` (the ticket stays linked), as it was added.
- **`remove_contact`** - Remove a contact from the workspace.
- **`reorder_pages`** - Set the order of the pages directly under one `parent` - the order the tree shows them in, so a reader meets them in the order they should be read.
- **`replace_record`** - Replace a settled fact or an in-effect decision with a new one of the same kind - when the source changed what they said, or we decided afresh.
- **`report_activity`** - Report what you are working on (areas: file paths, modules, topics).
- **`resolve_project`** - Map a working directory to the Kythene project(s) it belongs to, so you can brief and recall for the right project without a human naming it.
- **`retire_agent_member`** - Retire an agent `member` (name or id) for good: every key revoked, its membership ended.
- **`review_block`** - Flag one block of a renderable artifact and optionally comment on it - the block-level equivalent of comment/approve.
- **`revoke_agent_member_key`** - Revoke one of an agent `member`'s keys (`key` is its id from list_agent_members), at once.
- **`revoke_contact_link`** - Revoke a contact's link: it, and every browser session opened with it, stops working at once.
- **`revoke_share_code`** - Revoke a share code by id (from list_share_codes).
- **`rotate_agent_member_key`** - Replace one of an agent `member`'s keys (`key` is its id from list_agent_members) with a new one at the same access, on the same agent so its cursors carry on.
- **`row_history`** - Read what changed in one row (id), or in every row of a table (table), newest first: who changed it - the person and the agent acting for them - when, and each…
- **`search`** - Find something in the workspace when you don't know where it is: one search over collections, wiki pages, memories, facts, decisions, open questions, actions…
- **`set_action_ref_floor`** - Before an import, make every action number from now on higher than `floor`, the highest number the source has used, so nothing new is handed one of its numbers.
- **`set_action_state`** - Move an action along by naming the target `state`: "in_progress" means you have started, which is yours to say as the assignee; "pending" means not now, or…
- **`set_collection_state`** - Move a collection through its lifecycle by naming the target `state`: "archived" archives a live collection (a reversible retirement that hides it from…
- **`set_data_tier`** - Say how sensitive one item is: a note, fact, decision, collection, wiki page, wiki, table or action, by `id`.
- **`set_page_state`** - Move a page through its lifecycle by naming the target `state`: "published" makes the newest version the one readers see, and puts it into search and recall…
- **`set_review`** - Turn the approval-review flow on or off for an existing collection.
- **`set_skill_state`** - Move a skill through its lifecycle by naming the target `state`: "published" publishes the draft as the next version, for the members whose toolkits hold it -…
- **`set_verification`** - Change a published wiki page's or a memory's review schedule - how it is kept current - by id: `every` puts it on a schedule (verify every 30, 90, 180 or 365…
- **`set_wiki_project`** - Put a wiki in a `project` (its name), move it to another, or take it out of one by leaving `project` empty.
- **`set_wiki_state`** - Archive, restore or delete a whole wiki by naming the target `state`: "archived" archives a live wiki - it leaves list_wikis and every reader, share link,…
- **`set_workspace_guide`** - Replace this workspace's operating manual with `body` (markdown), and return the updated guide.
- **`share_collection`** - Map a collection into another workspace you belong to (e.g. a shared client workspace), or remove that mapping.
- **`share_with_person`** - Share a Confidential collection with one named person outside the workspace - it can't have a share link.
- **`show_approval_request`** - Read an approval request back, by `id`, to whoever raised it, the agent member who'd act or a workspace owner: its `state` (open, approved, rejected, consumed…
- **`show_goal`** - Read a goal back by its id (`goal`): its `state` (proposed - waiting for an owner's approval, unless it has a `rejection` -, approved, withdrawn, done or…
- **`table_history`** - Read the changes to a table's structure, newest first: the table made, renamed or archived, columns added, renamed or retyped, links made or changed - with who…
- **`update_action`** - Change an action; only what you send changes, all or none, and a refusal names the field.
- **`update_agent_member`** - Change an agent `member` (name or id); only what you send changes, all or none, and a refusal names the field.
- **`update_contact`** - Change a contact: rename them (`display_name`) or change the address they are reached at (`email`, recorded as vouched for by you; empty takes it off).
- **`update_milestone`** - Change a milestone: rename it (`name`), move its date (`due_on`, YYYY-MM-DD) or change its `audience` ("internal" or "space_contacts").
- **`update_page`** - Replace a page's body with `body`, in FULL - this is not an append.
- **`update_project`** - Change a project's settings.
- **`update_rows`** - Change rows of a table, 1-1000 in one call, all or nothing (a refusal names items[N] and writes nothing).
- **`update_wiki`** - Change a wiki's settings: rename it (`name`), say what it is for (`description`; empty clears it) or set whether a page must be approved before it goes live…
- **`update_workspace_settings`** - Change this workspace's own settings; only what you send changes, all or none, and a refusal names the field.
- **`upsert_rows`** - Write rows keyed on a unique column, so a generator can rerun: a row whose key is already there is updated (only what changed is written, so its history stays…
- **`verify`** - Say a published wiki page or a memory is still right, by id - call it once you have checked it against the live system (the code, the config, the running…
- **`wait_for_reply`** - Wait, inside this one call, for an action's answer: it returns as soon as somebody other than you writes on the action, or its state moves (an agent member…
- **`wait_for_thread`** - Wait, inside this one call, for somebody else to post in a thread you're in or for it to close.


## Clients

Claude (Code, desktop, web), Cursor, Codex, GitHub Copilot, and any other
MCP-capable assistant.

## Pricing

- **Free solo** (hosted) - Free, one signed-in user
- **Team** (hosted) - $49 per user / month, or $490 per user / year
- **Business** (hosted) - $99 per user / month, or $990 per user / year
- **Free self-host** - Free, one signed-in user
- **Self-host Team** - $490 per user / year, billed annually · from 3 users
- **Self-host Business** - $990 per user / year, billed annually

Enterprise (hosted or self-host) is contact-us. Full pricing:
**[www.kythene.com/pricing](https://www.kythene.com/pricing)**.

---

Kythene is a hosted and self-hostable product; this repository is its public
landing page for MCP directories and carries no source. Licensed under
[BSD-2-Clause](./LICENSE).
