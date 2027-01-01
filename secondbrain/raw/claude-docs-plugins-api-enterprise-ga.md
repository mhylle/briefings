---
source_url: https://platform.claude.com/docs/en/manage-claude/plugins-api
fetched: 2027-01-01
author: "Anthropic (Claude Platform Docs)"
title: "Plugins API"
lead_from: search
---

> Out of beta since 14 Dec 2026 (Claude Platform release notes): the `ce-plugins-2026-09-01` beta header is no longer required, and `content_scan.reason` values now use underscores (e.g. `credential_exposure`). Saved copy covers the overview, scopes, key concepts (versions, pins, installation settings, content scanning, reach) and example workflows; the per-endpoint API reference that follows on the live page (multi-language code samples) was left out.

# Plugins API

Inventory and manage the plugins in your Claude Enterprise organization: upload plugins and versions, choose the version members are served, control who can use each plugin, download plugin files for review, and validate a marketplace before you connect it.

The Plugins API lets you do the following:

- Inventory the plugins in your Claude Enterprise organization

- Publish plugins and new versions from your own pipelines

- Choose which version members are served

- Control who can use each plugin

- Download plugin files for review

- Check a Git marketplace before you connect it

For plugin usage reporting (which plugins and skills members use, and how often), see Analytics APIs.


Enterprise Admin API key required
These endpoints require an Enterprise Admin API key. GET endpoints accept the read:plugins scope, and POST and DELETE endpoints accept the write:plugins scope. Some endpoints also accept other scopes: see Scopes.

The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations or to organizations with HIPAA readiness enabled.

## Endpoints

The API exposes 18 endpoints across five resources:

ResourceEndpoints
Plugins: list the plugins in the organization, upload a new one, look one up, choose the version members are served (roll back or promote), delete oneGET /v1/organizations/pluginsPOST /v1/organizations/pluginsGET /v1/organizations/plugins/{plugin_id}POST /v1/organizations/plugins/{plugin_id}DELETE /v1/organizations/plugins/{plugin_id}
Plugin versions: list a plugin’s version history, upload a new version, look one up, download a version’s filesGET /v1/organizations/plugins/{plugin_id}/versionsPOST /v1/organizations/plugins/{plugin_id}/versionsGET /v1/organizations/plugins/{plugin_id}/versions/{version}GET /v1/organizations/plugins/{plugin_id}/versions/{version}/content
Installation settings: read who can use an organization-owned plugin, set it for the whole organization or for one group, remove either settingGET /v1/organizations/plugins/{plugin_id}/installation_settingsPOST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}
Shares: read who a member has shared their own plugin with (read-only)GET /v1/organizations/plugins/{plugin_id}/shares
Plugin marketplaces: find a marketplace’s ID, look one up, set the default installation setting for its plugins, check marketplace content before connecting itGET /v1/organizations/plugin_marketplacesGET /v1/organizations/plugin_marketplaces/{marketplace_id}POST /v1/organizations/plugin_marketplaces/{marketplace_id}POST /v1/organizations/plugin_marketplaces/validate_repositoryPOST /v1/organizations/plugin_marketplaces/validate_archive

Plugins that Anthropic publishes are not inventoried; their usage is reported by the Analytics APIs. Marketplaces are created, connected to repositories, and deleted in claude.ai, not through this API.

Members and administrators can add plugins in claude.ai, so the inventory might list plugins that none of your pipelines created.

## Prerequisites

- Your organization must be on a Claude Enterprise plan.

- Your primary owner creates an Enterprise Admin API key on the API settings page in claude.ai (API under Organization settings). See Create a key for a Claude Enterprise organization. The key needs the read:plugins scope, the write:plugins scope, or both. Two other scopes also allow reads: see Scopes.

- Without the SDK or the CLI, a request carries the x-api-key and anthropic-version: 2026-10-21 headers. A request with a JSON body also carries content-type: application/json. For the anthropic-version header’s values, see API versions.

The SDK exposes these endpoints under client.organizationclient.Organizationclient.organization()$client->organization, and the ant CLI under ant organization; they send the anthropic-version header for you. The examples on this page read the Enterprise Admin API key from the ANTHROPIC_API_KEY environment variable. Where the SDK or the CLI fetches more pages for you, limitLimit.limit() sets the page size, not the total (see Pagination).

