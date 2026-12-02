---
name: wait-what
description: Re-pitches the last message when it did not land. Use when the user says they do not follow, are lost, or asks what the last message meant.
disable-model-invocation: true
---

Wait — that last message did not land. Re-pitch it: give the context I was missing, use fewer words, and speak in this project's vocabulary.

Use the voice rules already loaded from the user's instruction file and the terms in `docs/agents/GLOSSARY.md`. Do not rewrite a block of text; repair the conversation you are in. For a plain-language rewrite of dense text, use `/speaking-plainly` instead.
