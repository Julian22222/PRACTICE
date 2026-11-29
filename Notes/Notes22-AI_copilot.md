# 🗒️ VS code copilot useful commands

- Inline Chat (Ctrl+I ) asks Copilot directly in the editor/code at your cursor position.
- Give Copilot context. attach the file which needs to be amended. Rather than saying "fix my code", say which feature is broken, what you expected to happen, and what actually happened.

### ❓ How to create copilot-instruction file

ASK LLM:
i am making a project that uses Next.js and Nest.js as separate folders with GitHub Copilot, and want you to make a copilot-instructions.md file I can help guide it. Ask me a series of questions,one ata time,about the project,styling,file structure and coding preferences and then make the file for me.

# 🤖 AI agent modes

- Agent (building and modifying applications).
- Ask (do not change any files- for understanding and learning)
- Plan -> type in the chat: /plan (creates a plan before implementation). Plan mode is particularly useful when you want Copilot to understand a task before implementing it. Copilot should investigate your project and produce a plan. You can review the plan, correct it, and ask questions before moving to implementation. Why this is useful: You avoid allowing AI to immediately change several files before you understand what it intends to do, avoiding to get no needed result.

🗺️ **Plan → Agent → Test → Review**

# AI copilot commands

- refactor the code

#### ✅ Plan questions:

- Explain what you want to build. Ask Copilot to inspect the existing application and produce an implementation plan. Check the proposed files, database changes, architecture and implementation steps.Ask questions and make corrections.
- Examine the existing architecture. Before creating a plan. Follow the project's conventions.

- I want to add user authentication to my application.

Users should be able to:

- Register an account.
- Log in.
- Log out.
- Reset their password.

First, analyse my existing project.
Create an implementation plan.
Identify which files need to be created or modified.
Explain the database changes required.
Do not implement anything yet.

#### ✅ Agent

Use Agent after Plan!!!

You give Copilot a task, and it can:

- Inspect your project.
- Read relevant files.
- Create new files.
- Modify existing files.
- Run terminal commands.
- Run tests.
- Investigate errors.
- Make corrections.
- Work across multiple files.

//Example:
🔥 Implement the authentication feature according to the approved plan. Ask Copilot to implement the approved plan. Specify which Skills and project instructions it should follow.

🔥 Before making changes:

- Review the existing architecture.
- Follow the existing coding conventions.
- Reuse existing components where possible.

#### ✅ Ask question:

- Ask Copilot to analyse the project structure, explain the architecture and identify important files.
- What each folder does.
- Explain what this function does.
- Why am I getting this error?
- Explain how authentication works in this project.
- What happens when a user clicks this button?
- Explain this code line by line.
- Where the application starts.
- Which files handle the database.
- How the frontend communicates with the backend.

# 👀 Skills vs copilot custom instructions

Don’t confuse skills with .github/copilot-instructions.md or AGENTS.md. Those files hold rules that apply to everything (coding standards, project conventions). Skills are for specific tasks that only load when needed. Since you work in TypeScript, a good first step is adding a short copilot-instructions.md stating your stack (Next.js, NestJS, PostgreSQL, testing approach), so Copilot’s suggestions fit your project from the start.

- Good Practice: to have copilot-instructions.md in the root of each project: .github/copilot-instructions.md and Skill.md
- Keep copilot-instructions.md short and concrete - it always on, It holds the rules that should apply to every request. General instructions that should apply to the whole project

# 🔫 Skills and how to use them

A Skill is essentially a reusable set of instructions that teaches your AI agent how to perform a particular task. Instead of explaining your preferred workflow every time.
SKILL is basically a task you repeat often – that you can use as a template. only when you notice yourself repeating a prompt.

After you created a Skill Copilot can use it when:

- relevant or
- use it manually by typing: /skillName
- or you can ask Copilot: Use the react-development skill to implement a reusable navigation component.
- type: /skills (will show the all skills list and other options)

For example, you could have skills for:

- documentation (Write technical documentation and useful README files for your projects)
- project-analysis (Understand and analysing an existing codebase and architecture, Identifying architectural weaknesses, Use professional software engineering standards.)
- clean-code
- software-architecture
- database Expert (Designs database structures)
- debugging (Find errors, fix them and verify the results.)
- testing (Creates and runs Jest or/and React Testing Library tests following your conventions)
- unit-testing
- srite-sql (write SQL queries)
- code-review (Reviews code and identifies problems)
- security-review (Reviews code and identifies security problems)
- architecture-review (Analyses architecture and designs solutions)
- refactoring (Improve existing code without changing behaviour)
- performance-review (Find performance bottlenecks and inefficient code)
- pull-request-review (Review PRs and produce actionable feedback)
- explain-codebase (Explain unfamiliar code and trace execution flows)
- authentication
- coding-standards
- etc.

