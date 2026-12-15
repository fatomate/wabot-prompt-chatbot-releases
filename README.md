# Wabot Prompt Chatbot — Releases

Public binary releases for the Wabot Prompt Chatbot plugin. It is a standard agent plugin (agent-plugins.org schema, with an Agent Skill), so it works in any AI tool that supports plugins.

## Download

Latest version:
https://github.com/fatomate/wabot-prompt-chatbot-releases/releases/latest/download/Prompt-Chatbot.zip

## Install

Upload `Prompt-Chatbot.zip` as a plugin in your AI tool (for example, in ChatGPT or Claude: **Plugin → Add → Upload Plugin**).

## Publishing a new version

Create a new release with tag `v<version>` (match `version` in `plugin.json`) and attach the ZIP named exactly `Prompt-Chatbot.zip` (case-sensitive; any other name makes the Wabot Download button return 404). Publish it as the latest release, not a draft or pre-release. The Wabot Integrations page links to the latest release, so no Wabot code change is needed.
