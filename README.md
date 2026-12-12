<p align="center">
  <img src="icon.svg" width="96" alt="Kythene">
</p>

<h1 align="center">Kythene</h1>

<p align="center">
  Everything an AI-native team needs to work together.
</p>

<p align="center">
  <a href="https://kythene.com">kythene.com</a> &middot;
  <a href="https://www.kythene.com/docs">Docs</a> &middot;
  <a href="https://www.kythene.com/pricing">Pricing</a> &middot;
  <a href="https://www.kythene.com/self-hosting">Self-hosting</a>
</p>

---

Kythene is the all-in-one for an AI-native team working together with their AI: the work they share and review, a memory and wiki they all recall, the facts and decisions they've settled, the asks that pass between people and agents, and the toolkits and integrations each person's AI is given. It connects over MCP to Claude, Cursor, Codex and other agents, and runs hosted or self-hosted on your own infrastructure.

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

Kythene exposes **125** MCP tools. This list is generated from the
running server, so it is exactly what the current release ships:

- **`accept_proposal`** - Accept a meeting's proposal: it's written as the fact, decision, open question or ask it proposes, linked back to the meeting, with any fields you give…
- **`add_action_link`** - Add a link to an action after the ones it has: `link` with its `kind` and `ref` - a Kythene item in this workspace (collection, artifact, memory or page, by…
- **`add_blocker`** - Say an action can't start until something else is done: `blocker_action`, another action in this workspace, or `blocker_question`, an open question (a fact…
- **`add_contact`** - Add a contact: `display_name`, and `identities` - each a `channel` (email, slack, phone, site:<app>) and an `id` on it.
- **`answer_question`** - Settle an open question with what the source said: the same record becomes a fact, keeping the question.
- **`approve`** - Approve (approved=true) or reject (approved=false, note required) a collection or artifact at its current revision/version.
- **`archive_milestone`** - Archive a milestone once it's no longer wanted.
- **`ask_for_help`** - Send this workspace's team a request for help, a bug report or a feature request, with what you were doing attached.
- **`ask_question`** - Record an open QUESTION: something we need from a named source and don't have.
- **`assign_action`** - Say who owes an action.
- **`brief`** - Open a session with ONE call instead of four.
- **`catch_up`** - See what changed since your agent last looked, AND what has been put on your plate - call this at the START of a session to open caught up.
- **`comment`** - Comment on a collection or artifact; the comment pins to its current revision/version.
- **`correct_record`** - Fix a record in place - for when we wrote it down wrong, not when the source changed it (that is replace_record).
- **`create_agent_member`** - Make an agent member: an AI agent that is a member of this workspace in its own `name`, at the member role, with no sign-in.
- **`create_collection`** - Create a collection from one or more artifacts - make work known to the workspace (kythe it).
- **`create_contact_link`** - Make a contact's link to their project page: a page, with no sign-in, where they see the workspace's asks they may see grouped by milestone, the questions put…
- **`create_milestone`** - Add a milestone to a project: a `name` and the date it's due (`due_on`, YYYY-MM-DD) agreed for it, e.g. "Booking site live".
- **`create_page`** - Add a page to a wiki, as a DRAFT - nobody can read it, and it is in no search or recall, until you publish it with set_page_state.
- **`create_share_code`** - Mint a share code for a tag (a label or a project) - a private link for someone outside the workspace.
- **`create_upload_ticket`** - Publish a file WITHOUT carrying it through this tool call.
- **`create_wiki`** - Create a wiki in this workspace: a tree of pages your team reads in Kythene.
- **`defer_action`** - Say when an action may start: `not_before`, an RFC 3339 time in the future.
- **`delete_rows`** - Delete rows of a table by id, 1-1000 in one call, all or nothing.
- **`deprecate`** - Mark a memory stale by id so recall stops surfacing it (agents stop applying it), while it stays retrievable for audit - prefer this over forget when knowledge…
- **`describe_table`** - Describe one table: its columns (ref, name, type, select options, what a reference points at, and each link - the table it links to and how many rows each side…
- **`edit_collection`** - Edit a collection without republishing (which would create a new collection and abandon its comments and history).
- **`end_review`** - Take a collection out of review once you are done - the clean exit that complements set_review.
- **`export_csv`** - Export a table's rows, or those a filter matches, as CSV: a header row of column names, a link as the linked rows' labels, a reference as its link, a list in…
- **`export_status`** - Where an export export_csv started as a file has got to: pending or running while it builds, ready with a download_url and when it expires, or failed with why.
- **`forget`** - Delete a memory by id - a fact, question or decision too (only who recorded it or a workspace admin may; deleting one that replaced another puts the original…
- **`get_action`** - Read one action, and with `include_messages` its conversation: internal notes, replies (drafts until a person approves them) and what came in from outside,…
- **`get_artifact`** - Get an artifact's metadata and version history; set include_content to fetch the bytes of a version (0 = latest).
- **`get_ask_audience_default`** - Read this workspace's default audience for a new ask: who outside the team sees an ask raised without an audience of its own.
- **`get_collection`** - Get a collection with its member artifacts and tags.
- **`get_inbox`** - Feedback on your publishes since a time (comments, approvals, rejections), oldest first, at most `limit` items (default 100, max 500; a page can run a few over…
- **`get_page`** - Read one page: its markdown `body`, its `state`, what links to it (`links_here` - who depends on it, which is what matters before you change something) and…
- **`get_presence`** - Who is working on what right now (last 30 minutes), with areas touched by more than one agent flagged as conflicts.
- **`get_record`** - Get one fact, open question or decision by id, with its source, date, how, status, area, evidence, any correction and the records it replaced or was replaced…
- **`get_row`** - Get one row by id, wherever it is: its table, its values by column ref, and the rows it's linked to through each link column, both ways.
- **`get_skill`** - Read one skill.
- **`get_status_report_weekly`** - Read the day a project's weekly status report is made: a weekday name, or "off".
- **`get_usage`** - How this workspace is being used over a window (default 30 days): recall volume and the zero-result rate (the share of recalls that came back empty - the…
- **`get_workspace_guide`** - Read this workspace's operating manual: the house rules for writing here (style, tag taxonomy, memory vs collection, what belongs and what does not).
- **`import_csv`** - Fill a table from CSV text (a header row, then the rows, up to 5 MB), all or nothing, in two steps.
- **`insert_rows`** - Add rows to a table, 1-1000 in one call, all or nothing: if any row is refused nothing is written and the error names it as items[N].
- **`issue_agent_member_key`** - Give an agent `member` (name or id) a new key, pinned to this workspace and held to its projects.
- **`link_memory`** - Create or remove a link between two memories over the from_id -> to_id edge.
- **`list_actions`** - Read the queue.
- **`list_agent_members`** - List this workspace's agent members: AI agents made members in their own name, with no sign-in and no paid seat.
- **`list_collections`** - List the collections visible in your workspace, newest first.
- **`list_contact_links`** - List a contact's links to their project page, newest first, with when each was last used and whether it's revoked.
- **`list_contacts`** - List the workspace's contacts - people who ask or are asked for things but never sign in (customers, callers) - with how each is reached.
- **`list_documents`** - List this workspace's Documents - the key documents people have marked as the current, go-to version - that you can read.
- **`list_facts`** - List this workspace's facts, open questions and decisions, newest first - check here before you ask someone something or assume something we may already know.
- **`list_milestones`** - List milestones - a project's named, dated points that actions sit under - latest due first, with each one's `status` and why (`status_reason`, naming the…
- **`list_pages`** - Walk a wiki's tree: every page you can see, in tree order - each page followed by its own children, siblings in the order set with reorder_pages - with its…
- **`list_pending`** - Your personal inbox across ALL your workspaces (#126): items addressed to YOU - approvals/rejections and comments on your work, block feedback, and memories…
- **`list_projects`** - List the projects (project-kind tags) in the workspace - the valid `project` values for recall, remember and create_collection.
- **`list_proposals`** - List a meeting's proposals (`intake` is its id), or every meeting still to finish, each with its own.
- **`list_readers`** - Which agents read a collection or artifact (lineage).
- **`list_share_codes`** - List share codes.
- **`list_share_views`** - When a collection was opened through a share link, newest first: each view's time, which link (`share_code_label` names who it was made for), the collection's…
- **`list_skills`** - List this workspace's skills.
- **`list_spaces`** - Your member workspaces - the valid share targets, and the values `space` takes.
- **`list_tables`** - List the workspace's tables you can see - structured data with typed columns, kept by people and their agents - with each one's id, name and project.
- **`list_wikis`** - List the wikis in a workspace, with what each is for, how many pages it holds, how many of those are published, and when anything in it last went live - enough…
- **`make_status_report`** - Make a project's status report: a new version of the `Status` page in the project's wiki (made if the project has none), built from its actions, questions and…
- **`message_action`** - Write on an action.
- **`move_page`** - Move a page under a different `parent`, rename its `slug`, or both.
- **`pin_page`** - Pin a page to its workspace (`pinned` true) or unpin it (`pinned` false).
- **`promote_memory`** - Promote a memory into another workspace you belong to (from a private/personal workspace to a team).
- **`propose_from_meeting`** - Read a meeting's transcript or notes and propose what to record from it: facts (with who said them), decisions, open questions (with who to ask) and asks (with…
- **`publish_skill`** - Publish a skill for this workspace - a SKILL.md and its files - so the AI of every member whose toolkits hold it gets it over the workspace's connector on its…
- **`push_version`** - Push a new version of an existing artifact - the way to change a file.
- **`push_versions`** - Push new versions of several existing artifacts in one call, all or none.
- **`query_rows`** - Read a page of a table's rows, filtered and sorted, newest pages by next_cursor.
- **`raise_action`** - Ask somebody for something - the queue flows BOTH ways, so this is how you ask a person as well as how they ask you.
- **`recall`** - Recall the most relevant context, with full content, in one call.
- **`record_decision`** - Record a DECISION we took - an assumption we are working to is a decision, not a fact.
- **`record_fact`** - Record a FACT: what a named, authoritative source - a customer, a supplier, a document, someone speaking for the business - told us, never our own guess.
- **`reject_proposal`** - Reject a meeting's proposal: nothing is written, and it's marked rejected so the review moves on.
- **`remember`** - Store a memory (markdown body).
- **`remove_blocker`** - Take a blocker off an action: `blocker_action` or `blocker_question`, as it was added.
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
- **`set_action_due`** - Say the day an action is due: `due`, YYYY-MM-DD in the workspace's timezone, or `clear` to take it off.
- **`set_action_milestone`** - Put an action under one of its project's milestones (`milestone`, an id from list_milestones), or take it out from under the one it's in with `milestone` empty.
- **`set_action_priority`** - Make an action "low", "normal" or "high" `priority`.
- **`set_action_state`** - Move an action along by naming the target `state`: "in_progress" means you have started, which is yours to say as the assignee; "pending" means not now, or…
- **`set_agent_member_asks_from`** - Set who an agent `member` (name or id) takes asks from.
- **`set_agent_member_manage_agents`** - Give an agent `member` (name or id) the right to manage other agent members, or take it away, with `manage_agents: true` or `false`.
- **`set_agent_member_pickup`** - Set the workspace's agent pickup window: `minutes` (1 to 1440, default 5) an ask may sit with an agent member, with no state change and no message from its…
- **`set_agent_member_projects`** - Replace the projects an agent `member` (name or id) is held to with `projects` (names or ids); leave them out to take the limit off.
- **`set_agent_member_suspended`** - Suspend an agent `member` (name or id) with `suspended: true`, so its keys stop working at once while its membership and work stay; `suspended: false` lifts it.
- **`set_ask_audience_default`** - Set this workspace's default audience for a new ask, `parties` (only the contacts on the ask) or `space_contacts` (every contact in the workspace).
- **`set_collection_state`** - Move a collection through its lifecycle by naming the target `state`: "archived" archives a live collection (a reversible retirement that hides it from…
- **`set_documents_default`** - Set the tag Documents opens filtered by, for everyone in the workspace; an empty `tag` opens it on every document.
- **`set_page_state`** - Move a page through its lifecycle by naming the target `state`: "published" makes the newest version the one readers see, and puts it into search and recall…
- **`set_review`** - Turn the approval-review flow on or off for an existing collection (requested=true to request review, false to cancel).
- **`set_skill_state`** - Move a skill through its lifecycle by naming the target `state`: "published" publishes the draft as the next version, for the members whose toolkits hold it -…
- **`set_status_report_weekly`** - Turn a project's weekly status report on for a weekday, or off.
- **`set_verification`** - Change how a published wiki page or a memory is kept current, by id: `every` puts it on a schedule (verify every 30, 90, 180 or 365 days - never verified, it's…
- **`set_wiki_project`** - Put a wiki in a `project` (its name), move it to another, or take it out of one by leaving `project` empty.
- **`set_wiki_state`** - Archive, restore or delete a whole wiki by naming the target `state`: "archived" archives a live wiki - it leaves list_wikis and every reader, share link,…
- **`set_workspace_guide`** - Replace this workspace's operating manual with `body` (markdown), and return the updated guide.
- **`share_collection`** - Map a collection into another workspace you belong to (e.g. a shared client workspace), or remove that mapping.
- **`share_wiki`** - Share a whole wiki with someone outside the workspace: mint a private link that admits its holder to the wiki's published pages - bar any section restricted to…
- **`start_action_now`** - Start a deferred action early: clears its start time (`not_before`), so it can be started now, and tells its assignee.
- **`table_history`** - Read the changes to a table's structure, newest first: the table made, renamed or archived, columns added, renamed or retyped, links made or changed - with who…
- **`update_milestone`** - Change a milestone: rename it (`name`), move its date (`due_on`, YYYY-MM-DD) or change its `audience` ("internal" or "space_contacts").
- **`update_page`** - Replace a page's body with `body`, in FULL - this is not an append.
- **`update_rows`** - Change rows of a table, 1-1000 in one call, all or nothing (a refusal names items[N] and writes nothing).
- **`upsert_rows`** - Write rows keyed on a unique column, so a generator can rerun: a row whose key is already there is updated (only what changed is written, so its history stays…
- **`verify`** - Say a published wiki page or a memory is still right, by id - call it once you have checked it against the live system (the code, the config, the running…
- **`wait_for_reply`** - Wait, inside this one call, for an ask's answer: it returns as soon as somebody other than you writes on the ask, or its state moves (an agent member working…


## Clients

Claude (Code, desktop, web), Cursor, Codex, GitHub Copilot, and any other
MCP-capable assistant.

## Pricing

- **Free solo** (hosted) - Free, one signed-in user
- **Team** (hosted) - $25 per user / month, or $250 per user / year
- **Business** (hosted) - $45 per user / month, or $450 per user / year
- **Free self-host** - Free, one signed-in user
- **Self-host Team** - $250 per user / year, billed annually · from 5 users
- **Self-host Business** - $450 per user / year, billed annually · from 5 users

Enterprise (hosted or self-host) is contact-us. Full pricing:
**[www.kythene.com/pricing](https://www.kythene.com/pricing)**.

---

Kythene is a hosted and self-hostable product; this repository is its public
landing page for MCP directories and carries no source. Licensed under
[BSD-2-Clause](./LICENSE).