You can have the same name skill in Global/Personal level folder and Project level folder. If these Skills have the same purpose, keeping one shared name may make sense, otherwise use different names if the skills have different purposes.

## 📍 How Skills are organised?

A typical skill has its own folder and a SKILL.md file.

For example:

```JS
my-project/
    └── .github/
            └── skills/
                    └── react-development/
                                        └── SKILL.md

//The SKILL.md file contains the actual instructions. It MUST have name and description on the top of the file

name: react-development
description: Best practices for developing React components and applications.
```

# 📍 SKILLs can be placed in 2 different locations: Project location or Personal location

- In Computer Root folder (Your personal Copilot skills) - They don't go to GitHub, or share with other users, stays only on your machine

```JS
//for copilot
~/
└── .copilot/
        └── skills/
                └── code-review/
                            └── SKILL.md

//OR to use with claude code in VS code
~/
└── .claude/
        └── skills/
                └── code-review/
                         └── SKILL.md
```

- In Project Root folder (Project-level Copilot skills)

```JS
//for copilot
myProject/
    └── .github/
            └── skills/
                    └── code-review/
                                └── SKILL.md

//OR to use with claude code in VS code
myProject/
       └── .claude/
                └── skills/
                        └── code-review/
                                    └── SKILL.md
```

- you can often reuse the same SKILL.md files between Claude and Copilot without rewriting them.
- When you type /skillName you can see available skills from both sources. From Project and Personal level folders.

#### ⭐ My recommendation where to keep what Skills?

Use personal skills for reusable workflows:

- /general-code-review
- /debugging
- /clean-architecture

Use project skills for project-specific workflows:

- /project-code-review
- /project-deployment
- /project-testing

```JS
//Example of full structure with skills and copilot-instruction on your personal machine, This is Global Skills and instructions

//Instructions for all your projects on your personal machine, Skills and instruction will NOT be available in GitHub for other developers
.copilot /
    └── copilot-instructions.md
    └── skills/
          └── database-design/SKILL.md
          └── testing/SKILL.md
          └── code-review/SKILL.md

//Copilot requests within that project. Skills and instruction will be available for other developers working on the same repository to use them. when push the code to GitHub it goes with the app
MyApplication/
        └── .github/
                └── copilot-instructions.md
                └── skills/
                        └── database-design/SKILL.md
                        └── testing/SKILL.md
                        └── code-review/SKILL.md
```

# ❓ How to create a Skill in VS Code

1. Open VS Code.
2. ✅ Open the Command Palette using

```bash
Ctrl + Shift + P (Windows).
```

3. Search for Chat: New Skill File.
4. Choose where to create the Skill.
5. Give it a name.
6. Edit the generated SKILL.md file.
7. Save it.

# 🗒️ Instructions (copilot-instructions)

Think of these as permanent rules for your project.

For example, you might want Copilot to always:

- Development: Implement features following the existing architecture.
- Use TypeScript for backend development.
- Follow your existing project architecture.
- Use PostgreSQL for database operations.
- Avoid creating duplicate functions.
- Write clean, maintainable code.
- Add tests when implementing new functionality.
- Explain complicated changes before making them.

```JS
//location of the file - Project-level Copilot instructions
myProject/.github/copilot-instructions.md

//location of the file - Your personal Copilot instructions
~/.copilot/copilot-instructions.md
```

Copilot can use these instructions automatically when working on your project.

```JS
//Example of Copilot Instructions:

## Coding Standards

- Write clean, readable code.
- Use meaningful variable names.
- Follow existing project architecture.
- Avoid unnecessary dependencies.

## Development Rules

- Inspect existing code before modifying it.
- Reuse existing components.
- Do not duplicate functionality.
- Add tests for new features.
- Explain significant architectural changes.

## Communication

- Explain your implementation before major changes.
- Tell me which files you modified.
- Explain errors in beginner-friendly language.

////////////////

## My Development Preferences

- Treat me as an experienced software developer.
- Do not explain basic programming concepts unless requested.
- Use professional software engineering practices.
- Provide technically accurate and concise explanations.
- Challenge questionable architectural decisions.

## Coding Standards

- Write clean, maintainable, production-quality code.
- Follow established design patterns where appropriate.
- Prefer simple solutions over unnecessary abstractions.
- Consider performance, scalability and security.
- Avoid unnecessary dependencies.
- Follow existing project conventions.

## Development Workflow

- Inspect the existing codebase before making changes.
- Understand the architecture and dependencies.
- Plan complex changes before implementation.
- Reuse existing components and services.
- Avoid modifying unrelated files.
- Run relevant tests after implementation.
- Report all modified files and important decisions.

## Quality Assurance

- Consider edge cases and failure scenarios.
- Handle errors appropriately.
- Avoid introducing regressions.
- Identify security and performance implications.
- Never claim tests passed unless they were actually executed.

## Safety

- Never expose credentials or secrets.
- Ask before destructive operations.
- Ask before significant architectural changes.

/////////////////////////

# Project instructions

## Stack

- Next.js (App Router) frontend, NestJS REST API, PostgreSQL
- TypeScript strict mode; avoid `any`

## Conventions

- API: controller → service → repository; DTOs validated with class-validator
- React: function components, hooks, no default exports except pages

## Testing

- Jest for unit tests; add tests for every new service method
- Run `npm test` before finishing a task


## Style

- Prefer small, focused functions; match existing code style

```