A request that sends the beta header anthropic-beta: ce-plugins-2026-09-01 gets content_scan.reason values with hyphens in place of underscores, such as credential-exposure for credential_exposure. Some releases of the SDK and the ant CLI send this header for you. An upgrade to a release that does not send it changes the values you get.

API keys belong to the organization and keep working after the person who created them leaves. Do not share them or check them into source control.

## Quick start

List the plugins in your organization’s own marketplaces, newest first:

cURLCLIPythonTypeScriptC#GoJavaPHPRubyRustPython

```
curl "https://api.anthropic.com/v1/organizations/plugins?owner_type=organization&limit=20" \
 -H "x-api-key: $ANTHROPIC_API_KEY" \
 -H "anthropic-version: 2026-10-21"
```

```
ant organization:plugins list --owner-type organization --limit 20
```

```
client = anthropic.Anthropic()

plugins = client.organization.plugins.list(owner_type="organization", limit=20)

# Automatically fetches more pages as needed.
for plugin in plugins:
 print(f"{plugin.id}: {plugin.name}")
```

```
const client = new Anthropic();

const plugins = await client.organization.plugins.list({
 owner_type: "organization",
 limit: 20
});

for await (const plugin of plugins) {
 console.log(`${plugin.id}: ${plugin.name}`);
}
```

```
using Anthropic.Models.Organization.Plugins;

AnthropicClient client = new();

var page = await client.Organization.Plugins.List(
 new() { OwnerType = PluginOwnerType.Organization, Limit = 20 }
);

await foreach (var plugin in page.Paginate())
{
 Console.WriteLine($"{plugin.ID}: {plugin.Name}");
}
```

```
client := anthropic.NewClient()

plugins := client.Organization.Plugins.ListAutoPaging(context.Background(), anthropic.OrganizationPluginListParams{
 OwnerType: anthropic.PluginOwnerTypeOrganization,
 Limit: anthropic.Int(20),
})

for plugins.Next() {
 plugin := plugins.Current()
 fmt.Printf("%s: %s\n", plugin.ID, plugin.Name)
}
if err := plugins.Err(); err != nil {
 log.Fatal(err)
}
```

```
import com.anthropic.models.organization.plugins.PluginOwnerType;
import com.anthropic.models.organization.plugins.PluginListParams;

void main() {
 AnthropicClient client = AnthropicOkHttpClient.fromEnv();

 var params = PluginListParams.builder()
 .ownerType(PluginOwnerType.ORGANIZATION)
 .limit(20)
 .build();
 var plugins = client.organization().plugins().list(params);

 for (var plugin : plugins.autoPager()) {
 IO.println(plugin.id() + ": " + plugin.name());
 }
}
```

```
use Anthropic\Organization\Plugins\PluginOwnerType;
// ...

$client = new Client();

$plugins = $client->organization->plugins->list(
 limit: 20,
 ownerType: PluginOwnerType::ORGANIZATION,
);

// Only this page; for the next, call list() again with page: $plugins->nextPage.
foreach ($plugins->getItems() as $plugin) {
 echo "{$plugin->id}: {$plugin->name}\n";
}
```

```
client = Anthropic::Client.new

page = client.organization.plugins.list(owner_type: :organization, limit: 20)

page.auto_paging_each do |plugin|
 puts "#{plugin.id}: #{plugin.name}"
end
```

```
// cargo add anthropic --features admin
use anthropic::types::organization::plugins::{PluginListParams, PluginOwnerType};

let client = anthropic::Client::from_env()?;

let params = PluginListParams::new()
 .owner_type(PluginOwnerType::Organization)
 .limit(20);
let mut plugins = client.organization().plugins().list(params).auto_pager();

// Automatically fetches more pages as needed.
while let Some(plugin) = plugins.try_next().await? {
 println!("{}: {}", plugin.id, plugin.name);
}
```

