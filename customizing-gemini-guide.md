# Guide to Customizing the Gemini CLI

This guide provides an overview of the two core concepts for customizing and extending the Gemini CLI: **Custom Slash Commands** and **Extensions**. Each component serves a distinct purpose in tailoring the CLI to specific workflows and requirements.

---

## 1. Custom Slash Commands

Slash commands are user-defined commands that can be invoked directly from the CLI, similar to built-in Gemini commands. They can be defined in two distinct ways.

### A. Standalone Slash Commands
These commands are defined independently from any extension structure, offering a lightweight method for creating custom commands.

- **Configuration:** Defined in `.toml` files.
- **Location:** For global commands, place files in `~/.gemini/commands`. For project-specific commands, place them in a `.gemini/commands` directory within your workspace.
- **Use Case:** Creating a simple, self-contained `gemini /deploy` command for a specific project.

**Example**
This example defines a practical command to automate a common development task: setting up Tailwind CSS.

**File: `setup-tailwind.toml`**
```toml
# Defines a command to install and configure Tailwind CSS.
description = "Installs and configures Tailwind CSS."
prompt = '''
Install Tailwind CSS and configure it for the project. Include example usage in App component.
'''
```

### B. Extension-Based Slash Commands
These commands are defined within an extension and are ideal for bundling a set of related commands and other functionalities.

- **Configuration:** Commands are automatically discovered from `.toml` files placed in a `commands` subdirectory within the extension's folder.
- **Location:** Reside within an extensions folder in a `.gemini/extensions` directory.
- **Use Case:** Creating a `gemini countwords <file>` command as part of a larger "text-utils-extension" extension.

**Example**
This example shows an extension named `text-utils-extension` that provides a `countwords` command.

**Directory Structure:**
```
~/.gemini/extensions/
└───text-utils-extension/
    └───gemini-extension.json
    └───/commands/countwords.toml
```

**File: `gemini-extension.json`**
```json
{
  "name": "text-utils-extension",
  "version": "1.0.0",
  "description": "An extension with useful text manipulation commands."
}
```

**File: `countwords.toml`**
```toml
description = "Counts the words in a specified file."
prompt = """
  Count the total number of words in the content of the file located at {{args}}. Respond with only the final number.
"""
```

**Sample Usage**

The `countwords` command can be invoked in the following ways:

1.  **From within an interactive Gemini session:**
    ```bash
    /countwords ./sample-file.txt
    ```

2.  **Directly from the shell:**
    ```bash
    gemini countwords ./sample-file.txt
    ```

### Resources
- [Gemini CLI Custom Commands Documentation](https://geminicli.com/docs/cli/custom-commands/)

---

## 2. Extensions

Extensions are modular packages that add new functionality to the Gemini CLI.   
Extensions can bundle any combination of:

- One or more MCP servers: To connect with external tools and services.
- Context files: Like GEMINI.md or bring your own context file type(s), to provide specific instructions and guidelines to the model.
- Excluded tools: Useful for disabling built-in tools or offering alternative implementations.
- Custom commands: To encapsulate complex prompts into simple slash commands.

**Location:**  
- `~/.gemini/extensions`

**Key Features:**
- Configured via a `gemini-extension.json` file.
- Capable of defining:
  - Custom slash commands
  - Integrations with external tools (e.g., MCP servers)

Use Cases:
- Adding custom commands like `gemini countwords`.
- Integrating with platforms such as GitHub or Slack (via MCP servers).

### Resources
- [Introducing Gemini CLI extensions](https://blog.google/technology/developers/gemini-cli-extensions/)
- [Gemini CLI Extensions Documentation](https://geminicli.com/extensions/)



## Installation

This section covers how to install custom slash commands and extensions. In all cases, the Gemini CLI must be restarted for the new components to be recognized.

### Installing Custom Slash Commands

Custom slash commands are installed by placing their `.toml` definition files in specific directories. Standalone commands are placed directly in `~/.gemini/commands` (global) or `.gemini/commands` within your workspace (project-specific). Extension-based commands are automatically discovered when their parent extension is installed.

### Installing Extensions

There are two methods for installing extensions:

**1. Manual Installation**  
Extensions can be installed in two locations:
- **Global (Home Directory):** Placing an extension in `~/.gemini/extensions/` makes it available globally.
- **Project (Workspace):** Placing an extension in a `.gemini/extensions/` directory inside your workspace makes it available only for that project.

**2. Remote Installation (from Git)**  
For extensions hosted in a Git repository, you can use the `gemini extensions install` command:
```bash
gemini extensions install <repository-url-or-local-path>
```



---
