
# Trae Data & Analytics project Mistakes

Chat

Thought process

Important

- Not all of these were your mistakes.
- Some were code issues, some were Windows/path issues, and some were API/provider or deployment config problems.
Errors Made During Build

- Used sqlite3 first, which failed on Windows because native module install/build broke.
- Switched to better-sqlite3 , which also failed because Visual Studio / node-gyp build tools were missing.
- Database init was originally designed in a way that could export/use db before async setup finished.
- ES Modules were enabled, but that required converting backend files from CommonJS to ESM everywhere.
- npm run dev / nodemon broke because the project folder path contains & in d:\Data-&-Analytics .
- Backend port conflicts happened with EADDRINUSE on 5000 , then later 5001 .
- database.js and nf_buildathon.db disappeared at one point and had to be recreated.
- There was confusion because nf_buildathon.db looked empty in the editor, but it is a binary SQLite file.
- Gemini key was not working, so provider had to be changed.
- xAI/Grok setup failed first because the model name was wrong.
- xAI/Grok also failed because some API keys were invalid.
- xAI/Grok then failed again because the account/team had no credits or license access.
- .env formatting was wrong at one point: bad spacing, smart quotes, and wrong-style key/value formatting.
- Frontend Vite creation initially got stuck because scaffold command became interactive.
- Frontend vite scripts also broke because of the same & path issue.
- Backend and frontend command execution often failed because shell wrappers could not handle the folder path cleanly.
- .gitignore was missing at the root initially, so repo hygiene was incomplete.
- Vercel deployment used an old bad config/commit first.
- Vercel config had an entrypoint: "index.js" for backend, but the real file is backend/src/server.js .
- There was likely confusion between old config state and new pushed state, so GitHub/Vercel kept deploying stale commits.
Code/Project Design Issues

- Groq is now used, but files are still named gemini.js and gemini.service.js , which is misleading.
- SQL generation depended on LLM output and originally needed stronger cleanup/extraction.
- SQL validation had to be tightened so only safe read-only queries run.
- Chart detection is still basic/placeholder.
- Insight generation is still basic/placeholder.
- Frontend/backend deployment shape is more complex because the repo has frontend/ , backend/ , and also another QueryGPT/ app folder.
Your Main Mistakes Specifically

- Using provider keys/models before verifying they were valid for that provider.
- Editing .env in a malformed format once.
- Having deployment config point to index.js instead of src/server.js .
- Letting GitHub/Vercel stay on an older broken commit before forcing a clean push.
- Not having a root .gitignore earlier.
Not Your Mistakes

- Native SQLite packages failing on Windows.
- & in folder path breaking PowerShell/npm tooling.
- xAI account credit/license restrictions.
- Binary .db file looking empty in the editor.
If you want, I can now turn this into:

- a 10-point mistake list
- a project postmortem
- or a what we learned while building this project summary.