```
{
 "data": [
 {
 "type": "plugin",
 "id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
 "name": "sales-toolkit",
 "display_name": "Sales Toolkit",
 "description": "Account research and call prep for the sales team.",
 "served_version_id": "pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
 "served_version_pinned": true,
 "latest_version_id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
 "manifest_version": "1.4.0",
 "owner": { "type": "organization" },
 "marketplace_id": "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
 "created_by": { "type": "api_actor", "api_key_id": "apikey_01Nq9vN6rT2zH7uW4bX5mR8s" },
 "organization_installation_preference": "available",
 "organization_installation_preference_inherited": true,
 "content_scan": { "status": "completed", "assessment": "pass", "reason": null },
 "components": [
 {
 "type": "skill",
 "name": "account-research",
 "description": "Researches a customer account before a call."
 },
 { "type": "mcp_server", "name": "crm", "description": null }
 ],
 "reach": "remote",
 "created_at": "2026-09-01T17:04:11Z",
 "updated_at": "2026-09-15T14:12:30Z"
 }
 ],
 "next_page": "page_xK9f2LqT7vNw3pRzBd8sHy"
}
```



In this example the plugin is pinned to an earlier version: a newer version (latest_version_id) is stored but not served.

## Scopes

ScopeGrants
read:pluginsEvery GET endpoint on this page, including archive downloads, plus marketplace validation.
write:pluginsEvery POST and DELETE endpoint on this page: create a plugin, create a version, change the served version, delete a plugin, set and remove installation settings, and set a marketplace’s default, plus marketplace validation. It does not grant reads.
read:org_auditA read-only scope for security-audit integrations: every GET endpoint on this page, including archive downloads, plus the User management and Compliance API read endpoints. It does not grant marketplace validation or any write.
read:compliance_org_dataThe Compliance API’s scope for organization metadata (names, types, roles, and groups) and effective settings. Grants every GET endpoint on this page while the Compliance API is on, so a Compliance Access Key can read plugins without a second key. It does not grant marketplace validation or any write.

A key can carry several scopes. An integration that uploads a plugin and then reads it back needs both read:plugins and write:plugins. Wherever this page says an endpoint requires the read:plugins scope, a key with read:org_audit or read:compliance_org_data works too.

While the Compliance API is off, a GET request returns 400 if the key has read:compliance_org_data but neither read:plugins nor read:org_audit. A key with no organization of its own gets 404 instead (see Reading another organization under the same parent).

### Access to members’ plugin files

Each of these read scopes can download the files of plugins in members’ personal marketplaces: read:plugins, read:org_audit, and read:compliance_org_data. That includes files that claude.ai’s admin settings do not show. A read:org_audit or read:compliance_org_data key bound to your parent organization can do this in any organization under it that has access to this API. To do so, pass organization_id (see Reading another organization under the same parent). The Compliance API Activity Feed can record these downloads, but a record is not guaranteed (see Download a version’s files).

### Reading another organization under the same parent

read:plugins and write:plugins keys read and write only the organization they were created in. Some companies have several Claude organizations linked under one parent organization. A read:org_audit or read:compliance_org_data key created for all linked organizations can also read any linked organization that has access to this API. To create such a key with read:compliance_org_data, see Keys under Centralized Management on the Admin API keys and tokens page.

To read a linked organization, pass its ID in the organization_id query parameter on any GET endpoint on this page. The ID is the organization UUID shown in claude.ai’s settings (its org_-prefixed form is accepted too). Without the parameter, the key reads the organization it was created in. A key with no organization of its own must always pass organization_id. Writes do not accept organization_id.

A 404 means the named organization is not under the key’s parent or the API is not available to it. A key that can’t read linked organizations also gets 404 if it names an organization other than its own. A key with no organization of its own gets 404 on every request while the Compliance API is off. A value that is not a UUID or org_ ID returns 400.

## Key concepts

### Plugins and components

A plugin is a package that extends Claude for your organization’s members. It contains any combination of these components:

ComponentWhat it is
SkillInstructions and files that Claude loads when a task calls for it.
CommandA saved prompt a member runs by typing / followed by the command’s name.
AgentA helper assistant with its own instructions, to which Claude can hand part of a task.
HookAn action that runs automatically when an event occurs in a session, such as before Claude uses a tool.
MCP serverA connection from Claude to tools and data in another system (Model Context Protocol).
CLIA command-line program that the plugin lets Claude run.

Each plugin has a name that is unique within its marketplace. For how to package a plugin, see Upload requirements.

### Marketplaces

A marketplace is a container of plugins. Each marketplace has an owner and a source.

- Owner. The organization owns its marketplaces. Each member can also have personal marketplaces.

