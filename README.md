# Zero_Tick
**Not just a kill command — it erases the concept of "living" from Minecraft itself.**

Normal commands deal damage, trigger death events, and hope the entity plays along. **Zero_Tick** bypasses all of that and cuts off life at the engine level: it strips an entity's tick loop, memory references, entity storage entries, network visibility, and spawn factory — silently sealing it out of the world before it can even exist again.

- **Engine-Level Erasure:** Removes non-player entities directly from tick lists, lookups, chunk sections, and active factories instead of fighting their health bars or death hooks.
- **Unbreakable Heartbeat:** Runs independently of the Forge EventBus through a direct server tickable loop, daemon watchdog, and vanilla datapack seal.
- **Anti-Resurrection Seal:** Locks out blacklisted UUIDs, IDs, classes, and entity types every single tick, with selective custom payload filtering and reversible factory locks.
- **Zero Collateral:** Players stay completely untouched. Water, lava, gravity, redstone, and block ticks continue running as if nothing happened.

*Built for Forge 1.20.1 · Created by GorkemPrime*
