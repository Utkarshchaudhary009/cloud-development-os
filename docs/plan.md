# Cloud Development OS — Implementation Plan

> **Status:** Planning.
>
> **Source of truth:** This file is the authoritative implementation plan for the Cloud Development OS. Repository code, issues, chat history, and agent memory must not silently override it.

## Project Goal

Build a repository-centric Cloud Development OS where every GitHub repository can have a corresponding cloud workspace.

Target experience:

```text
Cloud Development OS
        ↓
Repository list
        ↓
Click repository
        ↓
Find workspace
        ↓
Resume existing Sandbox OR create it
        ↓
Prepare repository
        ↓
Start selected Web IDE
        ↓
Expose required development services
        ↓
Open IDE / preview
        ↓
Develop
```

The first Web IDE integrations should include T3 Code and OpenCode, while the architecture remains open to other web-compatible IDEs and agent interfaces.

## Core Principles

1. **GitHub is the source of truth for code.**
2. **A workspace has stable identity independent of compute sessions.**
3. **Vercel Sandbox provides isolated cloud compute.**
4. **Persistent Sandbox state allows workspaces to survive stopped sessions.**
5. **The OS is Web-IDE-agnostic.**
6. **HTTP and WebSocket connectivity are first-class.**
7. **One workspace can run multiple development services and exposed ports.**
8. **Stopped workspaces are normal and resumable.**
9. **Every phase ends in real verification.**
10. **Build the smallest useful Cloud Development OS before SaaS complexity.**

---

# Phase 1 — Project Foundation

**Goal:** Establish the application architecture, data model, runtime, and development workflow.

### Tasks

- [ ] Create the TypeScript/Bun project structure.
- [ ] Configure strict TypeScript.
- [ ] Configure linting and formatting.
- [ ] Define frontend/backend boundaries.
- [ ] Define repository data model.
- [ ] Define workspace data model.
- [ ] Define service and port data model.
- [ ] Define Web IDE provider/adapter interface.
- [ ] Define workspace lifecycle states.
- [ ] Configure test infrastructure.
- [ ] Document initial architecture.

### Deliverable

A buildable repository with typed abstractions for repositories, workspaces, services, and Web IDEs.

### Verification

- [ ] `bun install` succeeds.
- [ ] Typecheck succeeds.
- [ ] Lint/format checks succeed.
- [ ] Tests execute.
- [ ] Core models compile and serialize correctly.

---

# Phase 2 — GitHub Repository Integration

**Goal:** Display repositories available to the authenticated user.

### Tasks

- [ ] Implement GitHub authentication.
- [ ] Fetch accessible repositories.
- [ ] Display repository name and owner.
- [ ] Display default branch.
- [ ] Store canonical repository identity.
- [ ] Handle private repositories.
- [ ] Handle GitHub API failures.
- [ ] Define repository refresh behavior.

### Deliverable

The dashboard displays the user's accessible GitHub repositories.

Example:

```text
My Repositories

cloud-development-os
cloud-port-expose
agy-usage
opencode-antigravity-auth
```

### Verification

- [ ] Authenticated GitHub account loads.
- [ ] Public repository loads.
- [ ] Private repository loads.
- [ ] Repository metadata is correct.
- [ ] Unauthorized repository access is rejected.
- [ ] API failure produces an actionable error.

---

# Phase 3 — Workspace Model

**Goal:** Create a persistent logical workspace associated with a repository.

### Tasks

- [ ] Define workspace schema.
- [ ] Map repository → workspace.
- [ ] Generate stable workspace IDs.
- [ ] Define lifecycle state transitions.
- [ ] Store sandbox identity.
- [ ] Store workspace timestamps.
- [ ] Store workspace configuration.
- [ ] Define workspace deletion semantics.
- [ ] Prevent accidental duplicate workspaces.

### Deliverable

Example:

```text
Repository
    ↓
agy-usage
    ↓
Workspace
    ↓
workspace_abc123
```

### Verification

- [ ] Repository can create a workspace.
- [ ] Repository resolves to the correct workspace.
- [ ] Workspace ID remains stable.
- [ ] Duplicate creation is safely handled.
- [ ] Workspace deletion is deterministic.

---

# Phase 4 — Vercel Sandbox Provisioning

**Goal:** Provision a persistent Vercel Sandbox for each workspace.