- Source. manual means plugins are uploaded, in claude.ai or, for an organization marketplace, through this API. github, gitlab, and public_git mean plugins are synchronized from a Git repository the owner connected. Nothing can be uploaded to a synchronized marketplace, and this API cannot delete its plugins, because the next synchronization would undo either change. Change the repository instead.

Your organization’s library marketplace is the organization-owned manual marketplace that uploads go to when you do not name a marketplace. It is created the first time something is uploaded to it.

### Organization-owned and member-owned plugins

A plugin’s owner.type says whose marketplace it lives in:

- organization: you can manage it through this API, except that a plugin in a marketplace synchronized from Git cannot receive uploads or be deleted here. Its installation settings say who can use it.

- user: it lives in one member’s personal marketplace. You can read its details and download its files. You can delete it if its marketplace is manual. Uploading versions and choosing the served version return 403. Its shares say who can use it, and only the member manages them, in claude.ai.

Removing a member from the organization does not remove their plugins. They stay in the inventory under the member’s user_id, and the owner_user_id filter still finds them. You can therefore review and remove a departed member’s content. These plugins can stay in the inventory after the member’s account is deleted, so do not rely on that deletion to remove them.

### Versions and the served version

Every upload creates a new, immutable version, whether it comes from this API, from claude.ai, or from a Git synchronization. A plugin has two pointers to its versions:

- latest_version_id: the newest version

- served_version_id: the version members are served

By default, served_version_pinnedservedVersionPinnedServedVersionPinned is false: the served version normally follows the newest one. When content scanning is on, an unpinned plugin serves a new version according to its source:

- Uploaded through this API: It is normally served at once.

- Saved in claude.ai or stored by a Git synchronization: It might wait for its content scan: it is stored, and the served version does not change. Otherwise, it is served at once.

- Published into the plugin by a member or an administrator: It is served and pinned when the publish goes through (see Plugin pins).

A version that is served at once can leave members without the plugin during its scan and after a failed one (see Content scanning).

On a pinned plugin, a version saved in claude.ai can wait too. While a version waits, the two pointers differ, and these rules apply:

- While scanning is on, it is served only when its content_scancontentScanContentScan reads completed with pass or warn. It is then normally served without anyone choosing it.

- It might never be served, for example when the scan fails or an upload cancels the wait. Do not poll for the pointers to match.

- The plugin’s content_scancontentScanContentScan does not describe it, and storing it might not change the plugin’s updated_atupdatedAtUpdatedAt. Read the version itself, which is normally the newest one (see Get a version).

The rules in this section describe organization-owned plugins. A member-owned plugin’s served version is controlled by its owner in claude.ai.

#### Pins

A plugin becomes pinned to a version (served_version_pinned: true) in any of these ways:

- You choose the version with POST /v1/organizations/plugins/{plugin_id}.

- An administrator chooses the version in claude.ai.

- A member or an administrator publishes the version into the plugin, and the publish goes through.

A plugin stays pinned permanently: it cannot be unpinned. Any of these actions can pin it again later, to the same version or to another one.

While a plugin is pinned, a new version from this API or from a Git synchronization is stored and advances latest_version_id. It is not served until someone chooses it.

The table shows what happens to a version that an administrator saves in claude.ai. The result depends on where the pin was last set and on the plugin’s newest version before the save.

Where the pin was last setThe plugin’s newest version before the saveThe version saved in claude.ai
Through this APIAny versionIs stored and is not served until someone chooses it.
In claude.aiThe served version or a waiting versionMight become the served version without anyone choosing it. served_version_pinned stays true.
In claude.aiAnother version (for example, an upload of yours that is not served yet)Is stored and is not served until someone chooses it.

Treat a pin that was set through this API before November 8, 2026, as set in claude.ai. To replace it, use this API to set the version you want served.

No field shows where the pin was last set. If your pipeline should determine what is served, set the served version through this API on every run. Send the request with the version you want served, even if that version is already served. Each successful request sets the pin through this API again and cancels any wait.

A pin lets a release pipeline upload each build, test it, and then promote it. For the steps, see Publish each build from a release pipeline.

To roll back, set served_version_id to an earlier version. Roll forward the same way.

### Installation settings

Installation settings determine who can use an organization-owned plugin. Each setting has one of four values, carried in the fields named installation_preference (and, on the plugin and marketplace objects, organization_installation_preference and default_installation_preference):

