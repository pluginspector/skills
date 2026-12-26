# PluginSpector skills

Check agent skills, plugins and MCP servers before you install them.

```sh
npx skills add pluginspector/skills
```

The skill runs [PluginSpector](https://github.com/pluginspector/pluginspector), a free, open-source
security scanner. It reads plugin files and never runs them.

| Skill | What it does |
|---|---|
| [plugin-security-scan](skills/plugin-security-scan/SKILL.md) | Scans a skill, plugin or MCP server before it is installed, and explains the result. |

After each PluginSpector release, change the version in `SKILL.md` to the new one.

License: Apache-2.0
