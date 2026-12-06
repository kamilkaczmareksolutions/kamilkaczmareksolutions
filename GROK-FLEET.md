# How I build with Grok

I am Kamil, and I build production AI systems for sales and marketing teams. I run that work on Grok Bot and on Grok Build cloud agents. I would use Grok Ultra to build and test on Grok models, and to send the Grok team feedback from this fleet.

## The fleet

I run about 50 specialized Grok Bots. Daily work covers research, routines, and routine dispatch, plus repository watch, security problems, and pull requests. Recruiting, personal finance, training, and diet belong to this fleet.

Git is the only source of truth for each bot. Grok Build cloud agents do the heavy code work. They use `grok-4.7` and `composer-2.5`, and they load the pstack skill set.

No bot sends anything on my behalf unless I approve that send.

## Public work

These five repositories are public.

- [Polish MCP servers](https://github.com/kamilkaczmareksolutions/polish-mcp-servers). The server gives an MCP client Polish public data: statutes, court judgments, company registers, tenders, building permits, and electricity prices. The tool list needs no token. A real run needs an Apify token.
- [Agent PR triage](https://github.com/kamilkaczmareksolutions/agent-pr-triage). This GitHub Action reads a pull request. It decides whether a coding agent wrote it, and whether a person should read the diff line by line. It applies one label and one short comment, or it leaves the pull request alone. It does not call a model.
- [Agent transcript secrets](https://github.com/kamilkaczmareksolutions/agent-transcript-secrets). The tool finds API keys, tokens, and passwords in local AI agent transcripts and settings. It prints a masked report and can redact files before a commit. It does not open a network connection.
- [Cursor workspace migration](https://github.com/kamilkaczmareksolutions/cursor-workspace-migration). On Windows, the tool moves or renames a Cursor project folder and keeps Agent chat history, thread titles, and transcripts.
- [AI conversation engine](https://github.com/kamilkaczmareksolutions/ai-conversation-engine-showcase). This public project card describes an engine that answers from a knowledge base, books meetings, and hands the conversation to a person. The engine runs on Messenger and on web chat. The engine code is private.

## Profile

- [Portfolio](https://kamilkaczmareksolutions.com)
- [GitHub profile](https://github.com/kamilkaczmareksolutions)
