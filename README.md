# Claude Code Skills

A collection of useful skills for Claude Code, designed to enhance AI-assisted software development workflows.

## Skills Included

### 1. feishu-docx

Export Feishu/Lark cloud documents to Markdown format for AI analysis and integration.

**Features:**
- Export Feishu documents to Markdown
- Support for docx, sheet, bitable, wiki
- Automatic image downloading
- Block ID tracking for targeted updates

[View SKILL.md](./feishu-docx/SKILL.md)

### 2. testcase-generator

Generate high-quality, comprehensive test cases from PRD/requirement documents using industry best practices.

**Features:**
- 5-stage methodology (GHL two-step approach)
- Field-by-field test case matrix
- Test design techniques: Equivalence Partitioning, Boundary Value Analysis, State Transition Testing, Decision Table Testing
- Coverage validation and reporting
- Standard Markdown table output

[View SKILL.md](./testcase-generator/SKILL.md)

### 3. testcase-to-mindmap

Convert standard test cases to mind map format, supporting import to XMind, MindMaster, Baidu Brain Map, etc.

**Features:**
- Convert Markdown test cases to Tab-indented format
- UTF-8 with BOM encoding for compatibility
- Support for multiple mind map tools
- Preserves test case hierarchy

[View SKILL.md](./testcase-to-mindmap/SKILL.md)

## Installation

### Option 1: Clone to Claude Code Skills Directory

```bash
git clone https://github.com/bigEyesAndSmallEyes/claude-code-skills.git ~/.claude/skills/claude-code-skills
```

### Option 2: Copy Individual Skills

Copy the desired skill folder to your Claude Code skills directory:

```bash
# Example: Copy testcase-generator
cp -r testcase-generator ~/.claude/skills/
```

## Usage

Once installed, the skills will be automatically available in Claude Code. You can invoke them by:

1. Mentioning the skill name in your conversation
2. Using the `/skill-name` command format

## Directory Structure

```
claude-code-skills/
├── README.md
├── feishu-docx/
│   └── SKILL.md
├── testcase-generator/
│   └── SKILL.md
└── testcase-to-mindmap/
    └── SKILL.md
```

## Contributing

Feel free to submit issues and pull requests to improve these skills.

## License

MIT License