### Tasks

- [ ] Configure Vercel authentication on the server.
- [ ] Create named persistent Sandboxes.
- [ ] Store sandbox identity.
- [ ] Configure runtime.
- [ ] Configure workspace resources.
- [ ] Configure persistence and snapshot retention policy.
- [ ] Implement sandbox lookup.
- [ ] Implement sandbox resume.
- [ ] Implement sandbox stop.
- [ ] Handle expired snapshots/sandboxes.
- [ ] Handle sandbox creation failures.

### Deliverable

A workspace owns a recoverable Vercel Sandbox.

Target:

```text
Workspace
   ↓
workspace-agy-usage
   ↓
Persistent Vercel Sandbox
```

### Verification

- [ ] Workspace creates a Sandbox.
- [ ] Sandbox receives expected configuration.
- [ ] Sandbox can be stopped.
- [ ] Sandbox can be resumed.
- [ ] Files survive stop/resume.
- [ ] Expiration is detected correctly.
- [ ] Creation/resume failures are surfaced.

---

# Phase 5 — Repository Bootstrap

**Goal:** Turn a Sandbox into a usable development workspace.

### Tasks

- [ ] Authenticate GitHub repository access.
- [ ] Clone repository.
- [ ] Preserve Git metadata.
- [ ] Detect runtime.
- [ ] Detect package manager.
- [ ] Install dependencies.
- [ ] Configure workspace directory.
- [ ] Detect existing workspace state.
- [ ] Define repository synchronization policy.
- [ ] Avoid unnecessary reinstallation on resume.

### Deliverable

A newly created workspace contains a usable working copy of its GitHub repository.

### Verification

- [ ] Public repository clones.
- [ ] Private repository clones.
- [ ] `git status` works.
- [ ] Dependencies install successfully.
- [ ] Existing files survive resume.
- [ ] Resume does not unnecessarily recreate the repository environment.

---

# Phase 6 — Development Service Manager

**Goal:** Manage processes running inside a workspace.

### Tasks

- [ ] Define service model.
- [ ] Start services.
- [ ] Stop services.
- [ ] Restart services.
- [ ] Detect crashed services.
- [ ] Track internal ports.
- [ ] Assign semantic service roles.
- [ ] Track readiness state.
- [ ] Store process metadata.
- [ ] Define service startup dependencies.

Example:

```text
Workspace
│
├── T3
│    └── :3773
│
├── Next.js
│    └── :3000
│
└── API
     └── :4000
```

### Deliverable

The Cloud Development OS knows what services are running and whether they are ready.

### Verification

- [ ] Service starts.
- [ ] Service stops.
- [ ] Service restarts.
- [ ] Crash is detected.
- [ ] Port collision is detected.
- [ ] Readiness state is accurate.

---

# Phase 7 — Port Exposure

**Goal:** Make workspace development services reachable from the browser.

### Tasks

- [ ] Configure Sandbox exposed ports.
- [ ] Implement service → port mapping.
- [ ] Generate public service URLs.
- [ ] Store external URLs.
- [ ] Detect unavailable exposed ports.
- [ ] Define URL access/security policy.
- [ ] Prevent cross-workspace access.

### Deliverable

Example:

```text
Workspace: agy-usage

T3
https://<sandbox-domain>/...

Frontend
https://<sandbox-domain>/...

API
https://<sandbox-domain>/...
```

### Verification

- [ ] T3 port is reachable.
- [ ] Frontend port is reachable.
- [ ] API port is reachable.
- [ ] HTTPS requests work.
- [ ] Workspace isolation works.
- [ ] Unavailable service reports the correct state.

---

# Phase 8 — Web IDE Provider System

**Goal:** Introduce a provider abstraction so the workspace is not coupled to one IDE.

### Tasks

- [ ] Define Web IDE provider interface.
- [ ] Define provider metadata model.
- [ ] Define provider startup contract.
- [ ] Define provider readiness contract.
- [ ] Define provider port requirements.
- [ ] Define browser handoff contract.
- [ ] Define provider-specific authentication/session handling.
- [ ] Add T3 Code provider.
- [ ] Add OpenCode provider.
- [ ] Document how future providers are added.

### Deliverable

A workspace can select an IDE without changing the core workspace lifecycle.

Target:

