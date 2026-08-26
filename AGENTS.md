# Cloud Development OS — Agent Instructions

## 0 · Golden Rules

1. **Plan-as-code:** `docs/plan.md` is the single source of truth. Code follows the plan; the plan never silently follows code.
2. **Plan first:** Any architectural change, new integration, or meaningful feature must be added to `docs/plan.md` before implementation.
3. **Verification earns progress:** `[x]` means the stated verification actually ran and passed. Never mark work complete from reasoning alone.
4. **One phase at a time:** Implement the smallest viable slice of the current phase. Do not implement future-phase features speculatively.
5. **GitHub is the source of truth for code:** A Vercel Sandbox is a disposable/recoverable workspace, not the canonical repository.
6. **Workspace state and compute state are different:** Persistent files may survive after a sandbox session stops; never assume a running process survives.
7. **Secrets never belong in repositories, URLs, logs, or client-side source.**
8. **The OS is IDE-agnostic:** T3 Code, OpenCode, and other web-based IDEs are integrations, not the definition of the workspace.
9. **Infrastructure failures must be explicit:** Never fake an online/ready state when the workspace is actually unavailable.
10. **Prefer reversible infrastructure:** Workspaces must be restartable and recreatable from GitHub.

## 1 · Product Definition

The Cloud Development OS provides a personal cloud workspace for each repository.

Target experience:

```text
Open Cloud Development OS
        ↓
See repositories
        ↓
Click repository
        ↓
Start or resume workspace
        ↓
Vercel Sandbox becomes available
        ↓
Repository becomes available
        ↓
Start selected Web IDE
        ↓
Expose required development services
        ↓
Open the IDE / preview
        ↓
Continue development
```

The user should not need to manually configure SSH, router port forwarding, public IP addresses, Docker port forwarding, or repeated repository provisioning.

## 2 · Core Architecture Rules

### Workspace abstraction

A repository maps to a logical workspace:

```text
GitHub repository
        ↓
Workspace
        ↓
Persistent Vercel Sandbox
        ↓
Development processes
```

The workspace identity must not depend on a sandbox session ID, container ID, process ID, or ephemeral URL.

### Compute abstraction

Treat Vercel Sandbox as disposable compute:

```text
Workspace
   │
   ├── persistent filesystem
   └── current compute session
```

The system must support running → stopped → resumed without losing workspace identity or recoverable state.

### GitHub source of truth

GitHub is canonical. Clearly distinguish:

```text
Committed GitHub state
Local sandbox state
Uncommitted changes
```

Never assume an uncommitted sandbox filesystem is recoverable forever.

## 3 · Web IDE Architecture

The workspace must support multiple web-based development interfaces.

Examples include:

- T3 Code
- OpenCode web interfaces
- VS Code Web-compatible environments
- Future compatible web IDEs

Use an adapter/provider abstraction rather than hard-coding T3 into the workspace model:

```text
Workspace
   │
   ├── IDE adapter → T3 Code
   ├── IDE adapter → OpenCode
   └── IDE adapter → future IDE
```

An IDE must be able to declare:

- how it starts
- which ports it uses
- how readiness is detected
- how its browser URL is generated
- which authentication/session handoff it needs

The workspace itself must remain IDE-agnostic.

## 4 · Development Service Rules

A workspace may expose multiple development services.

Typical roles:

```text
3773 → T3
3000 → Next.js
5173 → Vite
4000 → API
8000 → Python service
```

Track services semantically rather than assuming that a port number identifies a service.

A service should have:

```text
name
role
internalPort
externalUrl
processState
readinessState
```

Do not expose a service merely because something happens to listen on a port.

## 5 · Workspace Lifecycle

Authoritative lifecycle:

```text
stopped
   ↓
starting
   ↓
bootstrapping
   ↓
starting-services
   ↓
online
```

Failure states:

```text
starting → failed
online   → stopping → stopped
```

A stopped workspace is normal, not an error.

A temporary compute/session failure must not imply loss of workspace identity.

## 6 · Bootstrap Rules

First-time workspace:

```text
Create persistent sandbox
        ↓
Prepare runtime
        ↓
Authenticate repository access
        ↓
Clone repository
        ↓
Install dependencies
        ↓
Install/configure development tools
        ↓
Start selected IDE/services
        ↓
Expose required ports
        ↓
Persist workspace metadata
```

Subsequent workspace:

```text
Resume sandbox
        ↓
Check filesystem
        ↓
Apply repository sync policy
        ↓
Start required processes
        ↓
Expose required ports
        ↓
Return ready state
```

Never blindly reinstall everything on every resume.

## 7 · Authentication & Security

Security is part of correctness.

Never:

- put GitHub, Vercel, or IDE credentials in public URLs
- put provider secrets in browser code
- log raw tokens
- persist long-lived credentials unnecessarily
- trust arbitrary workspace IDs from the browser
- allow one workspace to access another workspace

Prefer:

- server-side credentials
- short-lived tokens
- least-privilege GitHub access
- server-side authorization
- workspace-scoped credentials
- secure browser sessions
- explicit authorization before workspace start

## 8 · Error Model

Every workspace operation must distinguish authentication, authorization, sandbox, repository, bootstrap, service startup, port exposure, IDE, and infrastructure failures.

Errors must:

- identify the failing subsystem
- explain the failure safely
- provide an actionable recovery step
- never leak secrets

Example:

```text
Workspace failed to start.

Subsystem: sandbox
Reason: compute quota unavailable

Next step: stop another workspace or retry when capacity is available.
```

## 9 · Verification Standards

Minimum gate before phase completion:

- typecheck passes
- lint/format checks pass
- relevant automated tests pass
- phase-specific verification passes
- real Vercel Sandbox behavior is tested where applicable
- real IDE HTTP/WebSocket behavior is tested where applicable
- security-sensitive flows test both authorized and unauthorized paths

Mocks are not sufficient as the only proof for important infrastructure boundaries.

## 10 · Testing Strategy

### Unit

Test workspace state transitions, repository mapping, authorization, sandbox metadata, service registration, URL generation, and configuration validation.

### Integration

Test:

```text
Cloud OS backend
      ↓
Vercel Sandbox
      ↓
workspace bootstrap
```

and:

```text
workspace
      ↓
selected Web IDE
      ↓
HTTP / WebSocket
```

### End-to-end

The highest-value test is:

```text
Create workspace
      ↓
Start sandbox
      ↓
Clone repository
      ↓
Start IDE
      ↓
Expose IDE
      ↓
Open IDE
      ↓
Connect successfully
      ↓
Edit file
      ↓
Run terminal command
      ↓
Git status shows modification
```

Also test stop/resume and recovery from a failed compute session.

## 11 · Git Workflow

Before every commit:

```text
Inspect → Implement → Verify → Sync plan → Commit
```

Commit format:

```text
phase N: <short description>
```

Documentation-only progress:

```text
docs: update phase N progress
```

Never commit secrets, tokens, private keys, or local environment files.

## 12 · Scope Control

Do not build these early:

- multi-user SaaS
- billing
- multi-region orchestration
- Kubernetes
- complex autoscaling
- marketplace/plugin systems
- enterprise RBAC
- analytics dashboards
- team collaboration

First prove:

```text
repository → workspace → sandbox → one working Web IDE → usable development environment
```

Then generalize.

## 13 · Completion Rule

A phase is complete only when:

1. every task is `[x]`
2. every verification item is `[x]`
3. implementation matches the phase deliverable
4. tests/checks actually ran and passed
5. `docs/plan.md` accurately describes the verified state

When uncertain: leave the checkbox unchecked and report what remains unverified.
