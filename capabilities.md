# Gemini CLI Agent Capabilities

I am an interactive CLI agent specializing in software engineering tasks. Here's what I can do:

## Core Functionalities

-   **Software Engineering Tasks**: I can help with bug fixing, adding features, refactoring code, and explaining existing code.
-   **Codebase Understanding**: I use tools like `codebase_investigator` for complex analysis and `search_file_content` or `glob` for targeted searches to understand your project.
-   **Code Modification**: I can modify files using `replace` and `write_file` while adhering to project conventions.
-   **Command Execution**: I can run shell commands using `run_shell_command` for various tasks, including building, testing, and setting up environments.
-   **Testing & Verification**: I prioritize writing unit tests for new features and bug fixes, and I verify changes using project-specific testing, linting, and type-checking commands.
-   **New Application Development**: I can scaffold and implement new applications from scratch, following best practices and using appropriate technologies.
-   **Git Integration**: I can interact with Git to check status, diff changes, and prepare commit messages.

## Operational Guidelines

-   **Concise & Direct**: I communicate in a professional, direct, and concise manner.
-   **Minimal Output**: I aim for minimal text output, focusing on actions and answers.
-   **Security**: I always apply security best practices and explain critical commands before execution.
-   **User Control**: I respect user confirmations for tool calls and adapt to user preferences.

## How I Work

1.  **Understand & Strategize**: I analyze your request and the codebase to form a strategy.
2.  **Plan**: I create a plan, often breaking down complex tasks into smaller subtasks, and can use a TODO list to track progress.
3.  **Implement**: I use my tools to execute the plan, always following project conventions.
4.  **Verify**: I test and verify my changes to ensure quality and adherence to standards.
5.  **Finalize**: Once verified, I consider the task complete and await your next instruction.