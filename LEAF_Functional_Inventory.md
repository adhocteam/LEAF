# LEAF — Functional Inventory (Pre-Rewrite Discovery)

**Purpose:**  describe what LEAF (Light Electronic Action Framework) actually does, in enough depth to plan a ground-up rewrite without carrying its implementation forward.  This is a "what," not a "how we'll build it."  Job discovery for TCA comes after this.

**Basis:**  your local clone at `D:\Coding\LEAF\LEAF`.  `master` is level with `origin/master` at `55fa190` (2025-12-30, PR #2831, "local-dev-docker").  The `LEAF-Automated-Tests` submodule is at its 2026-01-02 head.  Sources, in order of trust:  the Playwright end-to-end specs (37 files, about 8,000 lines), the Go API tests (about 70 tests), the database schemas, the REST controllers, and the PHP sources.

**Confidence tags:**

- **[Tested]**:  covered by a Playwright or Go API test.
- **[Code]**:  found in source, no test covers it.
- **[Inferred]**:  read from templates or naming.  Verify before relying on it.

---

## 1. What LEAF Is, in One Paragraph

LEAF is a multi-tenant, no-code workflow platform.  A site administrator, usually a non-programmer at a VA facility, builds electronic **forms** and attaches each one to an approval **workflow** drawn as a graph of steps.  Employees submit **requests** (records) on those forms.  The workflow engine routes each request through steps whose **requirements** are filled by specific people, groups, service chiefs, or people the requester named in the form.  Approvers work from an **inbox**.  Everyone involved can see status, history, and comments.  Administrators get a **report builder** over all request data, plus mass actions, email templates, custom events, and the ability to inject their own HTML and JavaScript.  A companion application, **Nexus**, holds the organizational chart (employees, positions, groups, backups) that the request portal uses to resolve "who is the approver."  A national layer links hundreds of sites, provides a shared form library, and keeps employee directories in sync.

---

## 2. System Shape

### 2.1 Two applications, one shared library

| Component | Role | Size (first-party PHP/TPL/JS) |
|---|---|---|
| `LEAF_Request_Portal` | Forms, workflow, requests, inbox, reporting, admin panel | Sources about 17.8k lines, API about 4.1k, templates about 32k, JS about 12k |
| `LEAF_Nexus` | Org chart:  employees, positions, groups, permissions, directory sync | Sources about 7.9k, API about 1.8k, templates about 5.8k, JS about 2.7k |
| `app/Leaf` | Shared core:  DB wrapper, DB upgrade, settings, site resolution, XSS helpers, logger | About 3k |
| `docker/vue-app` | Newer Vue 3 UIs:  Form Editor and Site Designer (homepage and search) | About 8.3k |
| `app/libs/js` | jQuery-era client libraries (LEAF, portal, nexus), plus jsPlumb, d3, CodeMirror, Choices.js, jsPDF | Mixed |

That comes to roughly 100k lines of first-party code.  Server rendering uses Smarty templates.  The UI is mostly jQuery, with Vue 3 islands.

### 2.2 Multi-tenancy model  [Code]

- A central **launchpad / national** database holds a `sites` table:  `site_path`, `site_uploads`, `portal_database`, `orgchart_path`, `orgchart_database`, `launchpadID`, `site_type`, `decommissionTimestamp`.
- **Each tenant gets its own portal database and links to an orgchart database.**  Several portals can share one Nexus.
- **Site resolution is by URL path.**  `App\Leaf\Site` matches the request path against `sites.site_path`, then retries with the last path segment stripped.  The same code volume is mounted at many paths (`LEAF_Request_Portal`, `Test_Request_Portal`, `LEAF/library`, and so on).
- Decommissioned sites are blocked using `decommissionTimestamp`.
- A **National Nexus** holds the master employee directory.  Local Nexus databases pull from it.
- The `siteType` setting supports `standard` plus national primary and subordinate linking (`national_linkedPrimary`, `national_linkedSubordinateList`).

### 2.3 Runtime topology (dev compose)  [Code]

- `nginx` serves TLS and static files.
- Two `php-fpm` pools:  one for UI pages and one for `/api`.
- `mysql:8.0`, run with `sql_mode=NO_ENGINE_SUBSTITUTION` to match production.
- `smtp4dev` stands in for mail.  The PHP containers send mail through `ssmtp`.
- `vue-ui` runs the webpack watcher.
- `adminer` for database access.  Swagger docs are under `docker/swagger` for both APIs.
- Swarm compose variants exist for production-like deployment.  Skaffold files are present.
- Background work runs as PHP CLI scripts under `scripts/scheduled-task-commands` (section 9).

### 2.4 Authentication  [Code]

Identity is always delegated.  LEAF itself has no passwords.

| Path | Mechanism |
|---|---|
| `auth_domain` | Web server sets `REMOTE_USER` (`DOMAIN\user`), meaning Windows-integrated or Kerberos at the proxy |
| `auth_token` | PIV smart card:  `SSL_CLIENT_VERIFY == SUCCESS`, user found by `SSL_CLIENT_S_DN_UID` (email) |
| `auth_cookie`, `auth_cert` | Central auth host sets an encrypted `REMOTE_USER` cookie, which LEAF decrypts with a shared cipher key |
| API agent | `Authorization: <AGENT_TOKEN>` header, used by a service account ("LEAF agent") for automation  [Tested] |

After identity is established:  if the user isn't in the local Nexus `employee` table, LEAF copies them from the National directory on first login.  Sessions are stored in the database (`sessions` table).  Redirect-after-login travels as a base64 `r=` parameter.  Deactivated local users are refused [Tested].

### 2.5 Authorization primitives

- **Portal groups** (`groups`, `users`):  group 1 is `sysadmin`, group -1 is Quadrad (executive leadership).  Admins create custom groups and can import groups from Nexus or other sites.  Members can have backups.  Primary admin is a distinct flag.
- **Services** (`services`, `service_chiefs`):  organizational units with chiefs and backups, synced from Nexus groups tagged `service`.
- **Form-level:**  `category_privs` (read/write by group), plus the form's `needToKnow` flag.
- **Field-level:**  `indicator_mask` hides sensitive fields from everyone except listed groups.  `is_sensitive` masks content in the inbox and reveals it on hover [Tested].
- **Record-level:**  owner (`records.userID`), `isWritableUser` and `isWritableGroup` flags, and anyone holding a current requirement.
- **Default read rule:**  any authenticated user can read any record, unless the form is **need-to-know**.  Then only the requester and people on the workflow path can.  [Tested:  NeedToKnowDataReadAccess]
- **Nexus:**  per-object `read`, `write`, and `grant` on employees, positions, groups, and individual data fields.  Grants can go to an employee, a position, or a group.
- **CSRF token** required on every POST [Tested].

---

## 3. Core Domain Concepts

| LEAF term | Means | Storage |
|---|---|---|
| **Record / Request** | One submitted instance.  Has a title, service, priority, requester, submit time, deleted flag, and last status | `records` |
| **Form / Category** | A form definition.  Has a workflow, visibility (available, hidden, or unpublished), need-to-know flag, sort order, destruction age, and library link | `categories` |
| **Internal-use form** | A child form (`parentID`) that's hidden from the requester and filled in by approvers during the workflow [Tested] | `categories.parentID` |
| **Stapled form** | Form B always travels with form A.  Picking A includes B | `category_staples` |
| **Multi-form record** | One record can carry several forms.  Each form's workflow runs in parallel | `category_count` |
| **Indicator / Field** | A question.  Nested (`parentID`), with a format, default, required flag, sensitive flag, conditional display rules (`conditions` JSON), custom `html`/`htmlPrint`, and archive (`disabled`) | `indicators` |
| **Series** | Repeating data for a field | `data.series` |
| **Workflow** | A directed graph of steps.  `initialStepID` is the entry | `workflows`, `workflow_steps` |
| **Step** | A node with a title, colors, position, an optional custom `jsSrc`, optional modules, a digital-signature flag, and "assign approver from field" settings | `workflow_steps` |
| **Requirement / Dependency** | Who must act at a step.  A step can need several, all of which must be filled | `dependencies`, `step_dependencies`, `dependency_privs` |
| **Action** | A button such as Approve, Concur, Defer, Disapprove, Return to Requestor, Sign, or Submit.  Admins can add custom actions | `actions` |
| **Route** | (step, action) → next step, with an optional display condition.  Next step 0 means resolved | `workflow_routes` |
| **Event** | Something fired on a route:  built-in email, custom email template, or custom PHP class | `events`, `route_events` |
| **Step module** | A plug-in on a step:  inline form fields (`LEAF_workflow_indicator`) or a digital signature | `step_modules` |
| **Email reminder** | Per step:  nag the current approver every N days, or from a date field | `email_reminders` |

### 3.1 Field formats  [Code; many Tested]

`text`, `textarea` (with an "advanced formatter" for rich text [Tested]), `number`, `numberspinner`, `currency` (negative values allowed [Tested]), `date`, `time`, `dropdown`, `radio`, `checkbox`, `checkboxes`, `multiselect`, `grid` (a table with typed columns), `fileupload`, `image`, `signature`, `orgchart_employee`, `orgchart_position`, `orgchart_group`, `raw_data`, `table`.  Dropdown-style options are stored inline in the `format` text, one per line.

### 3.2 Special requirement types  [Code; Tested]

| ID | Requirement | Resolved by |
|---|---|---|
| 1 | Service Chief | Chief or backup of the record's selected service |
| 8 | Quadrad | Executive group over the service, using Nexus tag hierarchy `service` → `quadrad` |
| -1 | Person designated by requester | The employee chosen in a specified `orgchart_employee` field, or their backup |
| -2 | Requestor follow-up | The requester (the return-to-requestor loop) |
| -3 | Group designated by requester | The group chosen in a specified `orgchart_group` field |
| > 0 (custom) | Admin-defined | Members of the linked portal groups |

---

## 4. Workflow Engine Behavior  [Code; core paths Tested]

This is the most important logic to preserve exactly.

1. **Submit:**  the record enters each attached form's workflow at `initialStepID`.  A `records_workflow_state` row is created per active step.  A `records_dependencies` row (`filled=0`) is created for each requirement on that step.
2. **Actionable check:**  a user can act if they satisfy any unfilled requirement on a current step, as a member, backup, chief, quadrad, designated person or group, or requester for -2.
3. **Apply action** (`POST formWorkflow/{id}/apply`):  logs to `action_history` with an optional comment.  Then:
   - The action's `fillDependency` value decides whether that requirement counts as satisfied.  Approve, Concur, Sign, and Submit fill it.  Defer, Disapprove, and Return to Requestor carry other values and route without filling.
   - **When all requirements on the step are filled,** or the action is `sendback`, the step is fulfilled (logged to `records_step_fulfillment` with time) and the route for (step, action) is followed.
   - **Next step 0** means resolved.  The record's workflow state is deleted.
   - **Same-step loop** (route back to the same step) fires events and resets that requirement.
   - **Parallel workflows:**  if two concurrent steps share a requirement, one is marked `blockingStepID` so the same person isn't asked twice.
   - Requirements for the next step are reset or created.
4. **Events run on the route:**  `std_email_notify_next_approver`, `std_email_notify_completed`, custom email events (each with To/Cc/notify-group settings and a template), and custom PHP events (for example `LeafSecure_Certified` writes a setting).
5. **Display conditions** on routes can hide action buttons.
6. **Digital signature:**  a step can require one.  The signature is stored with the signer's public key and the signed message (`signatures`).  Signing used a Java servlet or JNLP and later a browser extension (`servlets/`, `Digital_Signature/`).  [Code]
7. **Cancel:**  the requester can cancel before submission.  After submission, only admins can, and that's enforced [Tested].  Cancel notifies prior-step participants by email (can be suppressed in Mass Actions [Tested]).  Cancelled records can be restored.
8. **Change history:**  editing a field after submission writes `data_history` and appears in the workflow history view [Tested].
9. **Initiator change:**  admins can reassign the requester.  The Account Updater does this in bulk.

---

## 5. Functional Areas by User Role

### 5.1 Requester

- **Homepage** [Tested]:  configurable via the Site Designer (card layout, search options), quick search by record ID or text, advanced search builder, "show more" paging, sticky table header.
- **New Request** [Tested]:  pick service, title, priority, and one or more forms.  Only forms that are **available and have a workflow** appear.  Hidden or unpublished forms don't.
- **Fill and edit before submit** [Tested]:  section-by-section form, required-field enforcement, conditional show/hide of questions (if/then, including pre-filled values) [Tested], file uploads, org-chart pickers.
- **Parallel processing** [Tested]:  submit one form for many selected employees or groups, producing one request each.
- **Copy request** [Tested]:  allowed when the form is available or hidden, blocked when it's unpublished.
- **Print view / record page** [Tested]:  full read-only render, status, workflow position, comments, attachments, history, links in user content preserved.
- **Status, bookmarks, tags, tag cloud, notes** [Code].
- **Cancel** [Tested].

### 5.2 Approver

- **Inbox** [Tested]:  requests where the user holds an unfilled requirement.  Three views:  by form, by role (requirement), and combined across sites ("Combined Inbox," configured by an admin).  Columns can be customized at site level and per form [Tested].  Sensitive values are masked [Tested].
- **Take action** [Tested]:  action buttons with a comment, inline workflow form fields (step modules), internal-use forms.
- **Quick Review** [Tested]:  a grid of all records at a step, with a decision per row and bulk apply.
- **Propose Actions** [Tested]:  one person drafts decisions for many records, encodes them into a shareable link, and the approver opens it and applies them.
- **Backups:**  an approver's backup (from Nexus) sees and can act on their items [Code; Tested via membership].

### 5.3 Reporting and analysis

- **Report Builder** [Tested]:  choose forms, filter with a term builder, pick columns (fields, metadata, approval history, action history, resolver), reorder and rename columns, edit the report title, **edit cells in place**, **add rows** (create records from the grid), click through to records.  The share button creates a short link (`short_links`).  Hash characters and negative currency are handled.
- **Search** [Tested]:  basic and advanced, full text (MySQL FULLTEXT with boolean MATCH semantics [Tested:  apple/pear/orange cases]).
- **Data Visualizer, Timeline Explorer** (time spent per step, from `records_step_fulfillment`), **Data Dictionary**, **Unresolved Requests**, **Sitemap Search**, **Telemetry** (monthly summaries, storage use) [Code; links Tested].
- **Grid Splitter** (`LEAF_table_input_report`) [Inferred]:  breaks grid-field rows out into report rows.
- **Open reports** (`api/open`) [Code]:  stores a query or report behind a short ID for linking.
- **Large-query offload** [Code; Tested]:  queries judged large return HTTP 306 so an external process can run them (`process_query` table).

### 5.4 Site administrator (Admin Panel, all links Tested)

| Tool | What it does |
|---|---|
| **User Access** | Create groups, add members, import groups from Nexus or other LEAF sites, view group history, system-admin search [Tested] |
| **Service Chiefs** | Manage services, chiefs, and backups.  Sync from Nexus |
| **Workflow Editor** | Graphical (jsPlumb) editor:  create, rename, copy, and delete workflows.  Add steps and actions (routes), drag nodes, add requirements, read-only steps, email reminders by day, attach events, view history [Tested] |
| **Events Editor** | Create, edit, and delete custom email events with unique alphanumeric names and descriptions.  Reserved prefixes are rejected [Tested] |
| **Form Editor** (Vue) | Create forms, sections, questions, and sub-questions.  Formats, defaults, required, sensitive, conditions, advanced formatting, sort, archive and restore, delete (blocked if a workflow uses the field), import and export a form as JSON, internal-use forms, staples, privileges, need-to-know, destruction age [Tested] |
| **LEAF Library** | Browse the national form library, preview, and import into the site [Tested] |
| **Site Settings** | Title, subtitle, request label, time zone, site type, national linking [Tested] |
| **Template Editor** | Override any Smarty page template (for example `print_subindicators`) with history, diff, merge, and restore [Tested] |
| **Email Template Editor** | Edit To/Cc/Subject/Body for built-in and custom emails.  Variable picker, format validation, Ctrl+S, custom labels and restore [Tested] |
| **LEAF Programmer** (Applets) | Admin-authored custom report pages (HTML/JS) with file history and merge [Tested:  timestamp] |
| **File Manager** | Upload site files (images, scripts, `.mjs` allowed) [Tested] |
| **Import Spreadsheet** | Bulk-create records from a spreadsheet [Code] |
| **Mass Actions** | Filter records, then bulk cancel (with or without email), restore, or send email reminders [Tested] |
| **New Account Updater** | Swap one user for another across requests, employee fields, groups, and positions (for staff turnover) [Tested] |
| **Sitemap Editor** | Card-based navigation page linking related LEAF sites [Tested] |
| **Combined Inbox Editor** | Configure a multi-site inbox [Tested] |
| **Site Designer** (Vue) | Homepage and search layout as JSON settings [Code] |
| **Access Matrix, Disabled Fields, DB update, Sync Services** | Admin utilities [Code] |
| **Setup Quickstart** | Onboarding link [Tested:  link] |

### 5.5 Platform and national

- **LEAF Secure certification** [Tested:  justification length]:  a built-in form and workflow (workflow -1) that a site completes before handling sensitive data.  The `LeafSecure_Certified` event stamps the site.
- **Developer Console request** [Code]:  a built-in workflow (-2).  It presents the VA Rules of Behavior and grants access to the HTML/JS customization areas.
- **National Distribution** [Code]:  a primary site packages forms and workflows and pushes them to a test site, then to production subordinate sites.
- **Shared form library** served from a LEAF site mounted at `/LEAF/library`.

---

## 6. Nexus (Org Chart)

- **Employees** [Tested]:  name, phonetic name, username, domain, plus extensible data fields (photo, phone, email, room, and so on, defined as Nexus indicators), with history.  **Backups:**  who backs up whom, links in both directions, adding a backup [Tested].
- **Positions** [Tested]:  title, supervisor (hierarchy), FTE, occupant(s) with an acting flag, extensible fields (pay plan, PD number, classification).  Org chart navigator:  view, relocate cards, add a subordinate, remove a position [Tested].
- **Groups** [Tested]:  hierarchical, with positions and employees, a leader, and **tags** (`service`, `quadrad`, custom) in a tag hierarchy.  Tags drive portal services and quadrads.  Tag deletion [Tested].
- **Permissions:**  read/write/grant per object and per field, grantable to an employee, a position, or a group.
- **Directory sync:**  national employee search and import, Active Directory lookups, scheduled refresh and disable jobs, spreadsheet import, "setup medical center" bootstrap.
- **Report Programmer / templates:**  admin custom pages.  Filenames prefixed `LEAF_` are reserved [Tested].
- **FTE data** endpoints (`FTEdata/selecteeSheet`):  an HR-specific report [Code].

---

## 7. API Surface  [Code]

Both apps expose a RESTful-ish API at `/api/…` through a tiny router (`register('path/[digit]/[text]', fn)`).  JSON in and out.  POSTs are form-encoded and need `CSRFToken`.

| App | Routes | Main resources |
|---|---|---|
| Portal | about 295 | `form` (45), `formEditor` (39), `workflow` (55), `system` (25), `group` (16), `service` (13), `formStack`, `formWorkflow`, `inbox`, `emailTemplates`, `template(Editor/FileHistory)`, `applet`, `site`, `signature`, `note`, `open`, `telemetry`, `userActivity`, `converter`, `classicphonebook`, `iconPicker`, `simpledata`, `FTEdata`, `workflowRoute` |
| Nexus | about 120 | `employee`, `position`, `group`, `indicator`, `tag`, `national/employee`, `ad`, `system`, `platform`, `x` (experimental) |

### 7.1 The query language (`GET api/form/query?q=…`)  [Tested heavily]

This is the backbone of the inbox, reports, search, and mass actions, and any rewrite must offer an equivalent.

```json
{
  "terms": [ { "id": "stepID", "operator": "!=", "match": "resolved", "gate": "AND" },
             { "id": "data", "indicatorID": 12, "operator": "LIKE", "match": "foo*", "gate": "OR" } ],
  "joins": [ "service", "status", "categoryName", "action_history", "stepFulfillment",
             "recordResolutionData", "initiatorName", "unfilledDependencies", "destructionDate", ... ],
  "sort": { "column": "recordID", "direction": "DESC" },
  "getData": [ 12, 15 ],
  "limit": 1000, "limitOffset": 0
}
```

- **Term ids:**  `recordID(s)`, `serviceID`, `submitted`, `deleted`, `title`, `userID`, `dateInitiated`, `dateSubmitted`, `categoryID`, `stepID` (including `resolved`, `notResolved`, `actionable`, `destruction`), `data`, `dependencyID`, `stepAction`.
- **Operators:**  `= != < <= > >=`, `LIKE` and `NOT LIKE` (`*` wildcard), `MATCH`, `MATCH ALL`, `NOT MATCH` (full text).
- **Gates:**  AND / OR.
- **Response:**  a map of recordID → record (shape in `pkg/form/query/response.go`), with `s1` holding field data keyed `id<indicatorID>`.

---

## 8. Data Model Summary

**Portal (per tenant, 46 tables).**  Core:  `records`, `data`, `data_history`, `data_extended`, `indicators`, `categories`, `category_count`, `category_privs`, `category_staples`, `indicator_mask`.  Workflow:  `workflows`, `workflow_steps`, `workflow_routes`, `actions`, `dependencies`, `step_dependencies`, `dependency_privs`, `records_workflow_state`, `records_dependencies`, `records_step_fulfillment`, `action_history`, `approvals`, `route_events`, `events`, `step_modules`, `email_reminders`, `signatures`.  People:  `users`, `groups`, `services`, `service_chiefs`.  Other:  `notes`, `tags`, `email_templates`, `email_tracker`, `short_links`, `process_query`, `destruction_log`, `template_history_files`, `settings`, `sessions`, `sites`, `data_cache`, `data_action_log`, `data_log_items`.

**Nexus (per tenant, 27 tables).**  `employee`, `positions`, `groups`, plus `*_data`, `*_data_history`, and `*_privileges` for each.  Also `relation_position_employee`, `relation_group_position`, `relation_group_employee`, `relation_employee_backup`, `group_tags`, `position_tags`, `tag_hierarchy`, `indicators`, `indicator_privileges`, `categories`, `settings`, `sessions`, `cache`, and audit logs.

**Notable patterns:**

- **Entity-attribute-value storage** for both form data (`data` keyed by recordID, indicatorID, series) and Nexus attributes.
- **Unix integer timestamps.**
- Schema evolution through ordered SQL upgrade scripts:  127 for the portal and 42 for Nexus.

---

## 9. Background and Scheduled Work  [Code]

| Script | Job |
|---|---|
| `automatedEmailReminder(.php, VAPO)` | Send step reminders per `email_reminders` and `lastNotified` |
| `automatedDestruction.php` | Purge records older than the form's `destructionAge`.  Logged to `destruction_log` |
| `refreshOrgchartEmployees*`, `updateNationalOrgchartEmployees`, `disableNationalOrgchartEmployees`, `updateExistingDisabledEmployees` | Sync the local Nexus from the national directory and AD |
| `sync_services.php` | Rebuild portal services and chiefs from Nexus tags |
| `updateDatabase.php`, `leaf-scripts/updatedbvers.php` | Apply schema upgrades per tenant |
| `check_user_upload_sizes`, `update_AH_userMetadata`, `update_records_notes_dh_fields` | Maintenance and backfill |

---

## 10. Test Coverage Map

**Well covered:**  request lifecycle, form editor, workflow editor and events, email templates, inbox customization, report builder, need-to-know and write access rules, the query language (including full text and large queries), mass actions, cancel, account updater, Nexus employees, backups, and org chart edits.

**Thin or absent:**  digital signatures, national distribution, LEAF Secure end to end, Data Visualizer, Timeline Explorer, Telemetry, Import Spreadsheet, Site Designer, Grid Splitter, Combined Inbox data correctness, automated destruction, reminder scheduling, and directory sync.

The `lifecycleSimpleTravel` spec is the best single end-to-end narrative:  build a workflow, build a form, submit, approve from the inbox, verify status, and find the request in the Report Builder.

---

## 11. Observations That Matter for a Rewrite

1. **The real product is the workflow engine plus the query language.**  Everything else is UI on top.  The engine's semantics (all-requirements-filled, routes by action, special requirement types, parallel-workflow blocking, sendback, same-step loops) are subtle and sparsely documented.  They should be pinned with characterization tests before anything is replaced.
2. **Customer-authored code is a first-class feature.**  That includes field `html`/`htmlPrint`, step `jsSrc`, template overrides, Programmer applets, File Manager scripts, and custom PHP events.  A rewrite has to decide whether to support, sandbox, or replace that.  It's the biggest compatibility decision, and the main security exposure.
3. **Tenancy is database-per-site, routed by path,** with a shared code mount.  Hundreds of tenants means migrations, backups, and cross-site features (combined inbox, library, national distribution, group import) all have to work across that model.
4. **Identity is entirely external** (domain, PIV, cookie broker), and the org chart doubles as the user directory.  The rewrite needs a clean identity boundary.  Entra ID / OIDC already exists in the stack.
5. **EAV storage plus MySQL FULLTEXT** carry search and reporting.  A dedicated search and reporting path would remove most of the "large query" workarounds.
6. **The front end is split across three generations:**  Smarty plus jQuery, jsPlumb, and Vue 3 islands.
7. **Repo hygiene:**  compiled templates, test upload files, and dev TLS keys and secrets are tracked in git.  The tracked secrets are dev-only, 7-character values.
8. **Redirect handling:**  the base64 `r=` redirect pattern is used across the auth entry points.  There were security branches on this (open-redirect fixes), so treat it as a known weak spot.

---

## 12. Raw Action List (Input for Job Discovery)

These are verbs the system performs, without grouping, as raw material for the TCA "finding the jobs" conversation:

- Resolve the tenant from a URL.
- Authenticate an identity asserted by a proxy, card, or cookie.
- Provision a user from the national directory.
- Look up an employee, position, or group.
- Resolve a requirement to its current set of people (chief, quadrad, designated person or group, backups).
- Define a form, field, and conditions.
- Validate and save field data.
- Version field history.
- Mask sensitive data.
- Create a record.
- Submit a record into its workflows.
- Compute who can act.
- Apply an action.
- Evaluate routes.
- Detect parallel-step conflicts.
- Fire route events.
- Render and send an email.
- Schedule and send reminders.
- Capture and verify a digital signature.
- Cancel or restore a record.
- Reassign users in bulk.
- Execute a record query.
- Search full text.
- Build and save a report.
- Shorten a link.
- Compute step timing.
- Compute telemetry.
- Import or export a form package.
- Distribute packages to subordinate sites.
- Serve the form library.
- Store and serve uploaded files.
- Store, version, and serve customer templates and scripts.
- Run customer-defined events.
- Purge records past retention.
- Sync the directory.
- Sync services from tags.
- Migrate tenant schemas.
- Audit everything.

---

## 13. Open Questions for You

1. **Audience:**  is the rewrite for the VA, or a general-purpose product that drops the VA-specific parts (PIV, national directory, quadrads, FTE)?
2. **Customer code:**  keep, sandbox, or replace the custom HTML/JS, templates, applets, and PHP events?
3. **Tenancy:**  keep database-per-site, move to shared schema with tenant IDs, or a hybrid?
4. **Compatibility:**  does it need to read existing LEAF databases, or keep form and workflow export compatibility, or is it a clean break?
5. **Which features are actually used?**  If you remember usage patterns (for example, how many sites used parallel workflows, digital signatures, or national distribution), that would decide what to drop.