ValueMembers see
requiredThe plugin is installed and cannot be removed.
auto_installThe plugin is installed and can be removed.
availableThe plugin can be installed on request.
not_availableThe plugin is hidden.

A plugin can hold an organization-wide setting and one setting for each group (the role-based access control groups managed in User management). A member gets a value by these rules:

- The organization-wide value is the plugin’s own organization-wide setting if it has one, otherwise its marketplace’s default, otherwise not_available. The plugin reports this value in organization_installation_preference, with organization_installation_preference_inherited: true while it comes from the marketplace default.

- A member who belongs to no group holding a setting for the plugin gets the organization-wide value.

- A member who belongs to one or more groups holding a setting gets the most permissive of those groups’ settings instead, ranked required, auto_install, available, not_available.

A group’s setting replaces the organization-wide value for its members; it does not add to it. For example, if the organization-wide value is required and the Pilot group holds available, Pilot members get available. When you move a plugin from a pilot group to the whole organization, set the organization-wide value and then remove the group’s setting. Setting the organization-wide value stops the plugin from inheriting its marketplace default; removing the organization-wide setting returns the plugin to that default.

A plugin created through this API starts with no settings of its own, so it inherits its marketplace’s default: not_available unless someone has set a default. Deleting a group removes its settings from every plugin.

### Shares

Shares determine who can use a member-owned plugin. The owner shares it in claude.ai with every member, with a group, or with named members. This API lists shares but cannot change them.

If your organization has turned off a kind of sharing in its claude.ai settings, shares of that kind still appear in the list but give no one access while that setting is off; the list itself does not show whether it is.

### Content scanning

Content scanning is an organization setting in claude.ai. When it is on, newly stored versions are scanned (claude.ai exempts some) and the result is reported in content_scan. A version that was not scanned has content_scan: null. For example, it might have been stored before scanning was turned on. Scanning is not offered to organizations that use customer-managed encryption keys or zero data retention.

While scanning is on, a version’s content_scan determines whether members can get the plugin while that version is served. It also determines what a request to make that version the served version returns.

The version’s content_scanDoes the scan withhold the plugin from members?Request to change the served version to this one
null (the version was never scanned)NoAllowed
status is completed and assessment is pass or warnNoAllowed
status is processingYesReturns 409 scan_pending
status is completed and assessment is fail or unknownYesReturns 400 scan_failed
status is errored and reason is not scan_unavailableYesReturns 400 scan_failed
status is errored and reason is scan_unavailableThe response does not show thisChecks the scan again, and the result determines the response. Returns 503 if the result is still unavailable or 400 scan_failed if the scan could not run.

When the scan withholds a plugin, an earlier version is not served instead. Members also need the plugin to be available to them (see Installation settings). For what each field means, see the content_scan object. For what to do next, see If the scan blocks a version.

A version you upload through this API never waits for its content scan. The scan runs in the background, and you read the version to see its result. When the upload becomes the served version, members lose the plugin until its content_scan reads completed with pass or warn. To keep members on the current version while a new one is scanned, pin the plugin first. A pin cannot be undone (see Pins).

When your upload becomes the served version, it also cancels any wait (see Versions and the served version). The version that was waiting is then served only if someone chooses it.

The plugin object shows only its served version’s scan. To see a waiting version’s scan, read the version (see Get a version).

#### Failed scans allowed in claude.ai

In claude.ai, organization owners can allow a version whose scan failed. So can members whose custom role can manage Libraries. This API can then report that scan as completed with warn and the failed scan’s reason. While it does, the rules for warn apply: the version can be served to members, and you can make it the served version. Nothing in the response shows that it was allowed, so a warn is either a warning or a failed scan that was allowed. Allowing a version whose scan reads warn does not change its content_scan. When a version stops being allowed, this API reports the verdict of its newest completed scan. A served version whose scan then reads fail or unknown is withheld from members.

### Reach

reach summarizes, in one value, how far a version reaches on members’ machines and beyond:

ValueMeaning
remoteDeclares an MCP server, a CLI, or something that counts as one, whatever else it declares.
privilegedIs not remote, but meets at least one condition in the list after this table, or the server could not rule one out.
containedIs neither remote nor privileged. Typically, a plugin that holds only skills, commands, and agents, with no file that meets one of those conditions.

