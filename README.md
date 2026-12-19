# AI Provider Diagnostics

**1.0.0 stable · build 2026121901 · tool_slaidiag · GPL v3 or later**

A teacher can generate text but cannot find the image option. Which setting should you check first? Open **Site administration → Plugins → Admin tools → AI Provider Diagnostics** with your own site administrator account. Choose **An option is missing**, select **Generate image** and click **Check settings**. Expand **Provider routes** to see what Moodle can use and which settings need attention.

This free tool checks Moodle’s native AI subsystem locally. You can use it without a Solutto account, subscription, API key for the tool or additional plugins. It sends no prompts, performs no connectivity test and makes no automatic changes. Normal AI use elsewhere in Moodle is subject to your provider’s terms.

- [Administrator manual with screenshots](docs/administrator.md)
- [Support desk guide and incident template](docs/support.md)

## Install

Use the same `slaidiag` ZIP on Moodle 4.5, 5.0, 5.1, 5.2 and 5.3. Upload it through **Site administration → Plugins → Install plugins**, or extract the directory into the appropriate web root and finish the upgrade through Notifications.

| Moodle | Directory relative to the Moodle source tree |
| --- | --- |
| 4.5 and 5.0 | `admin/tool/slaidiag` |
| 5.1 through 5.3 | `public/admin/tool/slaidiag` |

The Marketplace installer contains the English source strings. Spanish, Portuguese and French translations are maintained separately for submission to Moodle’s AMOS translation system. Until a translation reaches your Moodle language pack, missing strings appear in English. See the [translation files](translations/lang) and [report an issue](https://github.com/Solutto-Consulting/moodle-slaidiag-support/issues). Do not post credentials, logs or site reports in a public issue.

To upgrade from the release candidate, back up the site and replace the plugin directory with the stable package. Complete the Moodle upgrade and purge caches. The plugin has no schema or data migration.

## Scope

Provider settings, action switches, TinyMCE integration, supported course and activity controls, one role at a time, optional grouped recent attempts and local comparison of two configuration reports. A configured route does not establish connectivity, model access, credit or a specific person’s permissions. The [manual](docs/administrator.md) lists providers and differences across Moodle versions.

The plugin has no database tables, scheduled tasks, advertising, analytics or external subscription checks. It uses short-lived download confirmations in the Moodle session. Reports can reveal the components installed on a site. Review them before sharing.

## Translations and support

The [Spanish](translations/lang/es/tool_slaidiag.php), [Portuguese](translations/lang/pt/tool_slaidiag.php) and [French](translations/lang/fr/tool_slaidiag.php) files contain 186 strings each. They are translation sources for AMOS. To use them locally, download the individual file for your installed language. Keep its name as `tool_slaidiag.php`. Open **Site administration → Language → Language customisation** and choose that language. Back up existing customisations before importing the file. Review local overrides when an updated official language pack becomes available. See [MoodleDocs](https://docs.moodle.org/502/en/Language_customisation).

Use the public issue tracker for reproducible bugs and feature requests. Include your Moodle and plugin versions, a short set of steps using fictitious data, the expected result and what you observed. For a suspected security issue, contact the maintainer privately at gilson.rincon@soluttoconsulting.com.

## Credits and licence

Developed, documented and reviewed by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>. See [COPYING.txt](COPYING.txt). Moodle™ is a trademark of Moodle Pty Ltd. This independent plugin has no affiliation with Moodle Pty Ltd.
