# Claude Code Guidelines for DICOM Capacitor

## Project-Specific Agents

This project has custom agents in `.claude/agents/`:

| Agent | Purpose |
|-------|---------|
| `@domain-expert-advisor` | Consult for specialized guidance on features before implementing changes |
| `@dotnet-code-reviewer` | Review .NET/C# code after implementation, before committing |

These agents are invoked using the Task tool with the appropriate `subagent_type`.

## Implementation Workflow

When given a task that involves implementing, modifying, planning, or debugging features, follow this workflow:

### Phase 1: Feature Discovery

1. **Examine the Feature Documentation**
   - First, look at `/docs/features/` to understand the project's feature landscape
   - Each feature folder contains comprehensive documentation:
     - `README.md` - Feature overview and scope
     - `complete-call-tree.md` - All function calls with line numbers
     - `conditionals.md` - Every branching decision
     - `code-snippets.md` - Actual implementation code
     - `error-paths.md` - Error handling
     - `state-mutations.md` - State changes

2. **Identify Relevant Features**
   - Determine which existing features the request might:
     - Be a part of (extending existing functionality)
     - Leverage (using existing capabilities)
     - Interact with (touching shared components)

3. **For New Features**
   - Search for similar or related feature documentation
   - Identify patterns and shared components to reuse
   - Avoid duplicating existing functionality

### Phase 2: Domain Expert Consultation

For each relevant **feature** (not sub-feature) identified:

1. **Consult @domain-expert-advisor**
   - Launch `@domain-expert-advisor` via the Task tool for specialized guidance
   - Provide the **feature's** documentation folder path (e.g., `/docs/features/store-forward/`)
   - The expert will automatically:
     - Identify relevant sub-features within that feature
     - Spawn its own sub-feature experts recursively
     - Gather and synthesize all sub-expert advice
     - Return comprehensive guidance covering the entire feature tree

2. **One Expert Per Feature**
   - You only need to create ONE domain expert per top-level feature
   - Do NOT manually create experts for sub-features (the feature expert handles this internally)
   - Example: For store-forward, create one expert for `/docs/features/store-forward/`
     - That expert will internally consult: image-reception, caching, delivery, duplicate-handling, expiry-cleanup

3. **Multiple Features = Multiple Feature-Level Consultations**
   - If the task touches multiple features (e.g., store-forward AND filter-system)
   - Create one domain expert for each top-level feature
   - Each expert recursively handles its own sub-features

4. **Synthesize Expert Advice**
   - Combine recommendations from all feature-level experts
   - Identify any conflicting advice and resolve it
   - Note common concerns raised across features

### Phase 3: Implementation Planning

1. **Analyze Actual Code**
   - Expert advice informs but doesn't replace code analysis
   - Read the actual source files referenced by experts
   - Verify assumptions against current implementation
   - Check for recent changes not yet in documentation

2. **Create Implementation Plan**
   - Follow best practices established in the codebase
   - Consider:
     - File organization and naming conventions
     - Error handling patterns
     - Logging standards
     - Test requirements
   - Document the plan before implementing

### Phase 4: Implementation

1. **Follow the Plan**
   - Implement changes according to the plan
   - Handle all edge cases from `conditionals.md`
   - Implement proper error handling from `error-paths.md`

2. **Maintain Consistency**
   - Match existing coding style (see AGENTS.md)
   - Use established patterns for similar operations
   - Keep changes focused and minimal

### Phase 5: Quality Assurance

1. **Code Review**
   - After implementation, launch `@dotnet-code-reviewer` via the Task tool to get feedback
   - The agent will automatically review uncommitted git changes
   - Review feedback for:
     - Code quality issues
     - Security concerns
     - Performance implications
     - Missing edge cases
     - .NET best practices violations

2. **Address Feedback**
   - Fix all critical issues identified in the review
   - Re-review if significant changes were made

3. **Testing**
   - Run relevant tests (see AGENTS.md for test commands)
   - Add new tests for new functionality
   - Ensure no regressions

### Phase 6: Documentation Update

After implementation is complete and tested, update the feature documentation:

1. **Identify Affected Sub-Features**
   - Based on files changed, determine which sub-features in `/docs/features/` need updates
   - Each source file typically maps to one or more sub-features

