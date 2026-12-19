# AI Provider Diagnostics · Administrator manual

**Version 1.0.0 · Moodle 4.5 and 5.0–5.3 · Solutto Consulting LLC**

A teacher can generate text in the editor. The image option is missing. Start with the action that failed and keep the provider filter on **All providers**. In the example below, an OpenAI component has image generation turned off. The text action still works locally. The next step is to review that action’s settings.

![Generate image is blocked because the action is turned off in the OpenAI component.](screenshots/missing-image.png)

All examples use a synthetic site. The tool reads configuration on demand. It cannot test a connection, validate a key, query a balance, detect a remote outage or determine which model a provider will accept.

## 1. Install and open the tool

1. Back up the Moodle code, data directory and database together. Trial the plugin on a staging copy first.
2. Sign in with your own site administrator account. Open **Site administration → Plugins → Install plugins** and upload the ZIP. Check that the component is `tool_slaidiag`. If your site restricts browser installation, use the directory shown below.
3. Complete the installation in **Site administration → Notifications**. For command-line installation, run `php admin/cli/upgrade.php` from the Moodle source root as the web server account.
4. Open **Site administration → Plugins → Admin tools → AI Provider Diagnostics**. You can also search site administration for the plugin name. There is no setup wizard. A course manager, a role with delegated configuration rights, a switched role or a login-as session cannot open the tool.
5. Check that the version at the top matches the site. Select **Provider components** to see which integrations were recognised. The first visit needs no AI traffic and no additional API key.

| Series | Manual installation directory | Local checks available |
| --- | --- | --- |
| 4.5.x | `admin/tool/slaidiag` | Provider components, text, image, summary, placement, TinyMCE and role |
| 5.0.x | `admin/tool/slaidiag` | Adds ordered provider instances and Explain text |
| 5.1.x | `public/admin/tool/slaidiag` | Adds course and activity AI controls |
| 5.2.x | `public/admin/tool/slaidiag` | Adds native Gemini and Amazon Bedrock |
| 5.3.x | `public/admin/tool/slaidiag` | Adds Anthropic |

