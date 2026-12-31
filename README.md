# Pokémon Ultra Sun 60 FPS (Azahar)

60 FPS patch for **Pokémon Ultra Sun (v1.2 only)** on the **Azahar** emulator, for PC and Android. Game speed is unchanged: walking, animations, effects, text and battles keep their original 30 FPS timing, and frame-locked minigames (**Ultra Warp Ride** and **Mantine Surf**) automatically fall back to native 30 FPS while active and return to 60 FPS when you exit.

**This mod was created with AI.** It is directed and tested in game by one person, so treat it as an early test release.

## Latest Release: v0.2.1
- Fixed hard freeze during the Water Z-Move (**Hydro Vortex**) caused by battle `TaskSystem::Update` running two-phase cleanup callbacks on odd 60 FPS frames (`cave_bt_parity` now skips `TaskSystem::Update` and `SeqSystem::Update` on odd frames for exact 30 Hz lockstep, and halves `BtlvObject_Gfmdl`/`BtlvObject_Effect` release countdowns).
- Fixed battle camera glitches/flicker when panning over Pokémon (`BaseCamera::UpdateAnimation` two-sample quaternion NLERP + eye/projection interpolation & hard-cut hold, plus `Battle.cro` pan/transition tween speed fixes).
- Fixed **Ultra Space / Ultra Wormholes** (`LunaSolDive.cro`) and **Mantine Surf** (`MantainSurf.cro`) running too fast via automatic native 30 FPS fallback on CRO load/unload.
- Added spring-bone negative-damping NaN safety guard.
- Note on **Pokémon Ultra Moon**: Ultra Moon v1.2 (`00040000001B5100`) has different `code.bin` offsets, so this `code.ips` only works on Ultra Sun v1.2 (`00040000001B5000`). The build spec is now fully symbol-based to support building an Ultra Moon v1.2 patch in the future.

Download and install instructions are on the [Releases](../../releases) page.

This is an unofficial fan project and is not affiliated with Nintendo, Game Freak or The Pokémon Company. It contains no game data.