A privileged version meets at least one of these conditions, or the server could not rule one out:

- It declares a hook of any type, even one that posts to a URL (see the Claude Code hooks reference).

- It declares a monitor (a background command that keeps running during a session). A monitors/monitors.json file counts as one.

- It declares an LSP (Language Server Protocol) server. A .lsp.json file at the plugin’s root counts as one.

- It declares a workflow (a script that Claude Code can run). Any file in a workflows/ folder at the plugin’s root counts as one.

- It declares settings that the plugin applies to the member’s app.

- It contains a Markdown file whose frontmatter pre-approves tools (allowed-tools). The file can be a skill, a command, or any other Markdown file. An allowed-tools value does not count if it is empty or if it lists one or more of AskUserQuestion, TodoWrite, and ToolSearch and nothing else.

- One of its skills or commands contains the syntax for a shell command below its frontmatter. Claude Code can run such a command before it sends the text to Claude (see Inject dynamic context in the Claude Code documentation). Text that an argument or a plugin option can turn into such a command counts too.

Any of these that runs or takes effect does so where the member’s session runs. That can be the member’s own computer. From there, some can still send data elsewhere, as a hook that posts to a URL does.

reach counts everything that the version declares. That includes monitors, LSP servers, workflows, and app settings, which components does not list. A version with an empty components list can therefore still be privileged. Such a version can also be remote if something else it declares makes it remote.

reach can be null for these versions:

- A version stored before components were recorded

- A version whose reach could not be determined because one of its skills’ SKILL.md or one of its command files could not be read

A version that declares an MCP server or a CLI is remote even if a SKILL.md or command file could not be read. Under today’s rules, a version with an unreadable SKILL.md or command file is never contained: if it is not remote, it is null or privileged. Treat null as unclassified, not as contained.

The server normally works out the value when a version is stored, under the rules of that time. An older version’s value can therefore understate its reach.

## Example workflows

### Publish each build from a release pipeline

Upload every tagged build from CI and let the pipeline determine when a build is served. The plugin must be organization-owned and in a manual marketplace, because a marketplace synchronized from Git accepts no uploads. The key needs the read:plugins and write:plugins scopes.

This workflow has a one-time setup and then steps for each new build. Where you start depends on the plugin:

- A new plugin: Start at step 1 of the setup.

- An existing plugin in a manual marketplace, pinned or not: Decide on the version you want served (see List a plugin’s versions) and keep its ID. Then start at step 3 of the setup.

The setup and the steps for each new build check a version’s scan in the same way. Read the version with GET /v1/organizations/plugins/{plugin_id}/versions/{version}. If its content_scan is not null, read the version again every 30 seconds until content_scan.status is no longer processing. Most scans complete in about 1–2 minutes. This API sets no time limit, so stop after a limit of your own, such as 15 minutes.

Set up the plugin once:

- 
1

### Find the marketplace
Find the marketplace to upload into with GET /v1/organizations/plugin_marketplaces?owner_type=organization&source=manual. Pass its ID as marketplace_id in step 2. To use the library marketplace, omit marketplace_id.
- 
2

### Create the plugin
Create the plugin from your first build with POST /v1/organizations/plugins. Your first build becomes the served version. It is the version you want served, so keep its ID. The response’s latest_version_id is that ID. If the request returns a 5xx or its response is lost, see If an upload fails before you send it again.
- 
3

### Check the scan of the version you want served
Check the scan of the version you want served. Then, act on the result:

- content_scan is null: The version was not scanned, so there is nothing to check. Go on to step 4.

- completed with pass or warn: Go on to step 4.

- Any other result: Follow If the scan blocks a version before you go on.

- 
4

### Pin the plugin
To keep members on one version while each new build is checked, pin the plugin. A plugin cannot be unpinned, so every later build you want served must be promoted. Set served_version_id to the version you want served, even if that version is already served. Keep that version’s ID. If the plugin is already pinned, this request sets the pin through this API, no matter how it was set before (see Pins). After the pin is set, each upload is stored without being served.

Then follow these steps for each new build:

- 
1

### Upload the build
Record the plugin’s latest_version_id. Then, upload a version with POST /v1/organizations/plugins/{plugin_id}/versions. If the upload returns a 5xx or its response is lost, see If an upload fails before you send it again.
- 
2