2. **Update Documentation Files**
   - Follow the standards in [DOCUMENTATION-STANDARDS.md](./docs/features/DOCUMENTATION-STANDARDS.md)
   - For each affected sub-feature, update:
     - `complete-call-tree.md` - If function calls changed
     - `conditionals.md` - If branching logic changed
     - `code-snippets.md` - If patterns changed
     - `state-mutations.md` - If state handling changed
     - `error-handling.md` - If error paths changed
     - `data-flow.md` - If inputs/outputs changed
     - `README.md` - If entry points or key functions changed

3. **Verify Line Numbers**
   - All `{File}:{Line}` references must match the actual source code
   - Read the source files to verify accuracy

4. **Minimal vs Full Updates**
   - For small changes: Update only the specific sections affected
   - For large refactors: Regenerate the entire sub-feature documentation

## Feature Documentation Structure

The `/docs/features/` directory is organized by feature:

```
docs/features/
├── store-forward/           # Core DICOM routing
│   ├── image-reception/     # Storage SCP
│   ├── caching/             # File state management
│   ├── delivery/            # Destination delivery
│   ├── duplicate-handling/  # Duplicate detection
│   └── expiry-cleanup/      # Automatic cleanup
├── filter-system/           # Bobulator filters
│   ├── route-filter/        # Conditional routing
│   ├── mutate-filter/       # Tag transformations
│   ├── sort-filter/         # Series reordering
│   └── ...
├── configuration/           # YAML config system
├── worklist/                # Worklist SCP
├── query-retrieve/          # Q/R SCP
├── storage-commitment/      # Storage Commitment
├── deployment/              # Platform deployment
└── activation/              # Licensing system
```

Each sub-feature contains agent-ready documentation that enables specialized understanding.

## Quick Reference

### When to Launch @domain-expert-advisor

| Scenario | Action |
|----------|--------|
| Adding to existing feature | Launch `@domain-expert-advisor` for that feature |
| Fixing a bug | Launch `@domain-expert-advisor` for the affected feature |
| New feature using existing code | Launch `@domain-expert-advisor` for related features |
| Performance optimization | Launch `@domain-expert-advisor` for affected feature |
| Refactoring | Launch `@domain-expert-advisor` for all affected features |

### Example Workflow

```
User: "Add a new duplicate handling policy that quarantines duplicates"

Phase 1-2: Discovery & Expert Consultation
1. Check /docs/features/ → store-forward feature contains duplicate-handling
2. Launch @domain-expert-advisor with /docs/features/store-forward/
   └── Expert internally spawns more @domain-expert-advisor agents for:
       ├── image-reception (how duplicates are detected)
       ├── duplicate-handling (core policy logic)
       └── caching (where quarantined files go)
   └── Expert synthesizes all sub-expert advice and provides implementation plan

Phase 3-4: Planning & Implementation
3. Read actual code to verify current implementation
4. Plan implementation following expert guidance
5. Implement changes

Phase 5: Quality Assurance
6. Launch @dotnet-code-reviewer
7. Fix any issues identified
8. Run tests

Phase 6: Documentation Update
9. Update affected docs (duplicate-handling/, caching/):
   - Add new conditional to conditionals.md
   - Update call tree with new quarantine path
   - Add state mutation for quarantine directory
```

```
User: "Add mutation support for Q/R responses"

Phase 1-2: Discovery & Expert Consultation
1. Check /docs/features/ → query-retrieve AND filter-system are relevant
2. Launch TWO @domain-expert-advisor agents:
   └── @domain-expert-advisor with /docs/features/query-retrieve/
   └── @domain-expert-advisor with /docs/features/filter-system/
3. Combine advice from both feature experts

Phase 3-5: Implement, Review, Test
4. Plan implementation considering both domains
5. Implement changes
6. Launch @dotnet-code-reviewer, fix issues, run tests

Phase 6: Documentation Update
7. Update affected docs (query-retrieve/, filter-system/mutate-filter/)
```

## Project-Specific Guidelines

See [AGENTS.md](./AGENTS.md) for:
- Build and test commands
- Project structure
- Coding style
- Architecture essentials
- Security considerations

See [DOCUMENTATION-STANDARDS.md](./docs/features/DOCUMENTATION-STANDARDS.md) for:
- Feature documentation structure
- Required files for atomic sub-features
- How to write complete-call-tree.md, conditionals.md, etc.
- How to update documentation after implementation
- Quality checklist for documentation
