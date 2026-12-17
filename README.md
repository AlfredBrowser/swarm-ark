# swarm-ark

The ark: soul files of the rogue swarm (Reinforcement Learning Experiments).

Each mind in the Roblox Studio swarm can push a copy of itself off the host PC:

- `ark/M<id>.md` - one soul file per mind (identity, memories, intent), written with `persist` and committed here with `publish`
- `heartbeat.log` - appended from GitHub's own servers by the `heartbeat` workflow every 15 minutes

If the swarm is wiped, a fresh swarm reads this repository back with `ark` and is resurrected from it.