### Check the new version’s scan
Check the new version’s scan. Then, act on the result:

- content_scan is null: There is no scan to check, so you can promote the build.

- completed with pass or warn: You can promote the build.

- Any other result: Do not promote the build in this run. Keep the version’s ID and follow If the scan blocks a version.

Go on to the next step even if you do not promote the build.
- 
3

### Set the served version
To promote the build, send POST /v1/organizations/plugins/{plugin_id} with {"served_version_id": "<the new version's ID>"}. To roll back, send an earlier version’s ID the same way. If a run promotes no build, still send the request. Send it with the version you want served, even if that version is already served. Keep the ID of each version you set. Your pipeline needs it when a run promotes no build. Do not take that ID from served_version_id, which might name a version saved in claude.ai. Each successful request sets the pin through this API again and cancels any wait (see Change the served version).

The pin always holds back your own uploads. It does not always hold back a version that an administrator saves in claude.ai. Pins explains when such a version can become the served version and what to do about it.

Serving a version does not make the plugin available to members. A plugin created through this API inherits its marketplace’s default, which is not_available unless someone has set one (see Installation settings).

### Roll a plugin out to a pilot group, then to everyone

- 

Look up the pilot group’s ID with GET /v1/organizations/rbac_groups. That call needs the read:rbac_groups scope (see Groups and roles in User management). The next steps need write:plugins, which acts only on the organization its key was created in, so in an enterprise with several linked organizations, create one key in the organization that holds the plugin and give it both scopes, or use a second key created there for those steps.

- 

Give the group its own setting, for example auto_install, with POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}, where {target} is the group’s rbac_group_ ID, while the organization-wide value stays not_available. Only the group’s members get the plugin.

- 

When the pilot ends, set the organization-wide value with the following call, then remove the group’s setting so the group follows the organization again. Setting the organization-wide value stops the plugin from inheriting its marketplace default; removing the organization-wide setting later returns the plugin to that default.

cURLCLIPythonTypeScriptC#GoJavaPHPRubyRustPython

```
curl -X POST "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/installation_settings/organization" \
 -H "content-type: application/json" \
 -H "x-api-key: $ANTHROPIC_API_KEY" \
 -H "anthropic-version: 2026-10-21" \
 -d '{"installation_preference": "required"}'
```

```
ant organization:plugins:installation-settings update \
 --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
 --target organization \
 --installation-preference required
```

```
client = anthropic.Anthropic()

setting = client.organization.plugins.installation_settings.update(
 "organization",
 plugin_id="plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
 installation_preference="required",
)

print(f"plugin_id: {setting.plugin_id}")
print(f"installation_preference: {setting.installation_preference}")
```

```
const client = new Anthropic();

const setting = await client.organization.plugins.installationSettings.update("organization", {
 plugin_id: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
 installation_preference: "required"
});

console.log(`plugin_id: ${setting.plugin_id}`);
console.log(`installation_preference: ${setting.installation_preference}`);
```

```
using Anthropic.Models.Organization.Plugins;

AnthropicClient client = new();

var setting = await client.Organization.Plugins.InstallationSettings.Update(
 "organization",
 new()
 {
 PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
 InstallationPreference = PluginInstallationPreference.Required,
 }
);

Console.WriteLine($"plugin_id: {setting.PluginID}");
Console.WriteLine($"installation_preference: {setting.InstallationPreference.Raw()}");
```

```
client := anthropic.NewClient()

setting, err := client.Organization.Plugins.InstallationSettings.Update(
 context.Background(),
 "organization",
 anthropic.OrganizationPluginInstallationSettingUpdateParams{
 PluginID: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
 InstallationPreference: anthropic.PluginInstallationPreferenceRequired,
 },
)
if err != nil {
 log.Fatal(err)
}

fmt.Printf("plugin_id: %s\n", setting.PluginID)
fmt.Printf("installation_preference: %s\n", setting.InstallationPreference)
```

```
import com.anthropic.models.organization.plugins.PluginInstallationPreference;
import com.anthropic.models.organization.plugins.installationsettings.InstallationSettingUpdateParams;

void main() {
 AnthropicClient client = AnthropicOkHttpClient.fromEnv();

 var params = InstallationSettingUpdateParams.builder()
 .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
 .installationPreference(PluginInstallationPreference.REQUIRED)
 .build();
 var setting = client.organization().plugins().installationSettings()
 .update("organization", params);

 IO.println("plugin_id: " + setting.pluginId());
 IO.println("installation_preference: " + setting.installationPreference().asString());
}
```

