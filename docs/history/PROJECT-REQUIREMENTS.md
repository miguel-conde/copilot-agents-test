My idea for this workspace: 

I wanna create several agents with different roles to collaborate among them using the capabilities of VSCode. 

All agents must have some reference-files, beyond their own instructions. Each agent must keep and maintain:

1. An **INBOX** file where other agents can leave **messages** for them.
2. A **HANDOFF** file where only the current **handoff instructions** for the agent are provided by another agent. The agent will attain to these instructions when handed off 
3. A **KB** file where the agent keeps its **knowldge base**, I mean, learned lessosn. 

All these 3 files must  be referenced in the agents instructions files and perhaps in AGENTS.md


Here are some useful links to help you get started with customizing and engineering prompts for your agents in VSCode:

* [Overview](https://code.visualstudio.com/docs/copilot/customization/overview): You can customize chat in Visual Studio Code to match your coding practices and project requirements. Set up persistent configurations that automatically apply your preferred context, tools, and guidelines to every conversation. This saves time and ensures consistent responses without manually providing the same information in each chat request.
* [Instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions): Custom instructions enable you to define common guidelines and rules that automatically influence how AI generates code and handles other development tasks. Instead of manually including context in every chat prompt, specify custom instructions in a Markdown file to ensure consistent AI responses that align with your coding practices and project requirements.You can configure custom instructions to apply automatically to all chat requests or to specific files only. Alternatively, you can manually attach custom instructions to a specific chat prompt
* [Prompt files](https://code.visualstudio.com/docs/copilot/guides/prompt-engineering-guide): Prompt files are Markdown files that define reusable prompts for common development tasks like generating code, performing code reviews, or scaffolding project components. They are standalone prompts that you can run directly in chat, enabling the creation of a library of standardized development workflows. They can include task-specific guidelines or reference custom instructions to ensure consistent execution. Unlike custom instructions that apply to all requests, prompt files are triggered on-demand for specific tasks. VS Code supports two types of scopes for prompt files:
    * Workspace prompt files: Are only available within the workspace and are stored in the .github/prompts folder of the workspace.
    * User prompt files: Are available across multiple workspaces and are stored in the current VS Code profile.
* [Custom Agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents): Custom agents enable you to configure the AI to adopt different personas tailored to specific development roles and tasks. For example, you might create agents for a security reviewer, planner, solution architect, or other specialized roles. Each persona can have its own behavior, available tools, and instructions.You can also use handoffs to create guided workflows between agents, allowing you to transition seamlessly from one specialized agent to another with a single click. For example, you could move from planning agent directly into implementation agent, or hand off to a code reviewer with the relevant context.
* [Language Models](https://code.visualstudio.com/docs/copilot/customization/language-models): Visual Studio Code offers different built-in language models that are optimized for different tasks. You can also bring your own language model API key to use models from other providers. This article describes how to change the language model for chat or inline suggestions, and how to use your own API key.
* [MCP](https://code.visualstudio.com/docs/copilot/customization/mcp-servers): Model Context Protocol (MCP) is an open standard that lets AI models use external tools and services through a unified interface. In VS Code, MCP servers provide tools for tasks like file operations, databases, or interacting with external APIs. MCP servers are one of three ways to extend chat with tools in VS Code, alongside built-in tools and extension-contributed tools. 
* [Chat Tools](https://code.visualstudio.com/docs/copilot/reference/copilot-vscode-features#_chat-tools): Use tools in chat to accomplish specialized tasks while processing a user request. Examples of such tasks are listing the files in a directory, editing a file in your workspace, running a terminal command, getting the output from the terminal, and more.
VS Code provides built-in tools, and you can extend chat with tools from MCP servers and extensions.
* [Planning](https://code.visualstudio.com/docs/copilot/chat/chat-planning): Agents in Visual Studio Code chat help you execute complex coding tasks autonomously. The plan agent enables you to create detailed implementation plans before starting the implementation to ensure all requirements are met. With todo lists, the agent can ensure it stays focused on the overall goals and tracks progress effectively. Using plans and todos lets you structure and review details of the implementation with the agent before coding starts, improving the quality and reliability of the generated code. The plan and todos also provide better guidance to the agent to work through more complex and longer tasks in a systematic way.

* [Example Guide: Context Engineering](https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide): This guide shows you how to set up a context engineering workflow in VS Code using custom instructions, custom agents, and prompt files. Context engineering is a systematic approach to providing AI agents with targeted project information to improve the quality and accuracy of generated code. By curating essential project context through custom instructions, implementation plans, and coding guidelines, you enable AI to make better decisions, improve accuracy, and maintain persistent knowledge across interactions.

Tasks for you:

1. Carefully read the links provided above to understand how to customize and engineer prompts for agents in VSCode.
2. Create a detailed plan for setting up multiple agents with distinct roles, including how they will use the INBOX, HANDOFF, and KB files to collaborate effectively.
3. Draft the initial customization files for at least three agents with different roles, ensuring that their instructions include references to the INBOX, HANDOFF, and KB files.
    a. Agents:
        i. Research Agent
        ii. Writing Agent
        iii. Review Agent
    b. Customization files:
        i. copilot.instructions.md
        ii. AGENTS.md
        iii. INBOX.md
        iv. HANDOFF.md
        v. KB.md
        vi. <agent>.agent.md (for each agent). All them must contain handoff instructions for the other agents and be aware of: 
            - How to read from and write to the (own and others agents') INBOX file
            - How to read from and write to the (own and others agents') HANDOFF file
            - How to read from and write to the (own and others agents') KB file
        
        vii. Any other necessary files (prompts, instructions, etc.)
4. Provide formats and examples for the INBOX, HANDOFF, and KB files in the convenient customization files for each agent.
5. Outline a workflow for how the agents will interact with each other using the files mentioned above.


=========

Perhaps:

- `AGENTS.md` in root should contain only the common instructions for all agents (e.g., the workflow to follow, how to use the INBOX, HANDOFF, and KB files, etc.)
- `<xxxx>.instructions.md` under `.github/instructions/` could contain exact formats for the INBOX, HANDOFF, and KB files, plus examples
- Each agent should have its own `<xxxx>.instructions.md` under `.github/agents/` with only its specific instructions, roles, and responsibilities, plus references to the INBOX, HANDOFF, and KB files.
- `copilot.instructions.md` could contain overall system instructions and guidelines for using the multi-agent setup.


===============

Some ideas for prompts under `.github/prompts/` :