```text
Workspace
   │
   ├── T3 Code provider
   ├── OpenCode provider
   └── Future provider
```

### Verification

- [ ] Provider interface is implemented.
- [ ] T3 provider starts successfully.
- [ ] OpenCode provider starts successfully where supported.
- [ ] Provider readiness is detected.
- [ ] Provider URL/handoff is generated correctly.
- [ ] Core workspace code remains provider-agnostic.

---

# Phase 9 — T3 Code Integration

**Goal:** Make T3 Code the first fully verified Web IDE integration.

### Tasks

- [ ] Pin a verified T3 Code release.
- [ ] Install T3 inside the workspace.
- [ ] Configure T3 port.
- [ ] Start T3 automatically.
- [ ] Verify T3 HTTP connectivity.
- [ ] Verify T3 WebSocket connectivity.
- [ ] Implement T3 browser handoff.
- [ ] Handle T3 startup failure.
- [ ] Handle T3 restart.

### Deliverable

Clicking a repository and choosing T3 opens its cloud development environment.

Target:

```text
Click agy-usage
       ↓
Start/resume workspace
       ↓
Start T3
       ↓
Wait for readiness
       ↓
Open T3 Web
```

### Verification

- [ ] T3 starts.
- [ ] T3 Web connects.
- [ ] WebSocket connection works.
- [ ] Terminal works.
- [ ] Filesystem access works.
- [ ] Git works.
- [ ] Agent/provider requests can complete.
- [ ] Browser handoff works.
- [ ] Stop/resume followed by T3 restart works.

---

# Phase 10 — OpenCode Integration

**Goal:** Add OpenCode as the second verified Web IDE/coding interface.

### Tasks

- [ ] Pin a verified OpenCode version.
- [ ] Define OpenCode startup configuration.
- [ ] Configure required ports.
- [ ] Implement OpenCode readiness detection.
- [ ] Implement OpenCode browser handoff.
- [ ] Document authentication/session requirements.
- [ ] Handle OpenCode restart.

### Deliverable

A user can choose OpenCode for a workspace without changing the workspace itself.

### Verification

- [ ] OpenCode starts.
- [ ] OpenCode web interface is reachable.
- [ ] Workspace filesystem is accessible.
- [ ] Terminal/development workflow works.
- [ ] Agent requests can complete.
- [ ] Stop/resume followed by OpenCode restart works.

---

# Phase 11 — One-Click Workspace Launcher

**Goal:** Combine repository, workspace, Sandbox, services, and selected IDE into one workflow.

### Tasks

- [ ] Implement `Open Workspace`.
- [ ] Detect workspace state.
- [ ] Create or resume Sandbox.
- [ ] Bootstrap repository when necessary.
- [ ] Start required services.
- [ ] Start selected IDE.
- [ ] Wait for readiness.
- [ ] Generate IDE handoff.
- [ ] Redirect user.
- [ ] Stream startup status to the UI.
- [ ] Handle startup cancellation.

### Deliverable

The core experience works:

```text
Dashboard
    ↓
Click repository
    ↓
Workspace starting...
    ↓
Sandbox ready
    ↓
Repository ready
    ↓
IDE ready
    ↓
Open IDE
```

### Verification

- [ ] First launch works.
- [ ] Second launch resumes existing workspace.
- [ ] Stopped workspace resumes correctly.
- [ ] T3 opens successfully.
- [ ] OpenCode opens successfully where supported.
- [ ] Startup failures are visible.
- [ ] No manual infrastructure setup is required for normal launch.

---

# Phase 12 — Workspace Dashboard

**Goal:** Make the Cloud Development OS useful beyond simply launching an IDE.

### Tasks

- [ ] Workspace status indicator.
- [ ] Sandbox status.
- [ ] Running services.
- [ ] Service URLs.
- [ ] Start/stop workspace.
- [ ] Restart workspace.
- [ ] Choose Web IDE.
- [ ] Open preview.
- [ ] Open GitHub.
- [ ] Display current branch.
- [ ] Display last activity.
- [ ] Display workspace errors.

### Deliverable

Example:

```text
agy-usage
────────────────────────────

● Online

IDE
[ T3 Code ] [ OpenCode ]

Services
Frontend       [ Open ]
API            [ Open ]

GitHub         [ Open ]

Branch: main

[ Stop Workspace ]
```