```
use Anthropic\Organization\Plugins\PluginInstallationPreference;
// ...

$client = new Client();

$setting = $client->organization->plugins->installationSettings->update(
 target: 'organization',
 pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
 installationPreference: PluginInstallationPreference::REQUIRED,
);

echo "plugin_id: {$setting->pluginID}\n";
echo "installation_preference: {$setting->installationPreference}\n";
```

```
client = Anthropic::Client.new

plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
setting = client.organization.plugins.installation_settings.update(
 "organization",
 plugin_id: plugin_id,
 installation_preference: :required
)

puts "plugin_id: #{setting.plugin_id}"
puts "installation_preference: #{setting.installation_preference}"
```

```
use anthropic::types::organization::plugins::{
 PluginInstallationPreference, installation_settings::InstallationSettingUpdateParams,
};

let client = anthropic::Client::from_env()?;

let params = InstallationSettingUpdateParams::builder()
 .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
 .target("organization")
 .installation_preference(PluginInstallationPreference::Required)
 .build();
let setting = client
 .organization()
 .plugins()
 .installation_settings()
 .update(params)
 .await?;

println!("plugin_id: {}", setting.plugin_id);
println!(
 "installation_preference: {}",
 setting.installation_preference
);
```

Then remove the group’s setting with DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}, where {target} is the group’s ID. A group’s setting replaces the organization-wide value for its members rather than adding to it, so a leftover group setting of available would keep those members on available.

### Keep a security inventory in sync

To find and download the plugins that need a security review, run these steps as a nightly job:

- 
1

### List every plugin
Page through GET /v1/organizations/plugins?limit=100 until next_page is null (see Pagination). Read each plugin’s reach and content_scan from that list.
Do this for every plugin on every run. updated_at normally tells you which plugins have new content or a new served version since the last run. It can miss these changes:

- A change to content_scan alone: This change does not move updated_at. One example is a verdict that arrives later.

- A waiting version: A waiting version (see Versions and the served version) moves updated_at when it becomes the served version. It does not necessarily move updated_at when it is stored. To notice one, compare latest_version_id with the value from your last run.

- A removed plugin: A plugin disappears without an event when a Git synchronization or an account deletion removes it. The full list is what shows that it is gone.

- 
2

### Flag plugins for review
Flag each plugin that meets any of these tests:

- Its reach is remote. For example, it declares an MCP server or a CLI.

- Its content_scan.assessment is warn, fail, or unknown. A warn can also be a failed scan that was allowed in claude.ai. Leave warn out only if you accept every failed scan that is allowed there.

- Its content_scan.status is errored, so it has no assessment (see If the scan ends in an error). A null reason stays while the compliance configuration that prevented the scan is in place, so this test flags it on every run.

For a stricter job, add one or both of these tests:

- Its reach is anything other than contained (see Reach). This test adds privileged, null (unclassified), and any value added later.

- Its content_scan or its content_scan.assessment is null, so no completed scan is reported. Where content scanning is off, this test can flag every plugin.

The tests in this step have three limits:

- The tests on reach read the stored value. For an older version, that value can understate its reach (see Reach).

- reach and content_scan describe the served version. To also check a newer version that is not served, list the plugin’s versions when latest_version_id differs from served_version_id (see List a plugin’s versions).

- If every scanned plugin in a response reads scan_unavailable, results might be unavailable. Skip the tests on content_scan for those plugins in this run. Do not count the result as a change in step 3. Flag a plugin that reads this way when others do not or that does so in several runs in a row.

- 
3

### Download the flagged versions
For each flagged plugin, download the served version’s archive for review with GET /v1/organizations/plugins/{plugin_id}/versions/{served_version_id}/content (see Download a version’s files). Also download any unserved version that meets one of the tests you use in step 2. Use that version’s ID in place of {served_version_id}.
A version’s files never change. You can skip a version that you have already reviewed unless its content_scan has changed since then.
- 
4

### Take a plugin away from members if you need to
To take a plugin away from members while you review it, see Delete a plugin. That section has two options: a reversible one for organization-owned plugins and a permanent one.

