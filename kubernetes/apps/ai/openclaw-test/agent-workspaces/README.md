# Agent Workspace Files

SOUL.md and AGENTS.md for each multi-agent specialist.

## Deployment

These files need to be copied into each agent's workspace directory on the openclaw-test pod:

```bash
# Copy all agent workspace files into the pod
kubectl cp talos-mixed/kubernetes/apps/ai/openclaw-test/agent-workspaces openclaw-test-<pod>:/home/node/.openclaw/ -n ai --container=openclaw
```

Or copy individually:

```bash
kubectl exec -n ai openclaw-test-<pod> -- mkdir -p /home/node/.openclaw/workspace-{planner,ideator,surveyor,coder,writer,reviewer,scout}

kubectl cp talos-mixed/kubernetes/apps/ai/openclaw-test/agent-workspaces/planner/SOUL.md openclaw-test-<pod>:/home/node/.openclaw/workspace-planner/SOUL.md -n ai
# ... repeat for each agent
```

After copying, restart the openclaw pod to pick up the new files:
```bash
kubectl rollout restart deployment/openclaw-test -n ai
```

## Agents

| Agent      | Role                  |
|------------|-----------------------|
| Planner    | Architecture, design  |
| Ideator    | Creative alternatives |
| Surveyor   | Tool/library research |
| Coder      | Implementation        |
| Writer     | Documentation         |
| Reviewer   | Quality gate          |
| Scout      | Security              |
