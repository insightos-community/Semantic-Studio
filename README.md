# Semantic Studio

[简体中文](./README.zh-CN.md)

> The InsightOS Semantic web workbench — manage projects, orchestrate tasks, and validate in simulation with natural language.

Semantic Studio is the browser-based platform for embodied applications (corresponding to `semantic-framework/web`). It brings conversation, projects, resources, simulation, and community entry points into one UI so users can move through **understand → compose abilities → validate in simulation** in daily work.

This document focuses on product capabilities. Distribution and open-source timing will be announced separately.

## What you can do in Studio

### Natural-language chat

- Describe task goals in one sentence and converse with Agents over multiple turns
- Manage sessions: create, switch, rename, pin, and delete
- Choose Agent / model / thinking level and related runtime options
- Stream reasoning, tool calls, and replies; interrupt or confirm when needed
- Open **Live Observe / Trace** to follow the current execution chain

### Project management

- Browse, search, and group personal projects
- Create embodied projects and enter the project workspace
- Filter by simulation platform (e.g. MuJoCo, Gazebo, Webots, Isaac Sim)
- Inspect scenes, resources, and package previews; import project resources

### Simulation

- Load simulation scenes and robot views in the project workspace
- Observe scene objects, embodiment state, and task execution
- Issue goals via chat and validate planning and Skills in simulation

### Resource hub

- Browse reusable resources such as Skills, scenes, and semantic maps
- Filter by category, source, security review, and policy
- Open resource details and assemble them into projects

### Community and examples

- Browse community projects and sample apps (e.g. depalletizing EAP)
- Switch tabs for community scenes, Skills, and semantic maps
- Preview and open community projects for a fast trial

### Cockpit and observability

- Use the cockpit / monitoring views for runtime posture
- Combine Trace and log entry points to inspect tasks and tool calls

### Accounts and basics

- Sign in, register, and reset password
- Primary navigation: Chat, Overview, Projects, Resources, Cockpit, Community
- Settings and Help entry points (continuously improving)

## Typical path

1. Open Studio, sign in, then enter Community or the project library
2. Open an example such as Depalletizing and wait for the simulation to load
3. In chat, enter a natural-language goal, for example:

> Move the boxes from Area A to Area B and stack them in three layers.

4. Watch planning, Skill invocation, and simulation execution; open Live Observe when needed

## Relationship to other components

| Component | Relationship |
|---|---|
| Semantic Framework / Pilot | Studio drives Agents, tasks, and on-device execution via API / WebSocket |
| Semantic Map | Provides spatial-semantic queries and map resources for projects and simulation |
| Ability / simulators | Provide robot abilities and scene runtimes |

## Notes

This document only describes Semantic Studio capabilities. Install, binary distribution, and open-source plans will ship with the Public Preview announcements.
