# Creative Control MCP

## Purpose

Creative Control MCP is a Windows-first MCP gateway that lets an AI agent inspect, plan and execute controlled workflows across creative applications. It is intended for production workflows involving image editing, video, audio, 3D, CAD and game development.

The gateway does not pretend that every application has the same automation interface. Each application is represented by an adapter that declares its capabilities, prerequisites, supported operations and verification strategy.

## Goals

- Provide one MCP entry point for multiple creative applications.
- Make application capabilities discoverable by the agent.
- Represent domain experts as reusable specialist profiles rather than separate processes.
- Support inspect, plan, preview and execute modes.
- Keep destructive actions behind explicit confirmation.
- Reuse a shared project workspace and artifact registry.
- Make integrations independently testable and replaceable.

## Non-goals

- Automatically install commercial applications or plugins.
- Bypass application licensing, login or security prompts.
- Guarantee identical automation coverage across applications.
- Let an agent silently overwrite files, publish media or delete projects.
- Replace the applications' own renderers, compilers or editors.

## Architecture

```text
MCP host / AI agent
        |
        v
Creative Control Gateway
  |       |       |       |
Photoshop  Blender  Godot  Unreal
 adapter    adapter  adapter  adapter
        |
 Windows process, scripting and UI automation
        |
 local project workspace and artifact registry
```

The gateway owns MCP tools, specialist selection, permission checks, execution mode and audit events. Adapters own application-specific commands and state inspection. A specialist profile contributes domain instructions, preferred tools, validation rules and output expectations.

## Adapter tiers

Adapters use the strongest available integration in this order:

1. Official application API, scripting runtime or plugin.
2. Project files, command-line interface or headless process.
3. Windows UI automation for actions that cannot be reached reliably otherwise.

Every adapter reports its tier and whether the operation is verified, simulated or best-effort.

## MCP surface

Core tools:

- `list_apps`: show configured applications and availability.
- `inspect_app`: inspect an application's version, open project and capabilities.
- `list_specialists`: list specialists for an application or domain.
- `select_specialist`: create a specialist-scoped work session.
- `inspect_workspace`: inspect files, projects and known artifacts.
- `plan_workflow`: turn a user request into ordered application actions.
- `preview_workflow`: render the planned actions without changing application state.
- `execute_workflow`: execute an approved plan with a confirmation token.
- `verify_workflow`: inspect outputs and report failed checks.
- `get_execution_log`: return actions, outputs, warnings and verification results.

Resources:

- `creative://apps`
- `creative://specialists`
- `creative://workspace`
- `creative://sessions/{session_id}`

## Specialist registry

Specialists are data-driven profiles with a stable identifier, description, preferred tools, constraints, checklist and verification rules.

Initial specialist families:

- Photoshop: digital photography, drawing, retouching, compositing, banners, marketing, UI assets and game assets.
- Lightroom: RAW photography, catalog management, batch treatment, color and export.
- Premiere Pro and Sony Vegas: vlogs, cinema editing, VFX, synchronization, transitions, chroma key, color and subtitles.
- After Effects: motion design, compositing, VFX, tracking, keying and animation.
- Audition: dialogue cleanup, sound design, mixing, mastering and synchronization.
- Blender, Cinema 4D and 3ds Max: modeling, topology, UV, textures, materials, lighting, rigging, animation and rendering.
- AutoCAD: 2D drafting, layers, blocks, technical documentation and 3D CAD workflows.
- Godot and Unreal Engine: gameplay, level design, UI, physics, shaders, animation, optimization, build and publishing.

Profiles remain advisory. The adapter and permission layer remain authoritative over what can execute.

## Safety model

Modes:

- `inspect`: read state and metadata only.
- `plan`: produce actions without executing them.
- `preview`: produce a dry-run and expected file changes.
- `execute`: run only an approved plan.

The gateway requires confirmation for overwrites, deletes, renders, exports, publishing, application installs, project migrations and any action outside an approved workspace root. Credentials and license data are never returned in tool output or logs.

Each execution records the application, specialist, action, command tier, input artifacts, output artifacts, timestamps, confirmation state and verification result.

## Windows runtime

The first runtime uses Python, subprocess management, PowerShell where useful, and adapter-specific scripting. UI automation is isolated behind an interface so it can be replaced by a more reliable plugin or API later. Long renders and exports run as jobs with status polling rather than blocking MCP requests indefinitely.

## Delivery phases

### Phase 1: Gateway foundation

- Python MCP server over stdio.
- Adapter and specialist interfaces.
- JSON registry for applications and specialists.
- Workspace boundaries, plan/preview/execute modes and audit log.
- Mock adapters for tests.

### Phase 2: First integrations

- Photoshop adapter.
- Blender adapter.
- Godot adapter.
- Unreal Engine adapter.

These cover the user's initial game and asset workflow while exercising image, 3D and game-engine capabilities.

### Phase 3: Media and design integrations

- Premiere Pro, After Effects and Audition.
- Lightroom.
- Sony Vegas.

### Phase 4: CAD and extended 3D integrations

- Cinema 4D.
- 3ds Max.
- AutoCAD.

## Verification

The project must have unit tests for registry resolution, specialist selection, path permissions, plan confirmation and adapter failures. Mock adapters verify gateway behavior without requiring commercial applications. Each real adapter gets a local capability probe and a small fixture project before it is marked verified.

## Open decisions

- Exact application versions supported on the Windows host.
- Whether the gateway runs as a local service or only as an MCP stdio subprocess.
- Which Windows UI automation library is acceptable for fallback operations.
- Whether the artifact registry uses JSON files first or SQLite from the beginning.

