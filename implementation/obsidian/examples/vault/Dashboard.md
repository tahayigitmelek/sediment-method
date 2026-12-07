---
type: system
status: settled
origin: human_generated
aliases: [Sediment Dashboard]
---

# Dashboard

> Live views. Each block uses Obsidian's own Search plugin (` ```query `), no plugin needed. Switch to Reading view (`Cmd+E`) to see the results. `Templates/` and `Inbox/_trash/` are left out.

## Inbox (waiting for settle)

```query
path:Inbox -path:"Inbox/_trash"
```

## Raw notes

```query
path:Notes [status:raw]
```

## AI generated

```query
[origin:ai_generated] -path:Templates -path:Logs
```

## Mixed

```query
[origin:mixed] -path:Templates
```

## Origin missing

```query
path:Notes -[origin]
```

## Bedrock

```query
[status:bedrock]
```

## Open questions

```query
path:Notes "[!question]"
```
