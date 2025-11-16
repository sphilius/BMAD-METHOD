# CLAUDE.md - AI Assistant Context Guide

> Last Updated: 2025-11-16
> Version: 3.1
> For: Claude, ChatGPT, Gemini, and other AI assistants

## Repository Overview

**BMAD-METHOD** (Breakthrough Method of Agile (ai-driven) Development) is a revolutionary AI-driven agile development framework that elevates "vibe coding" to advanced project planning and execution. It provides a structured yet flexible framework for planning, executing, and managing software projects using specialized AI agents.

### Core Philosophy: "Vibe CEO'ing"

The framework empowers developers to think like CEOs with unlimited resources, leveraging AI as a high-powered team to achieve ambitious goals rapidly. It bridges ideation, planning, technical design, and implementation phases through a sophisticated multi-agent orchestration system.

## Project Structure

```
BMAD-METHOD/
├── bmad-agent/                    # Core agent framework (2,909 lines)
│   ├── personas/                  # 9 specialized agent personalities
│   │   ├── analyst.md            # Brainstorming & research coach
│   │   ├── pm.md                 # Product Manager (PRD creation)
│   │   ├── po.md                 # Product Owner (Epic management)
│   │   ├── architect.md          # System architecture specialist
│   │   ├── design-architect.md   # UI/UX & frontend architecture
│   │   ├── sm.md                 # Scrum Master (story generation)
│   │   ├── dev.ide.md           # Senior Software Engineer (implementation)
│   │   ├── sm.ide.md            # IDE Scrum Master (story validation)
│   │   └── bmad.md              # Master orchestrator persona
│   │
│   ├── tasks/                    # 13 specialized task definitions (~51KB)
│   │   ├── create-prd.md        # PRD generation
│   │   ├── create-architecture.md
│   │   ├── create-frontend-architecture.md
│   │   ├── create-next-story-task.md
│   │   ├── correct-course.md    # Mid-sprint pivoting
│   │   ├── checklist-run-task.md
│   │   ├── doc-sharding-task.md # Document splitting
│   │   ├── core-dump.md         # Experimental
│   │   └── [10 more tasks...]
│   │
│   ├── templates/               # 7 document templates
│   │   ├── prd-tmpl.md         # Product Requirements
│   │   ├── architecture-tmpl.md (32KB)
│   │   ├── front-end-architecture-tmpl.md (45KB)
│   │   ├── story-tmpl.md
│   │   └── [3 more templates...]
│   │
│   ├── checklists/             # 7 quality assurance checklists
│   │   ├── po-master-checklist.md
│   │   ├── architect-checklist.md
│   │   ├── story-dod-checklist.md
│   │   └── [4 more checklists...]
│   │
│   ├── data/
│   │   ├── bmad-kb.md          # 40KB knowledge base (36+ topics)
│   │   └── technical-preferences.txt
│   │
│   ├── web-bmad-orchestrator-agent.md      # Web orchestrator (8.2KB)
│   ├── web-bmad-orchestrator-agent.cfg.md  # Web agent config
│   ├── ide-bmad-orchestrator.md            # IDE orchestrator (5.9KB)
│   └── ide-bmad-orchestrator.cfg.md        # IDE agent config
│
├── docs/                        # Documentation
│   ├── instruction.md          # Comprehensive setup guide (17.5KB)
│   ├── ide-setup.md           # IDE integration guides
│   ├── workflow-diagram.md    # Mermaid workflow visualization
│   ├── CONTRIBUTING.md
│   └── recommended-ide-plugins.md
│
├── demos/                      # Real-world example outputs
│   ├── readme.md
│   └── v3-output-demo-files/  # Complete sample project
│       ├── project-brief.md
│       ├── prd.md & prd.draft.md
│       ├── architecture.md
│       ├── front-end-architecture.md
│       ├── epic-[1-3].md
│       └── [15+ demo artifacts...]
│
├── web-build-sample/          # Pre-compiled web agent
│   ├── agent-prompt.txt       # 8.2KB orchestrator instructions
│   ├── agent-config.txt       # Agent definitions
│   ├── personas.txt           # 32.5KB bundled personas
│   ├── tasks.txt              # 93.7KB bundled tasks
│   ├── templates.txt          # 102KB bundled templates
│   ├── checklists.txt         # 48.2KB bundled checklists
│   └── data.txt               # 39.9KB knowledge base
│
├── legacy-archive/            # Previous versions (V1, V2)
│
├── build-web-agent.js         # Node.js build script
├── build-web-agent.cfg.js     # Build configuration
└── README.md                  # Quick start guide
```

