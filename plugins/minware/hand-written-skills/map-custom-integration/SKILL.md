---
name: map-custom-integration
description: "Map a custom integration's uploaded records (CSV, JSON or JSONL from a customer's own system) onto minware's ticket tables with the minware MCP tools: create the integration, upload records, inspect fields, read the mapping guide, preview, save, read back and revert. Use when someone wants to bring tickets, projects, work orders or people from a system minware has no built-in integration for into minware, or to change or undo such a mapping."
---

# Map a custom integration

Walk the user through mapping a custom integration's records onto minware's ticket tables, using
the minware MCP tools. Tools are named by bare name. Make one configuration change at a time and
check it before the next.

## Access

- If `get_skill` is missing, the minware connector is not connected. Ask the user to connect it
  (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork: the plugin's Connectors tab), then
  stop.
- If `get_skill` is present but `create_update_custom_integration` or `get_custom_integration` is
  not, the account is not offered custom integration setup. These tools are offered only to
  minware superadmins for now, and later to organization owners. Tell the user and stop.

## Procedure

1. **Find an existing integration.** Call `list_integrations`. A custom entry has
   `kind: customIntegration` and a `customIntegrationId`. Reuse one if the user means it.
2. **Create or update it.** Call `create_update_custom_integration` with:
   - `integrationId`: omit to create; pass it to update. An update keeps exactly the streams and
     fields you send, so send the existing ones (with their `id`s) along with any change.
   - `name` (required to create), optional `description`.
   - `streamFieldName`: the record field whose value says which stream a record belongs to
     (required with more than one stream). Each record's top-level value, cast to text, selects
     the stream whose `streamFieldValue` equals it; a record without the field stays in the
     stream `all`.
   - `idProperties`: the record field combined into the row id. Use exactly one field.
   - `streams` (at least one): each has `name` (a lowercase letter first, then letters and digits
     only, so `workorders`, not `work_order`), `streamFieldValue`, and optionally `fields`
     (`name`, `minql`, `aliasName`, `convertType`).
   The result gives `outcome` (`created` or `updated`), the integration and its `streamTaggingRule`.
3. **Upload records.** Use the `upload` object from `get_custom_integration`:
   `POST <origin>/api/org/<orgId>/customIntegration/<integrationId>/upload`, body the raw file
   (not multipart), query `fileType` (`csv`, `json` or `jsonl`; required for json and jsonl),
   `dataTimestamp` and `filename`. The header is `Authorization: Bearer <API key>`, where the key
   is created by an organization owner with the Upload data scope. The MCP's own credential does
   not work here unless it is such a key. The object includes a curl example. Every record must carry the
   `streamFieldName` field set to one stream's `streamFieldValue`. Prefer JSON or JSONL: only
   JSON uploads are sampled in the next step. The response is `{ success: true, rowsLoaded }`.
   Ask the user to run the upload, or run it if they give you a key.
4. **Inspect.** Call `get_custom_integration` with `integrationId` and `sampleRecordsPerStream`
   (0 to 20, default 5) to see field names and types per stream. A CSV-only integration returns a
   note and no records. When a mapping exists it also returns `mapping`, `mappingStatus`
   (`state`, `errors`) and `previousMappings`.
5. **Read the guide.** Call `get_minql_reference` with `objectTypes: ["customIntegrationMapping"]`.
   It is the source for every property not covered below.
6. **Write the mapping.** Start from the guide's worked example (projects, work orders and
   people from one integration) and adapt its field names to the sampled records.
7. **Preview.** Call `run_minql_relation` with the required `relation` and `dateRange`, and
   `configOverride.customIntegrationMappings`, a list of `{ integrationId, mapping }` entries.
   Query the table the mapping maps into: `tickets.ticket` for a ticket mapping, `tickets.person`
   or `tickets.project` for those tables, or the generic namespace table. Use a small relation
   that selects the mapped properties, so problems show: a null person or project is an
   unresolved link, a null date is a failed cast, and duplicate rows are an id collision. The
   preview is for superadmins only, and is refused with `output: file` and for an integration
   with no upload. The integration must be enabled; a disabled or minware-managed integration is
   refused. Fix the mapping and preview again.
8. **Save.** Call `set_custom_integration_mapping` with `integrationId` and `mapping` (the body
   without `id` or `integrationId`; if sent they are overwritten). The integration must be
   enabled; a disabled or minware-managed integration is refused. When a mapping is saved, it is first run over all of the
   integration's records; a failure is reported and nothing is saved. If the answer starts
   "Nothing was saved because the mapping is not valid:", each following line is `path: message`;
   fix each and save again. The result is `{ outcome, mapping }` with outcome `created`,
   `updated`, `removed` or `notFound`. The returned `mapping` includes the ids.
9. **Read back.** Call `get_custom_integration` and check `mappingStatus.state` is `active`.
   Other states: `none`, `inactive`, `failing` (read `errors`), `managedByMinware`.
10. **Revert or remove.** `previousMappings` is newest first (each entry has `mapping`,
    `changedAt` and `changedByUserId`) and its first entry is the current mapping. To revert, pass
    `previousMappings[1].mapping` (or an older entry's) to `set_custom_integration_mapping`;
    entry 0 is what is saved now, and setting it changes nothing. To remove the mapping, pass `mapping: null`.

## Mapping conventions

The mapping has `ticketMapping` with lists `sprint`, `project`, `board`, `teammember`, `ticket`,
`person` and `team`. Each entry needs `sourceTableName`; a `project` entry also needs `name`. Several entries in one list are unioned:
make sure they do not contain duplicate object ids.

- `key`: shown to people and matched against ticket keys in commits and branches.
- `created`: the creation date; lead time uses it.
- `status` is the displayed workflow status. `statusCategory` must be exactly `'To Do'`,
  `'In Progress'` or `'Done'`; anything else counts as neither started nor done.
  `statusCategoryColor` is `'blue-gray'`, `'yellow'` or `'green'`.
- `assignee` and `creator` hold the mapped id of a person row, so map a `ticketMapping.person`
  table for any person link. A person needs `name` (required) and may have `email`; set
  `isNotPerson` to the boolean `true` for bots, service accounts and groups. An id no row has
  resolves to null without a warning.
- `level0parent` is the ticket at hierarchy level 0 that a ticket is or sits under: a standard
  ticket carries its own id, a subtask its parent's id, an epic null. `level1parent` is the epic:
  an epic carries its own id, tickets under it the epic's.
- A work order links to its project through `project` (projects mapped in
  `ticketMapping.project`) or through `level1parent` (projects mapped as epic-level tickets in
  `ticketMapping.ticket`).
- Ids: a record's id comes from the integration's `idProperties`. One property gives that field's
  text, several give JSON array text, none gives `filename|row_number`. Use one. Records lacking
  the id field all get `'none'` and collapse into one object. A link expression gives the target
  row's id, and the target table must be in the mapping.
- On a `ticketMapping.ticket` entry, put `{ "fromName": "key", "toName": "key" }` in
  `idProperties`.
- Read a field of the entry's own stream with `<stream>.get('field')`.

## Recurring uploads

For ongoing data, the customer's own systems send files to the same upload endpoint, with an API
key that has the Upload data scope.
