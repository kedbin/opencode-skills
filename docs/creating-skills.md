# Creating OpenCode Skills

This guide walks you through creating your own OpenCode skills to extend the AI assistant's capabilities.

## What is a Skill?

A skill is a modular package that teaches OpenCode how to interact with external services, APIs, or perform specialized tasks. When OpenCode encounters a task that matches a skill's description, it automatically uses the skill's tools to accomplish the goal.

## Skill Anatomy

Every skill consists of these components:

```
skills/
└── your-skill-name/
    ├── SKILL.md              # Required: Skill definition and documentation
    └── scripts/
        ├── main_script.py    # Your executable script(s)
        ├── .env.example      # Required: Template for environment variables
        └── requirements.txt  # Optional: Dependencies
```

## Creating Your First Skill

### Step 1: Create the Directory Structure

```bash
mkdir -p skills/my-api-skill/scripts
```

### Step 2: Write the SKILL.md File

The SKILL.md file is the most important part - it tells OpenCode what your skill does and how to use it.

```markdown
---
name: my-api-skill
description: Brief description of what this skill does. Use this skill when the user wants to [specific use case].
---

# My API Skill

Instructions for how to use this skill.

## Commands

| Command | Args | Description |
|---------|------|-------------|
| `action1` | `<required_arg> [optional_arg]` | What this command does |
| `action2` | `<arg1> <arg2>` | What this command does |

## Workflow

1. Typical first step
2. Then do this
3. Finally, do this

## Examples

\`\`\`bash
python3 scripts/main_script.py action1 "argument"
\`\`\`

## Output Format

Describe how output is formatted so OpenCode knows what to expect.

## Notes

- Important notes about usage
- Environment variables required
```

### Step 3: Create the Script

Your script should:
- Accept commands as CLI arguments
- Output minimal, structured data
- Handle errors gracefully
- Load credentials from environment variables

Example Python script structure:

```python
#!/usr/bin/env python3
"""My API Skill - Brief description."""

import os
import sys
from pathlib import Path

# Load environment variables from .env file
def load_env():
    env_path = Path(__file__).parent / ".env"
    if env_path.exists():
        for line in env_path.read_text().splitlines():
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                k, v = line.split("=", 1)
                os.environ.setdefault(k.strip(), v.strip().strip("\"'"))

load_env()

# Get credentials
API_KEY = os.environ.get("MY_API_KEY")

def action1(arg1, arg2=None):
    """Perform action 1."""
    # Your implementation here
    print(f"Result: {result}")

def action2(arg1, arg2):
    """Perform action 2."""
    # Your implementation here
    print(f"Result: {result}")

COMMANDS = {
    "action1": action1,
    "action2": action2,
}

if __name__ == "__main__":
    if not API_KEY:
        print("Error: Set MY_API_KEY env var", file=sys.stderr)
        sys.exit(1)
    
    if len(sys.argv) < 2 or sys.argv[1] not in COMMANDS:
        print(f"Commands: {', '.join(sorted(COMMANDS.keys()))}")
        sys.exit(1)
    
    cmd, args = sys.argv[1], sys.argv[2:]
    try:
        COMMANDS[cmd](*args)
    except TypeError:
        print(f"Error: Wrong args for '{cmd}'", file=sys.stderr)
        sys.exit(1)
```

### Step 4: Create .env.example

```env
# My API Credentials
# Get your key from: https://example.com/api-keys
MY_API_KEY=your_api_key_here
```

### Step 5: Add requirements.txt (if needed)

```
requests>=2.28.0
```

## Best Practices

### 1. Keep SKILL.md Concise

OpenCode reads the entire SKILL.md file for context. Keep it focused on:
- What commands are available
- What arguments they take
- What output to expect

Avoid long prose explanations - use tables and bullet points.

### 2. Use Clear Command Names

Good:
- `list_users`
- `create_task`
- `delete_item`

Bad:
- `do_thing`
- `run`
- `execute`

### 3. Output Minimal, Structured Data

OpenCode parses your output. Make it easy:

```python
# Good - structured, minimal
print(f"User created: {user_id}")
print(f"Name: {name} [id: {id}]")

# Bad - verbose, hard to parse
print(f"Successfully created a new user account with the following details: ID={user_id}, Name={name}, Email={email}, Created At={timestamp}...")
```

### 4. Use Consistent ID Formatting

Always show IDs in brackets for easy extraction:

```
Task Name [abc123]
Another Task [def456]
```

### 5. Handle Errors Gracefully

```python
def api_call(endpoint):
    try:
        response = requests.get(endpoint)
        response.raise_for_status()
        return response.json()
    except requests.RequestException as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)
```

### 6. Never Commit Credentials

Always use:
- `.env` files for actual credentials (gitignored)
- `.env.example` files as templates (committed)

## Testing Your Skill

### Manual Testing

```bash
# Set up environment
cd skills/my-api-skill/scripts
cp .env.example .env
# Edit .env with real credentials

# Test commands
python3 main_script.py action1 "test"
python3 main_script.py action2 "arg1" "arg2"
```

### Testing with OpenCode

1. Copy your skill to a test project:
   ```bash
   mkdir -p test-project/.opencode/skill
   cp -r skills/my-api-skill test-project/.opencode/skill/
   ```

2. Configure credentials:
   ```bash
   cd test-project/.opencode/skill/my-api-skill/scripts
   cp .env.example .env
   # Edit .env
   ```

3. Run OpenCode:
   ```bash
   cd test-project
   opencode
   ```

4. Test with natural language:
   ```
   > Use my-api-skill to do action1 with "test argument"
   ```

## Skill Ideas

Here are some skills you could create:

- **GitHub Manager** - Manage issues, PRs, and repositories
- **Notion Integration** - Create and update Notion pages/databases
- **Slack Notifier** - Send messages to Slack channels
- **AWS Helper** - Common AWS operations (S3, Lambda, etc.)
- **Docker Manager** - Container and image management
- **Database CLI** - Query and manage databases
- **Calendar Manager** - Google Calendar or Outlook integration
- **Email Sender** - Send emails via SMTP or API

## Contributing Your Skill

1. Fork this repository
2. Create your skill in `skills/`
3. Test thoroughly
4. Submit a pull request with:
   - Clear skill description
   - Example usage
   - Any special setup instructions

## Troubleshooting

### "Command not found"

Make sure your script is executable:
```bash
chmod +x scripts/main_script.py
```

### "Environment variable not set"

Check that:
1. `.env` file exists in the scripts directory
2. Variable names match exactly
3. No extra spaces around `=` sign

### "OpenCode doesn't use my skill"

Verify:
1. SKILL.md has correct frontmatter with `name` and `description`
2. Skill is in the correct location: `.opencode/skill/your-skill/`
3. Description clearly states when to use the skill

---

Happy skill building! If you create something useful, consider sharing it with the community.
