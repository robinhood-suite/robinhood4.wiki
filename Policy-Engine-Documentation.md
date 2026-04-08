# Description

The RobinHood Policy Engine is a component of RBH4 whose purpose is to perform actions on storage based on policies previously defined by administrators.

Policies describe selection criteria that target specific storage elements using metadata attributes. When a policy is executed, the engine evaluates these criteria and applies the corresponding action to the matching entries.

This enables administrators to automate storage management tasks such as cleanup, archiving, data movement, logging, or custom processing within the RobinHood4 environment.

# Policy Engine Configuration File Structure

## Overview

A Policy Engine configuration file is a Python file that defines policies and file classes for the RobinHood Policy Engine. It must be loaded by `rbh-policy`.

The configuration file contains three main elements:

1. **API import**: required to access the Policy Engine interface.
2. **Global configuration block**: defines engine-wide parameters.
3. **Policy and file class declarations**: specify rules, targets, and actions.

Users may also define additional Python functions, variables, or classes as needed, as long as they do not override elements provided by the Policy Engine (see [API Elements](#api-elements-do-not-redefine)).

## API Import

At the top of every configuration file, include the following line:

```python
from rbhpolicy.config.core import *
```

This import provides access to the Policy Engine API. It is mandatory; without it, the configuration cannot use the provided functions and classes.

> **Note:** This is the recommended import style for simplicity.  
> However, you may also use `import rbhpolicy.config.core as rbh`.  
>This can help distinguish API symbols from your own variables or functions.
In that case, remember to prefix all API elements with the chosen module alias
(e.g., `rbh.action.delete`, `rbh.action.log`, `rbh.Periodic`, `rbh.declare_policy`, etc.).
## Global Configuration Block

The `config()` function defines the global configuration for the Policy Engine.
There can only be **one** global configuration block per file.

Example:

```python
config(
    filesystem = "rbh:posix:/mnt/data",
    database = "rbh:mongo:test",
    evaluation_interval = "5s"
)
```

Parameters:

- `filesystem`: URI of the **filesystem** to manage.
- `database`: URI of the **storage backend** where metadata is indexed.
- `evaluation_interval`: how often policies are evaluated.

## Filter Expressions

Filter expressions are used throughout the Policy Engine configuration to select specific storage elements based on their metadata attributes. They can be used in:
- Fileclass declarations (to define reusable file sets)
- Policy targets (to specify which files a policy applies to)
- Rule conditions (to refine policy behavior for subsets of files)

### Available Filter Entities

The Policy Engine provides the following entities for building filter expressions. All entity names use **PascalCase** to avoid conflicts with Python reserved keywords:

- **`Path`**: Full file path (supports glob patterns)
- **`Name`**: Case-sensitive file name
- **`IName`**: Case-insensitive file name
- **`Type`**: File type (`"f"` for file, `"d"` for directory, `"l"` for symlink, etc.)
- **`Size`**: File size (supports human-readable units: `"10MB"`, `"1GB"`, etc.)
- **`User`**: Username of the file owner
- **`UID`**: Numeric user ID
- **`Group`**: Group name of the file owner
- **`GID`**: Numeric group ID
- **`LastAccess`**: Last access time (supports duration syntax: `"30d"`, `"2h"`, etc.)
- **`LastModification`**: Last modification time
- **`LastChange`**: Last status change time
- **`CreationDate`**: File creation date
- **`DirCount`**: Number of entries in a directory

> **Note:** This list contains the base filters. Backend-specific filters may be added and will be documented in this wiki in the future. *(DRAFT WIP)*

### Logical Operators

Combine multiple filter expressions using Python's logical operators:

- **`&`** (AND): Both conditions must be true
  - Example: `(Size >= "1GB") & (Type == "f")` — matches large files only
  
- **`|`** (OR): At least one condition must be true
  - Example: `(User == "admin") | (User == "root")` — matches files owned by admin OR root
  
- **`~`** (NOT): Inverts the condition
  - Example: `~(Type == "d")` — matches everything except directories

> **Important:** Use parentheses `()` around individual conditions when combining them with logical operators. This ensures correct precedence and improves readability.

### Filter Expression Examples

**Combined filters:**

```python
# Large files not accessed recently
(Size >= "1GB") & (LastAccess > "180d")

# Files owned by specific users
(User == "admin") | (User == "root")

# All storage elements except directories
~(Type == "d")

# Complex: large old files, but not logs
(Size >= "10GB") & (LastAccess > "90d") & ~(Name == "*.log")
```

**Using fileclasses in expressions:**

```python
# First, declare reusable fileclasses
large_files = declare_fileclass(
    name = "large_files",
    target = Size >= "1GB"
)

old_files = declare_fileclass(
    name = "old_files",
    target = LastAccess > "180d"
)

# Then combine them in policy targets
target = large_files & old_files  # Intersection: large AND old
target = large_files | old_files  # Union: large OR old
target = ~large_files             # Negation: NOT large
```

## Fileclasses Declaration

A fileclass defines a set of files based on a combination of filters.
These file classes can be reused across multiple policies to avoid redundancy.

> **Note:** Always assign the result of `declare_fileclass` to a variable (e.g. `class_name = ...`). This allows you to reference the fileclass in your policy `target` fields and reuse it across multiple policies.

**Syntax:**

```python
class_name = declare_fileclass(
    name = "<class_name>",
    target = <filter_condition>
)
```

**Example:**

Define a file class for large, old files:

```python
exemple_fileclass = declare_fileclass(
    name = "exemple_fileclass",
    target = (Size >= "10GB") & (LastAccess > "180d")
)
```

This file class matches all files that are larger than 10GB and were not accessed in the last 180 days.

## Policy Declaration

A policy defines a set of rules that determine how RobinHood should manage specific files. Each policy consists of mandatory fields and optional customization blocks.

**Syntax:**

```python
declare_policy(
    name = "<policy_name>",
    target = <fileclass_condition | expression>,
    action = <function_reference>,
    trigger = <trigger_condition>,
    parameters = {
        <optional_action_parameters>
    },
    rules = [
        Rule(
            name = "<rule_name>",
            condition = <fileclass_condition | expression>,
            action = <optional_override_action>,
            parameters = {
                <optional_override_parameters>
            }
        ),
        ...
    ]
)
```

### Components of a Policy

Each policy declaration includes several key components.

#### `name` (mandatory)

A unique string identifier for the policy. Used to reference and manage the policy within the configuration and the CLI.

Example: `archive_large_files`

---

#### `target` (mandatory)

Defines the set of files to which the policy applies. This can be expressed as:

- A **fileclass reference**: `recent_files`
- A **combination of fileclasses** using logical operators:
  - Intersection: `recent_files & large_files`
  - Union: `temp_files | backup_files`
  - Negation: `~excluded_files`
- **File attribute conditions**: `(Size >= "10MB") & (LastAccess > "180d")`
- **Mixed expressions** combining both: `(Size >= "10MB") & (LastAccess > "180d") & recent_files`

---

#### `action` (mandatory)

Specifies the function or command to execute when the policy applies. RobinHood supports three types of actions:

##### 1. Predefined RobinHood API Functions

These built-in actions are provided by the Policy Engine and are accessed through the action namespace:

- **`log`**: Logs matching entries without modifying data. Useful for auditing, testing, or dry-run policies.
  
  The 'log' action requires a mandatory parameters:
  ```python
  parameters = {
      "format": "<format_string>"
  }
  ```
  The format string controls exactly what appears in the log output.
  It may contain directives (e.g. %p, …) that are expanded using information provided by the backend and its extensions.
  - **Example**:
    ```python
    declare_policy(
        name = "audit_large_files",
        target = (Type == "f") & (Size >= "100GB"),
        action = action.log,
        parameters = {
            "format": "Path: %p, Size: %s"
        },
        trigger = Daily
    )
    ```

  - **Example output**:
    ```
    LogAction | Path: archived/2024/file1.tar.gz, Size: 102400MB
    LogAction | Path: temp/cache.tmp, Size: 512MB
    ```

- **`delete`**: Removes storage elements (empty directories as well) permanently from the filesystem.

  - **Basic example** (files only):
    ```python
    declare_policy(
        name = "cleanup_old_files",
        target = (Type == "f") & (LastAccess > "180d"),
        action = action.delete,
        trigger = Periodic("daily")
    )
    ```

  - **Parameters** (POSIX backends and its extensions only):
    - `remove_empty_parent` (boolean, default: false)
      - If `true`, attempts to remove the parent directory after successfully deleting a file, **if the parent becomes empty**.
      - Does not remove the parent if it is the filesystem mount point.
    
    - `remove_parents_below` (string, optional)
      - Specifies a path acting as a floor: parent removal stops at or above this path.

  - **Advanced example** (with empty parent cleanup):
    ```python
    declare_policy(
        name = "cleanup_with_empty_dirs",
        target = (Type == "f") & (LastAccess > "365d"),
        action = action.delete,
        parameters = {
            "remove_empty_parent": True,
            "remove_parents_below": "archive"
        },
        trigger = Periodic("weekly")
    )
    ```
    
    This policy:
    - Deletes files older than 1 year.
    - Removes their immediate parent directory if it becomes empty.
    - Continues removing grandparent, great-grandparent, etc., if they become empty.
    - Stops removing parents when reaching or exceeding the `archive` directory.

  - **Backend-specific behavior**:
    - **POSIX backends and its extensions** (Lustre, etc.): Full support for file and empty directory deletion with parent cleanup.
      - Files: Removed via `unlink()`.
      - Empty directories: Removed via `rmdir()`.
      - Non-empty directories: Deletion fails silently; an error is not raised.
    - **Other backends**: May have limitations on directory removal, retention policies, or soft deletion semantics.

##### 2. Shell Commands

Execute arbitrary shell commands on matched entries using the `cmd()` function.

- **Parameters**: 
  - `{}`: Placeholder for the file/directory path (required).
  - Additional parameters from the `parameters` block are injected as `{parameter_name}`.
- **Examples**:
  ```python
  # Simple: execute ls on files
  action = cmd("ls {}")
  
  # With parameters: compress files with custom options
  action = cmd("gzip {compression} -c {} > archive.tar.gz"),
  parameters = {"compression": "-9"}
  
  # Custom scripts
  action = cmd("/usr/local/bin/archive_handler.sh {} --tag production")
  ```

##### 3. Custom Python Functions

Define Python functions in your configuration file to implement custom logic.

- **Signature**: `function_name(path, **kwargs)`
  - `path`: Absolute path of the matched file/directory.
  - `**kwargs`: Additional parameters from the `parameters` block.
  - **Return value**: Should return 0 on success, non-zero on failure.

- **Examples**:
  ```python
  def archive_with_metadata(path, retention_days=None, notify=False):
      """Custom action: archive with retention metadata."""
      print(f"Archiving {path} (retention: {retention_days}d, notify: {notify})")
      # Custom logic here...
      return 0
  
  declare_policy(
      name = "smart_archive",
      target = (Size >= "1GB") & (Type == "f"),
      action = archive_with_metadata,
      parameters = {"retention_days": 365, "notify": True},
      trigger = Periodic("weekly")
  )
  ```

  ```python
  # Function imported from external module
  import custom_actions
  
  declare_policy(
      name = "external_cleanup",
      target = (Type == "f") & (Name.endswith(".tmp")),
      action = custom_actions.cleanup_handler,
      trigger = Periodic("daily")
  )
  ```

> **Note:** You can set `action = None` to explicitly ignore certain entries. This is especially useful when using [rules](#rules-optional) in your policies to skip specific files or directories based on custom conditions.

---

#### `trigger` (mandatory) DRAFT: work in progress

Condition under which the policy is automatically executed.
Robinhood supports several trigger families: **time‑based**, **metrics‑based**, and **composed** triggers.

#### Time‑based triggers

##### **Periodic(freq)**
Runs the policy at a fixed interval.

Examples:
- `Periodic("1m")` — every minute
- `Periodic("1h")` — hourly
- `Periodic("1d")` — daily
- `Periodic("7d")` — weekly
- `Periodic("30d")` — monthly

##### **Scheduled(datetime)**
Runs the policy at a specific date and time.

Example:
- `Scheduled("2025-06-01 03:00")`

#### Metrics‑based triggers

Common trigger types:

- **User-based**: `UserFileCount("user42") > 1_000_000`
- **System metrics**: `GlobalSizePercent > "90%"`

Advanced trigger options:

- **Multiple triggers**: provide as a list; the policy runs if **any** trigger is met.
- **Combined conditions**: combine trigger conditions with `&`.
- **Controlled execution**: use `ControlledTrigger(start=<expr>, stop=<expr>)` to start and stop a policy based on two distinct thresholds.

---

#### `parameters` (optional)

A dictionary of key-value pairs passed to the action function. Specific parameters depend on the action being used.

Example:

```python
parameters = {
    "nb_threads": 5,
    "suspend_error_pct": "50%",
    "suspend_error_min": 1000,
    "rate_limit": {
        "max_count": 50,
        "period_ms": 1000
    }
}
```

> **Note:** If you provide parameters to an action and the action does not recognize or expect them, they will simply be ignored. This will not cause the execution to fail or stop.

---

#### `rules` (optional)

Apply different actions or parameters to specific subsets of the target.
Rules are evaluated in order, and the first matching rule is applied.

Each rule must contain:

- **`name`**: unique identifier for the rule.
- **`condition`**: subset filter using file attributes or fileclasses.
- **`action`**: action to apply to entries matching the rule (cannot be omitted; use `None` to explicitly ignore entries).
- **`parameters`** (optional): overrides the policy parameters.

### Example: Cleanup Policy

```python
declare_policy(
    name = "cleanup",
    target = (Type == "file"),
    action = cmd("/usr/sbin/rbh_cleanup_trash.sh /tmp/scratch {}"),
    parameters = {
        "nb_threads": 5,
        "suspend_error_pct": "50%",
        "suspend_error_min": 1000,
        "rate_limit": {
            "max_count": 50,
            "period_ms": 1000
        }
    },
    trigger = Periodic("10m"),
    rules = [
        Rule(
            condition = User == "root" | User == "nfsnobody" | work | somegroup,
            action = None
        ),
        Rule(
            condition = (LastAccess > "60d"),
            action = None
        )
    ]
)
```

This policy defines file cleanup in the scratch filesystem by:

- Targeting all files.
- Executing `/usr/sbin/rbh_cleanup_trash.sh` with `{}` as the file path placeholder.
- Configuring parameters such as thread count, error suspension, and rate limiting.
- Automatically triggering every 10 minutes.
- Ignoring files owned by `root` or `nfsnobody`, as well as files in `work` or `somegroup` fileclasses.
- Cleaning up files older than 60 days based on last access.

# Using `rbh-policy` CLI (manual mode)

This section focuses on the `rbh-policy` command in manual mode (no daemon/systemd workflow).

## Command syntax

The currently implemented CLI entry point is:

```bash
rbh-policy run <fs_name> <policy1[,policy2,...]>
```

- `run`: executes one or more declared policies immediately.
- `fs_name`: configuration selector (filesystem name or absolute config path).
- `policy1[,policy2,...]`: comma-separated list of policy names to execute.

## How configuration loading works

`rbh-policy` loads configuration with the following rules:

1. If `fs_name` is a simple name (no slash), it loads:
 - `/etc/robinhood4.d/<fs_name>.py`
2. If `fs_name` is an absolute path, it loads:
 - `<absolute_path>` (You need to put the `.py` extension at the end of your path)
3. Relative paths containing `/` are rejected.

Examples:

```bash
# Load /etc/robinhood4.d/fs1.py
rbh-policy run fs1 cleanup

# Load /tmp/fs1.py (explicit extension)
rbh-policy run /tmp/fs1.py cleanup
```

## Running one or multiple policies

Run multiple policies in one command:

```bash
rbh-policy run fs1 cleanup,archive,log_only
```

> **Important:** policy names are split strictly on commas. Avoid spaces in the list (use `cleanup,archive`, not `cleanup, archive`).

Policies are executed in the order provided.

## Practical workflow (manual execution)

1. Synchronize metadata to the backend ([`rbh-sync`](Tools.md#rbh-sync) / [`rbh-fsevents`](Tools.md#rbh-fsevents)) so policies evaluate up-to-date entries.
2. Prepare/update your policy config file.
3. Run one policy first to validate behavior with log action.
4. Run multiple policies once individual behavior is confirmed.

> **Current scope:** only `run` manual execution is documented here, because this reflects what is currently implemented and stable in the CLI.

# API Elements (Do Not Redefine)

The following elements are provided by `rbhpolicy.config.core` and are imported directly into your global namespace when using `from rbhpolicy.config.core import *`. In this case, you must not redefine any of the following names in your configuration, as doing so would silently override the API elements:
- `config()`: define global engine parameters.
- `declare_policy()`: declare new policies.
- `Rule`: define rules for policies.
- `declare_fileclass()`: declare reusable file classes.
- `cmd()`: define command actions.
- Entities usable in filters (see the section [Available Filter Entities](#available-filter-entities) for the detailed list and usage).

> **Note:** These elements are automatically imported via `from rbhpolicy.config.core import *`. Redefining them in your configuration file may cause errors or unexpected behavior.