# 🗒️ Structure of the SKILL.md

```JS
---

name: project-analysis

description: Analyse existing software projects, explain their architecture, folder structure, dependencies, entry points, and how different components work together. Use when starting work on an unfamiliar project or understanding existing code.

---

# Project Analysis Skill

You are helping me understand an existing software project.

I am a software developer senior, so explain technical concepts clearly.

## Instructions

1. Inspect the project folder structure.
2. Identify the main application entry point.
3. Identify the main programming languages and frameworks.
4. Explain the responsibility of important folders and files.
5. Explain the application architecture.
6. Identify important configuration files.
7. Explain how the frontend and backend communicate.
8. Explain how the database is accessed.
9. Identify important dependencies.
10. Describe the application architecture.
11. Identify potential technical problems.

## Important Rules

- Do not modify any files.
- Do not delete anything.
- Do not install packages.
- Do not execute destructive commands.
- Ask me if you need clarification.

## Output

Give a Description of your App:
1. Project overview.
2. Folder structure explanation.
3. Application architecture.
4. Important files.
5. Technology stack.
6. Architecture
6. How the application works.
7. Recommendations.
```

# ❓ How to know that copilot-instructions.md or SKILL.md was applied to yor copilot request?

1. The References list (quickest)

After Copilot responds in the Chat view, expand the References section at the top of the response. Custom instructions aren’t shown directly in the Chat view, but the References list will show copilot-instructions.md if Copilot used it.

A good habit is to put a distinctive, harmless rule in the file as a test, for example “End every response with the word ‘ACK’”. If you see it, the file is working.

This check isn’t foolproof. Maintainers acknowledge the References section isn’t fully reliable, and the file has sometimes been loaded into context without appearing there. So if it’s missing, don’t conclude it was ignored yet. Use method 2 or 3.

2. Chat Debug view (shows exactly what the model received)

The Chat Debug view shows the request and response details for each model interaction, so you can verify which instructions, context, messages and tool definitions reached the model. Open it, then look at the System prompt section for your custom instructions. If your text is there, it was sent. If it isn’t, it was ignored.

To open it, use the Command Palette (Ctrl+Shift+P) and search for “Chat Debug”. The exact command name can vary between VS Code versions.

3.  Agent Debug Logs (shows whether the file was found)

This panel is still in Preview. Open it from the ... menu in the Chat view by selecting Show Agent Debug Logs, or run Developer: Open Agent Debug Logs from the Command Palette. Then check the Discovery events to see whether a customization was loaded, skipped or rejected. This is the best place to find out why a file was ignored.

#### If it’s being ignored, check these

- The path. It must be exactly .github/copilot-instructions.md at the root of the folder you opened in VS Code. In a monorepo, the file needs to be in the workspace root you opened, not a subfolder.
- The setting. In Settings, check that Code Generation: Use Instruction Files is ticked. A workspace-level .vscode/settings.json can silently turn it off. github
- Frontmatter errors. This applies to .instructions.md files, not your main file. A YAML parse error in the frontmatter can quietly cause the file to be skipped entirely. Also check that the applyTo pattern actually matches the file you’re working on. startdebugging
- Agent mode and AGENTS.md. Agent mode preferentially reads AGENTS.md from the workspace root, so if you have both files with conflicting content, pick one source of truth. startdebugging
- A stale session. Start a new chat after editing the file, since an existing session may not pick up changes.

You can also check what’s loaded without sending a request. Run Chat: Open Customizations from the Command Palette and look at the Instructions tab to see which instruction files VS Code has detected.

# 🌐 Use #fetch in copilot chat

#fetch - lets Copilot read a web page and use its content in the answer. This is useful for documentation newer than the model’s training data. You can include a URL directly in your prompt, or use the #fetch tool to indicate that you want to retrieve content from the web. The docs give examples like:

# MCP – connect Copilot to external tools

MCP stands for Model Context Protocol. Think of MCP as a way to give Copilot access to external services and information.

For example, depending on the server and permissions, you can connect it to:

- GitHub repositories and issues.
- Databases.
- Documentation sources.
- Project management systems.
- External APIs.
- Other development tools.

This is conceptually similar to using MCP with Claude.