The same ZIP covers these five series. Use a Moodle release maintained for your environment. Compatibility with the tool does not extend Moodle’s security support. The Marketplace ZIP includes English. Spanish, Portuguese and French translations are prepared separately for AMOS. Install and update the relevant Moodle language pack. Until translated strings are available in that pack, Moodle displays English. See the [support repository](https://github.com/Solutto-Consulting/moodle-slaidiag-support) for the translation files. The comparisons require JavaScript. The main checks, preview and downloads work without it.

![Moodle 4.5 offers three actions and uses components without instance numbers.](screenshots/overview-45.png)

## 2. Read the overview

The page shows native actions grouped by their location. Choose an action or select a location if the person reporting the problem does not know the exact action. **View all actions** returns to the full inventory. Expand **Provider routes** to read each reason and the suggested check. With a keyboard, press Tab to focus a summary, then Enter or Space to expand it.

![Moodle 5.3 shows four actions, one action to review and one blocked route.](screenshots/overview.png)

| Result | How to use it |
| --- | --- |
| Configured | At least one route has the required local settings. Check the intended context, editor and field next. |
| Blocked | Read the shared reason and the individual provider routes. A disabled backup may be intentional. |
| Restricted in this context | A course, activity or role prevents the selected action even if a site route exists. Check the highlighted control. |
| Unverified or partial coverage | A setting, provider build, placement or ordering rule could not be evaluated reliably. Inspect the native configuration before drawing conclusions. |

**Actions to review** counts affected actions. **Blocked routes** counts individual blocked provider paths. A course restriction can leave the first count at one and the second at zero. A healthy alternative can keep the action configured even when another route is blocked.

The provider filter changes the detail you see. The action status still includes all providers. In Moodle 5.x the numbers show the current order across the site. They are temporary positions. A candidate passes Moodle’s local eligibility checks, but the tool may still flag a missing action setting. An attempt can move on to a different provider. An OpenAI component may point to a compatible third-party service.

### Provider coverage

| Component | Series | Checks that matter |
| --- | --- | --- |
| OpenAI | All five | Credentials, action switches, model and endpoint. Moodle 4.5.0 also requires an organisation ID. |
| Azure AI | All five | Credentials and endpoint together, deployment and API version per action. |
| Ollama | 5.0 onward | Service address and model. Image generation is outside this connector’s action set. |
| DeepSeek | 5.1 onward | Key, model and endpoint for text actions. |
| Gemini | 5.2 onward in core | Key, model and endpoint. Earlier series require a recognised community build. |
| Amazon Bedrock | 5.2 onward | Credential pair, model and region. |
| Anthropic | 5.3 | Key and effective text settings, including processor defaults where available. |

Before removing a community provider, review and remove its instances through Moodle where applicable. In our Moodle 5.0.0 test, uninstalling the connector first left a reference to the removed class. The tool reported partial coverage and left that reference untouched.

The optional community Gemini checks cover build `2026080300` on 4.5 and build `2026080400` on 5.0 and 5.1. A different build or modified provider files can produce partial coverage. No provider plugin is bundled. Opening the native settings page for a third-party provider can trigger that provider’s own model discovery. The diagnostics page avoids loading those settings forms.

## 3. Investigate a missing option

1. Select **An option is missing**, choose the action and click **Check settings**.
2. For the text editor, check TinyMCE, its AI plugin, the editor placement and the placement’s action switch. For course assistance, check the course assistance placement and try a supported activity page.
3. Expand **Provider routes**. Use **Open settings** to review the affected control in Moodle. If the campus intentionally restricted the action, keep that restriction.
4. If the local route is configured, confirm the person uses TinyMCE. For images, try an HTML field that allows files or external references. For assistance, check visibility on the activity page.
5. After an authorised change, return to the same selection and click **Check again**. Verify that the relevant reason has disappeared. Any remaining reason needs its own review.

## 4. Check one course, activity and role

Select **Only in one course or activity**, or tick **Check a course, activity or role** to keep another symptom. Choose the action and submit. Select the course, using the previous or next course buttons if necessary, and click **Check again**. Now choose an activity and an optional role. Submit again.

![The course and Teacher role allow summarisation. The Incident response activity restricts it.](screenshots/activity.png)

In this example, **Review activity settings** leads to the control worth checking first. The course permits AI and the selected role has permission. Leave the provider credentials alone. If a course blocks AI, that shared restriction takes precedence over activity checks. A Moodle activity with no stored action list can inherit the course’s behaviour.

On 4.5 and 5.0 the tool checks the role in the chosen context and explains the absence of course and activity switches. **Prevent** can be overridden lower in the hierarchy. **Prohibit** cannot. An ungranted permission differs from both. The tool never selects a person, looks up enrolment or determines whether someone accepted the AI policy. Use **Change course** if an activity has moved or the course selection becomes stale.

## 5. Investigate a failed request

Select **A request failed**, choose the action and submit. Pick the **Reported signal** and click **Check again**. The code is a statement from the administrator. It does not come from a new test request.

![A reported 429 prompts a review of local limits before provider frequency and quota.](screenshots/failed.png)

| Signal | Start here |
| --- | --- |
| 401 | Check authentication, project or organisation and any origin restrictions. A configured key can still be rejected. |
| 403 or 404 | Check access, resource, deployment, endpoint and API version with the account owner. |
| 429 | Review Moodle user and site limits, then provider rate, credit and spending limits. Instances of one component may share a counter. |
| 5xx, connection failure or timeout | Ask the infrastructure team to check service availability and outbound policy. Avoid repeated requests. |
| Unknown | Compare actions and locations. On Moodle 5.x, consult the native AI usage report if authorised. |

### Review a sample of existing attempts

Open **Recent AI attempts**, read the privacy notice and select **Check recent attempts**. This is the only operation that requests the sample. The tool takes the latest 200 site attempts by record order, then keeps entries from the last 24 hours. A further record signals that the sample was capped. An older entry in the sample is never replaced.

![Two groups of six synthetic attempts. Text generation has two failures and summarisation has none.](screenshots/recent.png)

Groups need at least five recognised attempts for one provider component and action. Missing groups can reflect limited data. Moodle 4.5.0–4.5.2 can log translated provider names that do not match the supported English labels. Counts are attempts, and a single request can involve more than one attempt. A small group can still reveal patterns. The tool does not read AI messages, names or replies for this view. It never exports these counts.

## 6. Share and compare reports

Open **Preview support report**. The TXT file is a short support summary. The JSON file is a machine-readable configuration snapshot. Both cover the whole site, regardless of the screen filters. They omit keys, model values, URLs, instance names and database identifiers, course, activity, role, reported signals and recent attempts.

![The preview separates the readable summary from the JSON used for comparison.](screenshots/report.png)

Review the files before sharing them. They can reveal which technologies the site uses. Each download button is valid once, in the same session, for five minutes. The server checks the current configuration before delivery. If the content changes, reopen the preview. Store downloads in an approved location and delete them under your organisation’s retention policy.

1. Before a change, download **JSON** and name the file locally so you recognise the site and occasion.
2. Repeat after the change. Open **Compare reports**, select the two files in chronological order, confirm they came from the same site and click **Compare reports**.
3. Read the **All providers** row first. Then look for a change within a specific component. In this example the site gained an image generation route. Reordering instances alone does not identify a new or lost instance.

![The comparison shows a configured image generation route gained after enabling the action.](screenshots/comparison.png)

The browser compares schema 2 reports in memory. It never uploads the files. Each must contain at most 2,000 routes and fit within 1 MiB. For other formats, sizes or a browser with JavaScript disabled, compare the summaries manually. Incomplete coverage, newly introduced actions and different Gemini origins limit comparison. An unchanged report cannot verify that a model, credential or service stayed the same.

## 7. Upgrade, remove and recover

Use a staging copy for core upgrades. Keep the plugin under the new web root when moving from Moodle 5.0 or earlier to 5.1 or later. Take a report first, follow the [Moodle upgrade procedure](https://docs.moodle.org/503/en/Upgrading) for the target version and compare a fresh report afterwards.

**Community Gemini migration.** In the 4.5.17 to 5.3.2 lab upgrade, Moodle retained the older Gemini credential setting without creating a native Gemini instance. This occurred with and without this tool installed. Check for a native instance, configure it through Moodle if needed, and have the credential owner review any legacy key under site policy. Do not overlay community code on the native provider. AI Provider Diagnostics never transfers or removes provider credentials.

To remove the tool, open **Site administration → Plugins → Plugins overview**, find **AI Provider Diagnostics**, select **Uninstall** and follow Moodle’s instructions to remove the plugin directory. There are no plugin-owned tables or scheduled tasks. Removing the plugin leaves Moodle’s AI logs, provider configuration and copies of downloaded reports under their respective owners’ control. If a wider upgrade must be reversed, restore the matching code, database and data directory together.

[Support desk guide](support.md) · [Plugin overview](../README.md)

Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>.
