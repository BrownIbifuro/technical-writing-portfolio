
# Build and Test a Python MCP Server with Task Management Tools

This tutorial explains how to set up, run, and test a Python-based Model Context Protocol (MCP) server using a practical task management application.

The project exposes three task management tools that allow compatible AI applications to create tasks, retrieve existing tasks, and mark tasks as completed.

**Prerequisites:** Basic Python knowledge, Python 3.14.6 (the version used during project development and testing), pip, and Git.

**Source code:** [MCP Task Manager Server](https://github.com/BrownIbifuro/mcp-task-manager-server)

## 1. Understanding the Project

The Model Context Protocol (MCP) provides a standardised way for AI applications to discover and interact with external tools and services.

In this tutorial, you will work with a Python MCP server that exposes three tools:

| Tool | Description |
|---|---|
| `create_task` | Creates a task using a supplied title. |
| `list_tasks` | Retrieves all tasks stored by the server. |
| `complete_task` | Marks an existing task as completed using its ID. |

The server also includes input validation and error handling.

### How the server works

An MCP-compatible client can discover the tools exposed by the server and invoke them when needed.

The server receives a tool request, executes the corresponding Python function, and returns the result.

## 2. Set Up the Development Environment

Before building or running the server, prepare your local development environment.

### Step 1: Clone the repository

Open your terminal and run:

```bash
git clone https://github.com/BrownIbifuro/mcp-task-manager-server.git
```

Navigate into the project directory:

```bash
cd mcp-task-manager-server
```

### Step 2: Create a virtual environment

A virtual environment keeps the project's Python dependencies separate from other Python projects.

Run:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### Step 3: Install the dependencies

Install the MCP Python SDK and its command-line tools:

```bash
python -m pip install -r requirements.txt
```

Install the development dependencies, including pytest:

```bash
python -m pip install -r requirements-dev.txt
```

The project uses the MCP Python SDK 2.x:

```text
mcp[cli]>=2,<3
```

The development requirements include:

```text
pytest>=8
```

## 3. Understand the Server Implementation

The main application logic is contained in `server.py`.

The implementation uses Python dataclasses, an in-memory list, and the MCP Python SDK.

### Step 1: Import the required modules

The server imports the following modules:

```python
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from itertools import count
from mcp.server import MCPServer
```

These imports provide:

- `dataclass` for defining the task structure.
- `asdict` for converting task objects into dictionaries.
- `datetime` and `timezone` for recording UTC timestamps.
- `count` for generating sequential task IDs.
- `MCPServer` for creating the MCP server.

### Step 2: Initialise the MCP server

Create the server instance:

```python
mcp = MCPServer("Task Manager")
```

The server is registered with the name `Task Manager`.

### Step 3: Define the task structure

Use a Python dataclass to define the information stored for each task:

```python
@dataclass
class Task:
    id: int
    title: str
    completed: bool
    created_at: str
```

Each task contains:

- `id`: A sequential identifier.
- `title`: The task description.
- `completed`: Whether the task has been completed.
- `created_at`: The date and time the task was created.

### Step 4: Set up task storage

The project uses an in-memory list to store tasks:

```python
tasks: list[Task] = []

task_id_counter = count(1)
```

The counter generates task IDs starting from 1.

**Important:** Because tasks are stored in memory, they are lost when the server process restarts. This implementation does not use a database or persistent file storage.

## 4. Implement the MCP Tools

The server exposes three tools using the `@mcp.tool()` decorator.

### Tool 1: Create a task

The `create_task` function accepts a task title, validates the input, generates an ID, and stores the new task.

```python
@mcp.tool()
def create_task(title: str) -> dict:
    """Create a new task using the supplied title."""

    if not title.strip():
        raise ValueError("Task title cannot be empty.")

    task = Task(
        id=next(task_id_counter),
        title=title.strip(),
        completed=False,
        created_at=datetime.now(timezone.utc).isoformat(),
    )

    tasks.append(task)

    return {
        "success": True,
        "message": "Task created successfully.",
        "task": asdict(task),
    }
```

The function performs four main operations:

1. Checks that the supplied title is not empty.
2. Generates a unique sequential ID.
3. Creates a task with an initial completion status of `False`.
4. Adds the task to the in-memory list and returns its details.

### Tool 2: List all tasks

The `list_tasks` function retrieves all tasks currently stored by the server.

```python
@mcp.tool()
def list_tasks() -> list[dict]:
    """Retrieve all tasks stored in the task manager."""

    return [asdict(task) for task in tasks]
```

The function converts each task object into a dictionary and returns the resulting list.

If no tasks exist, it returns an empty list.

### Tool 3: Complete a task

The `complete_task` function accepts a task ID and updates the matching task.

```python
@mcp.tool()
def complete_task(task_id: int) -> dict:
    """Mark a task as completed using its ID."""

    for task in tasks:
        if task.id == task_id:

            if task.completed:
                return {
                    "success": True,
                    "message": "Task is already completed.",
                    "task": asdict(task),
                }

            task.completed = True

            return {
                "success": True,
                "message": "Task completed successfully.",
                "task": asdict(task),
            }

    raise ValueError(f"Task with ID {task_id} was not found.")
```

The function:

1. Searches for a task with the supplied ID.
2. Checks whether the task has already been completed.
3. Updates its completion status when necessary.
4. Returns the updated task details.

If the task ID does not exist, the function raises a `ValueError`.

## 5. Run the MCP Development Environment

After setting up the dependencies, you can launch the MCP development environment.

From the project root directory, run:

```bash
mcp dev server.py
```

This starts the MCP development environment and allows you to inspect and interact with the server's available tools.

The three registered tools should be available for inspection:

- `create_task`
- `list_tasks`
- `complete_task`

You can use the development environment to inspect tool inputs and test their behaviour.

## 6. Run the Automated Tests

The project uses pytest to verify that the task management functions behave as expected.

From the project root directory, run:

```bash
python -m pytest -v
```

The test suite contains eight tests covering:

| Test area | Expected behaviour |
|---|---|
| Task creation | A valid task is created successfully. |
| Whitespace trimming | Unnecessary spaces are removed from titles. |
| Empty-title validation | Empty task titles are rejected. |
| Task retrieval | Existing tasks are returned. |
| Empty task list | An empty list is returned when no tasks exist. |
| Task completion | An existing task is marked as completed. |
| Repeated completion | Already completed tasks are identified. |
| Unknown task ID | An error is raised when a task cannot be found. |

The recorded test result for this project is **8 passed**.

## 7. Understand the Current Limitations

The current implementation is intentionally small and focuses on the core MCP tool workflow.

It has the following limitations:

- **In-memory storage:** Tasks are stored in a Python list rather than a database.
- **No persistence:** Tasks are lost when the server restarts.
- **Single-process storage:** Task data is not shared across multiple server instances.
- **Limited operations:** The server supports creating, listing, and completing tasks. Editing and deleting tasks are not implemented.

These limitations are important when considering how the application could be extended for production use.

## 8. Conclusion

You have explored how to set up, run, and test a Python MCP server using a practical task management application.

The project demonstrates how Python functions can be exposed as discoverable MCP tools, how tool inputs can be validated, and how application functionality can be tested using pytest.

The implementation provides a foundation for exploring more advanced MCP applications, including persistent storage, additional task operations, and more comprehensive integration testing.

## Further Reading

- [MCP Task Manager Server — GitHub Repository](https://github.com/BrownIbifuro/mcp-task-manager-server)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [Python Documentation](https://docs.python.org/3/)
- [pytest Documentation](https://docs.pytest.org/)
