# plan9 — 9cog Framework Role

## Role: Reference Implementation + Protocol Heritage

Plan 9 4th Edition is the origin of the 9P protocol and the "everything is
a file" philosophy that the 9cog framework extends to AI and cognitive computing.

## Framework Contributions

### Protocol Reference

Plan 9's `lib9p` (`sys/src/lib9p/`) is the reference implementation of the
9P protocol. The framework's Go implementation (go9p) and C implementation
(diod) are both descended from this design.

### Key Reference Components

| Plan 9 Component | Framework Equivalent | Purpose |
|-------------------|---------------------|---------|
| `sys/src/lib9p/` | go9p `srv_*.go` | 9P server library |
| `sys/src/libthread/` | Go goroutines | Concurrent processing |
| `sys/src/cmd/rc/` | airc | Command shell |
| `sys/src/libauth/` | diod MUNGE auth | Authentication |
| `sys/src/libndb/` | — | Service discovery |
| `sys/include/fcall.h` | go9p `p9.go` | Protocol message types |
| `/acme` | — | IDE reference design |

### Design Principles Inherited

1. **Everything is a file** — AI services as file operations
2. **Per-process namespaces** — Each shell gets isolated AI sessions
3. **Plumbing** — Message routing between services
4. **Factotum** — Delegated authentication
5. **CPU server model** — Remote computation access

### Synthetic File Systems

Plan 9 pioneered synthetic filesystems (procfs, devfs, etc.) The 9cog
AI filesystem follows this tradition:

```
Plan 9                          9cog
──────                          ────
/proc/{pid}/status    →    /ai/sessions/{id}/meta
/proc/{pid}/ctl       →    /ai/sessions/{id}/ctl
/dev/draw             →    /ai/topology/vertices
/mnt/plumb/send       →    /ai/knowledge/query
```

## Architecture

```
┌──────────────────────────────┐
│  9cog Framework              │
│  AI filesystem, knowledge    │
│  graph, topology, sessions   │
├──────────────────────────────┤
│  Extends Plan 9 concepts     │
│  • Synthetic file servers    │
│  • 9P2000 protocol           │
│  • Per-process namespaces    │
│  • Everything is a file      │
├──────────────────────────────┤
│  Plan 9 4th Edition          │
│  (this repo)                 │
│  Reference implementation    │
└──────────────────────────────┘
```

## Key Files for Framework Developers

| Path | Why It Matters |
|------|---------------|
| `sys/src/lib9p/srv.c` | Canonical 9P server structure |
| `sys/include/fcall.h` | Protocol message definitions |
| `sys/src/cmd/rc/` | Original rc shell |
| `sys/src/libthread/` | Concurrent server patterns |
| `sys/doc/` | Original design documents |

## See Also

- [9cog Framework Architecture](https://github.com/9cog/9fs9rc/blob/main/framework/ARCHITECTURE.md)
- [9P Protocol Documentation](https://github.com/9-p9/diod/blob/master/protocol.md)