### Verification

- [ ] Status reflects real state.
- [ ] Start works.
- [ ] Stop works.
- [ ] Restart works.
- [ ] IDE selection opens the correct workspace.
- [ ] Service buttons open the correct service.
- [ ] GitHub opens the correct repository.

---

# Phase 13 — Persistence & Resume

**Goal:** Make the system feel like a persistent cloud computer rather than an ephemeral container.

### Tasks

- [ ] Define stopped workspace semantics.
- [ ] Implement resume-on-open.
- [ ] Detect expired snapshots.
- [ ] Recover expired workspace from GitHub.
- [ ] Preserve workspace metadata.
- [ ] Preserve tool configuration where supported.
- [ ] Define cleanup policy.
- [ ] Add workspace activity tracking.

### Deliverable

```text
Monday
  ↓
Work on project
  ↓
Stop workspace

Tuesday
  ↓
Click project
  ↓
Resume
  ↓
Continue working
```

### Verification

- [ ] Files survive stop/resume.
- [ ] Git history survives stop/resume.
- [ ] Workspace metadata survives.
- [ ] Selected IDE can restart after resume.
- [ ] Expired workspace can be recreated from GitHub.

---

# Phase 14 — Reliability & Security

**Goal:** Make the Cloud Development OS dependable and safe.

### Tasks

- [ ] Workspace authorization.
- [ ] Repository authorization.
- [ ] Sandbox authorization.
- [ ] Service authorization.
- [ ] IDE session protection.
- [ ] Session expiration.
- [ ] Rate limiting.
- [ ] Audit logging.
- [ ] Secret redaction.
- [ ] Failure recovery.
- [ ] Concurrent workspace protection.
- [ ] Cross-workspace isolation tests.

### Verification

- [ ] Unauthorized user cannot open a workspace.
- [ ] User cannot access another workspace.
- [ ] Tokens do not appear in logs.
- [ ] Expired sessions are rejected.
- [ ] Concurrent starts do not create duplicate workspaces.
- [ ] Workspace failure can be recovered.

---

# Phase 15 — Cloud Development OS Readiness

**Goal:** Turn the project into a reusable cloud development platform rather than a T3 launcher.

### Tasks

- [ ] Define workspace service API.
- [ ] Define workspace templates.
- [ ] Define project-specific startup commands.
- [ ] Support multiple dev servers.
- [ ] Support multiple exposed ports.
- [ ] Support project environment variables.
- [ ] Support workspace health checks.
- [ ] Support workspace cloning/forking.
- [ ] Support workspace deletion/recreation.
- [ ] Define extension points for other IDEs/agents.
- [ ] Document the complete architecture.

### Deliverable

A repository becomes a complete cloud development environment:

```text
GitHub Repository
       ↓
Cloud Workspace
       ↓
Persistent Vercel Sandbox
       ├── Git
       ├── Terminal
       ├── T3 Code
       ├── OpenCode
       ├── Dev Servers
       ├── APIs
       ├── Previews
       └── Other compatible Web IDEs
```

The final platform is not fundamentally dependent on T3 or OpenCode. They are provider integrations on top of a generic workspace model.

### Verification

- [ ] Repository can create a complete cloud workspace.
- [ ] Workspace can run multiple development services.
- [ ] Multiple Web IDE providers can be selected.
- [ ] Workspace can be stopped and resumed.
- [ ] Workspace can be recreated from GitHub.
- [ ] End-to-end repository → workspace → IDE → development flow is repeatable.

---

# Definition of Done

The Cloud Development OS is considered ready for personal production use only when:

- [ ] GitHub repository discovery works.
- [ ] Repository → workspace mapping works.
- [ ] Persistent Vercel Sandbox provisioning works.
- [ ] Repository bootstrap works.
- [ ] Services can be managed.
- [ ] Multiple ports can be exposed.
- [ ] T3 Code works through the required HTTP/WebSocket paths.
- [ ] OpenCode works where supported.
- [ ] The provider abstraction remains IDE-agnostic.
- [ ] One-click repository → workspace → IDE flow works.
- [ ] Stop/resume works.
- [ ] Workspace authorization works.
- [ ] Secrets are protected.
- [ ] Failure recovery works.
- [ ] The workflow can be recreated from GitHub.
