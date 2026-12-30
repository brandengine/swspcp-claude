# SWSPCP Site Guide for Claude

A Claude plugin with one skill. It helps SWSPCP office staff understand wetlandcert.org and its review portal, and write replies about it. It is text only: it has no connectors or scripts, sends no data anywhere, and can't see the site or any record.

## Install (once)

Button names in the Claude app may be worded a little differently from these.

1. Go to claude.ai/customize/plugins, or open **Customize**, then **Plugins**, in the Claude app on your computer.
2. Select **Add**, then **Add marketplace**.
3. Choose **Add from a repository** and enter this repository's address.
4. Turn on **Sync automatically** for it.
5. Find **SWSPCP Site Guide** and select **Install**.

Then ask Claude a question about the site, in the way you normally would.

## Update it (Brand Engine)

1. Edit the files in `plugins/swspcp-site-guide/skills/swspcp-site-guide/`.
2. Raise `version` in `plugins/swspcp-site-guide/.claude-plugin/plugin.json`. Do this every time, or installed copies may stay on the old version.
3. Change the "Checked against the site" date in `SKILL.md`, but only after a real check.
4. Run `grep -rn "CHECK" plugins/`. Nothing should be left before a release.
5. Run `claude plugin validate .`, then push.

This repository can be read by anyone. Never add names of members or applicants, application numbers, private email addresses, passwords, code or security details.