## Key Technologies & Platforms

### Supported AI Platforms
- **Gemini 2.5** (Google) - Primary web platform
- **OpenAI ChatGPT** with Custom GPTs
- **Anthropic Claude** (orchestrator design compatible)

### Supported IDEs
- **Cursor** (VSCode fork)
- **Windsurf** (Codeium's IDE)
- **RooCode** (Multi-model support)
- **Cline** (Tool-based integration)
- **GitHub Copilot** (in development)

### Technology Stack
- Node.js (build system)
- Markdown (agent definitions, 170+ files)
- YAML (checklist mappings)
- Mermaid (diagram generation)
- JavaScript/TypeScript (implied by IDE support)

## Core Workflow: The 6 Phases

```
Phase 0: Business Analysis
  └─> Analyst: Brainstorming, deep research, project briefing

Phase 1: Product Management
  └─> PM: PRD creation with verification checklists

Phase 2: Architecture
  └─> Architect: System and frontend architecture design

Phase 3: Product Ownership
  └─> PO: Epic extraction and story management

Phase 4: Scrum Master
  └─> SM: Story generation and validation

Phase 5: Development
  └─> Developer: Story implementation, testing, deployment
```

## The 9 Specialized Agents

1. **BMad (Base Orchestrator)** - Master agent that can morph into any other agent
2. **Analyst** - Brainstorming coach and research specialist
3. **Product Manager (PM)** - PRD creation and planning
4. **Product Owner (PO)** - Epic management and story oversight
5. **Architect** - System architecture and technical design
6. **Design Architect** - UI/UX and frontend architecture
7. **Scrum Master (SM)** - Story generation and sprint management
8. **Developer** - Implementation and coding
9. **(Future agents can be added via configuration)**

### Agent Operating Modes
- **Interactive Mode**: User-directed, step-by-step guidance
- **YOLO Mode**: Autonomous execution with minimal intervention

## Build System

The project uses a Node.js build script to package agent assets for web deployment:

```bash
node build-web-agent.js
```

### What the Build Does:
1. Reads configuration from `build-web-agent.cfg.js`
2. Loads orchestrator prompt from `web-bmad-orchestrator-agent.md`
3. Discovers and bundles subdirectories in `bmad-agent/`
4. Skips `.ide.*` files (IDE-specific agents)
5. Creates consolidated `.txt` files in build directory
6. Outputs `agent-prompt.txt` and `agent-config.txt`

### Build Configuration (`build-web-agent.cfg.js`)
```javascript
module.exports = {
  orchestrator_agent_prompt: './bmad-agent/web-bmad-orchestrator-agent.md',
  agent_cfg: './bmad-agent/web-bmad-orchestrator-agent.cfg.md',
  asset_root: './bmad-agent/',
  build_dir: './build/'
};
```

## Key Innovations

1. **Persona-Based Task Distribution**: Agents adopt distinct personas rather than complex prompt engineering
2. **Configurable Agent Capabilities**: Define what each agent can and cannot do
3. **Template-Driven Artifact Creation**: Ensure consistent high-quality documentation
4. **Checklist-Based Quality Gates**: Automated verification at each workflow phase
5. **Context-Persistent Memory**: Story files maintain full history for agent continuity
6. **Task Modularization**: Reusable task definitions reduce prompt bloat
7. **Adaptable to Any LLM**: Framework works across different AI platforms
8. **IDE-Web Bridge**: Seamlessly work in both environments with appropriate agents
9. **Document Sharding**: Automatically break large documents into manageable pieces
10. **Dynamic Agent Loading**: No build step required for IDE orchestrator

## Usage Patterns

### Web-Based (Recommended for Planning/Design)
**Best for**: Brainstorming, PRD creation, architecture design

1. Use pre-built agent from `web-build-sample/` or run build script
2. Copy `agent-prompt.txt` to Gemini Gem or ChatGPT custom GPT instructions
3. Attach all `.txt` files from build folder
4. Interact using commands: `/help`, `/agents`, `/{agent-name}`

### IDE-Based (Recommended for Development)
**Best for**: Story implementation, testing, code development

1. Copy `bmad-agent/` folder to project root
2. Use standalone agents (`dev.ide.md`, `sm.ide.md`) OR
3. Set up `ide-bmad-orchestrator.md` for multi-persona capability
4. Leverage tasks for one-off specialized functions

### Hybrid Approach (Recommended)
- **Web agents** → Planning and design phases
- **IDE agents** → Development and testing phases
- Share documentation across both workflows

## Important Commands

### Web Orchestrator Commands
- `/help` - Contextual help
- `/agents` or `/agent-list` - Show all available agents
- `/{agent}` - Activate specific agent (e.g., `/pm`, `/architect`)
- `/exit` - Return to base orchestrator
- `/load-{agent}` - Force load an agent
- `/tasks` - List available tasks
- `/bmad {query}` - Query the base BMad orchestrator
- `/party-mode` - Group chat with all agents
- `/yolo` - Toggle autonomous mode
- `/doc-out` - Export full untruncated document

### IDE Orchestrator Usage
- Ask to list agents: "What agents are available?"
- Activate persona: "Become the Product Owner" or "Activate Curly"
- Perform task: "Create a PRD" or "Generate the next story"
- Switch personas: "I need to talk to the Architect now"

## Recent Development History

### What's Been Accomplished

**V3.1 Major Release** (Current)
- All IDE agents optimized to <6K characters for Windsurf compatibility
- Uber orchestrator (BMad) can morph into any specialized agent
- Drastic improvements to document and artifact generation
- Advanced LLM prompting techniques incorporated
- Configurable agent capabilities (define what agents can/cannot do)
- Enhanced quality control and checklist systems
- Improved guidance for web vs IDE usage

**Recent Fixes & Improvements** (Last 20 commits)
- Improved BMad agent helpfulness and guidance (025f59a, 918f0c8)
- Fixed orchestrator config file references (ca56866)
- JavaScript build script fixes (82bdb3d)
- Typo corrections (83eab78: 'close' → 'clone')
- IDE agent improvements (7037218)
- File naming consistency improvements (349a9ca)
- Help commands added to SM and dev IDE agents (f43bbd9)
- IDE orchestrator slash commands enhancement (551e524)
- Experimental core-dump task added (551e524)
- Checklist file path fixes (123382a: txt → md extension)
- Web orchestrator build fixes (dcc2858)
- Sharding improvements and AI feedback loops (7e84908)
- Task title fixes in configuration (e513ddf)

### What's Worked Well

✅ **Orchestrator Pattern**: Single agent morphing into multiple personas works excellently
✅ **Template System**: Consistent, high-quality artifact generation
✅ **Checklist Quality Gates**: Ensures thoroughness at each phase
✅ **Build System**: Clean packaging for web deployment
✅ **Standalone IDE Agents**: `dev.ide.md` and `sm.ide.md` provide focused functionality
✅ **Tool-Agnostic Design**: Successfully works across Gemini, ChatGPT, multiple IDEs
✅ **Knowledge Base**: Comprehensive 40KB bmad-kb.md provides excellent context
✅ **Demo Outputs**: Real-world examples help users understand workflow

### Challenges & Fixes

⚠️ **Windsurf File Size Limits**: Solved by optimizing agents to <6K characters
⚠️ **File Extension Inconsistencies**: Addressed through naming standardization
⚠️ **Build Script Bugs**: Fixed JavaScript issues in build-web-agent.js
⚠️ **Path References**: Updated after orchestrator config file renames
⚠️ **IDE Orchestrator Capabilities**: Required enhancements for full functionality
⚠️ **Documentation Links**: Fixed broken references after refactoring

## What's Next

### Planned Enhancements
1. **Python Build Script**: Alternative to Node.js for broader accessibility
2. **Full Workflow + Task Expansion**: Post-V3 enhancement for richer capabilities
3. **GitHub Copilot Support**: Complete integration (currently in development)
4. **Community Contributions**: Encourage and integrate user enhancements
5. **Additional Tasks**: Expand task library for more specialized functions
6. **Enhanced Documentation**: More examples and use case walkthroughs

### Potential Future Features
- Additional specialized agent personas
- More comprehensive IDE plugin recommendations
- Automated testing integration
- CI/CD pipeline templates
- Multi-project management capabilities
- Advanced course correction algorithms

## Key Files AI Assistants Should Read

When working on this project, prioritize reading these files:

### Essential Context
1. **README.md** - Quick start and overview
2. **This file (CLAUDE.md)** - Comprehensive AI context
3. **docs/instruction.md** - Detailed setup instructions (17.5KB)
4. **bmad-agent/data/bmad-kb.md** - Core knowledge base (40KB, 36+ topics)

### For Understanding Agents
5. **bmad-agent/web-bmad-orchestrator-agent.md** - Web orchestrator logic
6. **bmad-agent/web-bmad-orchestrator-agent.cfg.md** - Agent configurations
7. **bmad-agent/ide-bmad-orchestrator.md** - IDE orchestrator logic
8. **bmad-agent/personas/** - Individual agent personalities

### For Understanding Workflow
9. **docs/workflow-diagram.md** - Visual workflow representation
10. **demos/readme.md** - Example workflow walkthrough
11. **demos/v3-output-demo-files/** - Complete sample artifacts

### For Development
12. **build-web-agent.js** - Build system implementation
13. **build-web-agent.cfg.js** - Build configuration
14. **docs/CONTRIBUTING.md** - Contribution guidelines

## Common AI Assistant Tasks

### When Asked to Add a New Agent
1. Create persona file in `bmad-agent/personas/`
2. Add agent definition to relevant config file (web or IDE)
3. Define available tasks, templates, checklists
4. Add description and operating modes
5. Rebuild if for web deployment

### When Asked to Add a New Task
1. Create task file in `bmad-agent/tasks/`
2. Follow existing task structure and format
3. Reference necessary templates/checklists
4. Add task to relevant agent configurations
5. Update task mappings if needed

### When Asked to Fix Build Issues
1. Check `build-web-agent.cfg.js` paths are correct
2. Ensure no duplicate base filenames in subdirectories
3. Verify all referenced files exist
4. Check for `.ide.*` files that should be skipped
5. Run build and check console output

### When Asked to Improve Documentation
1. Read existing docs to understand style and tone
2. Maintain consistency with "Vibe CEO'ing" philosophy
3. Include practical examples
4. Reference actual file paths
5. Keep both web and IDE use cases in mind

## Testing Strategy

This project uses **demonstration-based validation** rather than traditional unit tests:

### Validation Methods
1. **Demo Files**: Complete end-to-end workflow examples in `demos/v3-output-demo-files/`
2. **Checklists**: Quality assurance checklists validate agent outputs
3. **Definition of Done**: Story completion verification
4. **Real-World Usage**: Community feedback and issue reports
5. **Agent Self-Validation**: Agents validate their own outputs against requirements

## Community & Contributions

- **Repository**: https://github.com/[owner]/BMAD-METHOD
- **Issues**: Bug reports and feature requests via GitHub Issues
- **Discussions**: GitHub Discussions for ideas and enhancements
- **Contributing**: See docs/CONTRIBUTING.md for guidelines
- **License**: See docs/LICENSE

### Contribution Areas
- New agent personas
- Additional tasks
- Enhanced templates
- Quality checklists
- IDE integrations
- Documentation improvements
- Bug fixes
- Example projects

## License

This project is open source. See `docs/LICENSE` for details. By contributing, you agree that your contributions will be licensed under the same license as the project.

## Notes for AI Assistants

### Coding Style
- Follow existing Markdown formatting conventions
- Use clear, descriptive names for new files
- Maintain consistent structure in agent definitions
- Document complex logic with comments
- Ensure all paths are relative and portable

### Communication Style
- Embrace "Vibe CEO'ing" philosophy in explanations
- Be clear and direct, avoid over-engineering
- Emphasize practical, actionable guidance
- Reference actual file paths and line numbers
- Maintain enthusiasm for AI-driven development

### Common Pitfalls to Avoid
- Don't create files with duplicate base names in same directory
- Don't forget to skip `.ide.*` files in web builds
- Don't break existing path references when renaming files
- Don't add agents without updating configuration files
- Don't exceed Windsurf's 6K character limit for IDE agents

## Quick Reference: File Naming Conventions

- **Personas**: `{role}.md` (web) or `{role}.ide.md` (IDE-specific)
- **Tasks**: `{action}-{object}.md` or `{purpose}-task.md`
- **Templates**: `{artifact}-tmpl.md`
- **Checklists**: `{artifact}-checklist.md` or `{role}-checklist.md`
- **Orchestrators**: `{platform}-bmad-orchestrator.md`
- **Configs**: `{orchestrator}.cfg.md`

## Version History

- **V3.1** (Current): Optimized agents, enhanced orchestrator, improved guidance
- **V3.0**: Introduced orchestrator pattern, configurable agents, build system
- **V2**: Enhanced templates, multiple agent personalities (legacy-archive/V2/)
- **V1**: Initial concept and basic agent framework (legacy-archive/V1/)

---

**For the latest updates and live demo**, see:
- Live demo transcript: https://gemini.google.com/share/41fb640b63b0
- Demo output files: `/demos/v3-output-demo-files/`

**Last Updated**: 2025-11-16
**Maintained By**: BMAD-METHOD Community
**Current Branch**: claude/add-project-documentation-01QW4C7mgjZ4fvjXbtL4Ud8p
