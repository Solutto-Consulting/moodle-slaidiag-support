# AI Provider Diagnostics · Support desk guide

**Version 1.0.0 · Solutto Consulting LLC**

A teacher can describe the problem without sharing a prompt, a student’s identity or an API key. Use the following template in the campus support channel. Choose **I don’t know** wherever appropriate.

## Incident template

| Question | Options |
| --- | --- |
| What were you trying to do? | Generate text · Generate image · Summarise text · Explain text · I don’t know |
| Where? | Text editor · Course assistance · I don’t know |
| What happened? | An option is missing · A request failed · Intermittent failure · I don’t know |
| Where does it happen? | One activity · One course · Several courses · I don’t know |
| What still works? | Text · Images · Summaries · Explanations · Nothing observed · I don’t know |
| Any recent change? | Update · Course settings · Provider · Role · I don’t know |
| Did you see a code? | 401 · 403 · 404 · 429 · 5xx · Connection failed · Timeout · I don’t know |

**Example.** “I can generate text in the editor, but the image option is missing in one activity. We updated Moodle yesterday. I did not see an error code.”

Leave out names, course links, prompts, responses, raw errors, traces, screenshots and credentials. If the administrator needs the exact activity, follow the campus’s private identification procedure. This tool does not receive or forward tickets.

## Triage for site administrators

1. Choose the matching symptom and action. If the action is unknown, choose a location. Keep **All providers** selected.
2. For a localised issue, select the course, activity and one relevant role. Compare a second activity where the action works.
3. If submission fails, record the selected signal separately from observations in **Recent AI attempts**. Do not attribute a group of attempts to a person.
4. Change only a control you are authorised to change. Run **Check again** with the same selection. Record the remaining findings.
5. Share only a reviewed TXT summary or JSON snapshot through an approved channel. Both exclude the course, role and recent attempts. Keep those findings separate.

**Example reply.** “The course permits AI. The activity restricts summaries for this page. I’ve asked the course owner whether that restriction is intentional. The provider connection remains untested.”

[Administrator manual](administrator.md) · [Plugin overview](../README.md)

Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>.
