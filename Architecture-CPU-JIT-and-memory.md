# CPU, JIT, and memory

[Onboarding](Onboarding) · Next: [Devices, I/O, and time](Architecture-devices-IO-and-time)

## Executing the guest

[GuestEngine](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/guest_engine.h) is the ISA-neutral seam for running, inspecting state, serializing CPU/MMU state, resetting, sleeping, and invalidating compiled code. ARM and MIPS implementations are selected from machine metadata. [JitRunner](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/jit_runner.cpp) repeatedly dispatches the selected engine, manages host pause and guest deep sleep, and provides iteration-level diagnostics.

```mermaid
flowchart TD
  Loop["JitRunner"] --> Events["Engine services reset and interrupt state"]
  Events --> Lookup["Find translated block for execution context"]
  Lookup -->|"miss"| Compile["Fetch and decode guest instructions; emit native code"]
  Compile --> Native["Dispatch host x86 code"]
  Lookup -->|"hit"| Native
  Native -->|"valid direct successor"| Native
  Native -->|"boundary, exception, or chain exit"| Loop
```

The baseline host JIT is Win32/x86. ARM dispatch pins CPU state in ESI and ARM MMU state in EBX. These calling conventions are real code-generation contracts; porting to a different host architecture is more than changing a build target. [ArmJit](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/arm/arm_jit.cpp) synchronizes control state, handles reset/interrupt delivery, folds execution addresses where required, selects ARM or Thumb cache, and compiles on misses. MIPS has its own CP0, interrupt, and delay-slot rules rather than borrowing ARM's exception model.

## Why a PC alone is insufficient

[ARM block compilation](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/arm/arm_block_compiler.cpp) translates the first instruction fetch and tracks physical execution identity. Lookup considers execution mode, address-space context, and physical mapping. ARM and Thumb caches are separate. A guest VA reused by another process or remapped to new physical code must not accidentally execute an old block.

Generated blocks can chain directly to successors. They must still observe chain-exit conditions so host pause, reset, and interrupts regain control. Cache invalidation also interacts with generated return addresses and permanent trampolines: freeing the native code currently executing is unsafe. Follow existing deferred-flush and invalidation paths rather than adding a raw arena reset. See [arm_translation_cache.h](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/arm/arm_translation_cache.h).

## An instruction's memory access

```mermaid
flowchart TD
  VA["Guest virtual address and access kind"] --> MMU["ISA MMU: permissions and translation"]
  MMU -->|"fault"| Exception["Architectural guest exception"]
  MMU -->|"physical backing"| Backing["EmulatedMemory host mapping"]
  MMU -->|"MMIO route"| Router["PeripheralDispatcher: address and width"]
  Backing --> Access["Read or write RAM / readable ROM"]
  Router --> Handler["Device register handler"]
```

The ARM MMU models guest CP15 translation state and tables; MIPS has its own CP0-driven translation. [EmulatedMemory](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/cpu/emulated_memory.h) represents physical backing even where older parameter names say `vaddr`. Host allocations may be lazy. A read-only flash mapping can be readable through a host pointer while `TryTranslateWrite` refuses direct writes, allowing controller behavior to handle them.

In the ARM routed path, failed translation is not synonymous with MMIO: an explicit pending-I/O indication distinguishes a routed access from a fault. Physical address zero is valid. Stale pending-I/O state must not turn a later fault into an unrelated register access. [arm_routed_access.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/arm/arm_routed_access.cpp) routes supported byte, halfword, and word accesses.

Register access width, alignment, and exactly-once side effects matter. Retrying a guest instruction after a partial access must not pop a FIFO twice or acknowledge an interrupt twice. When debugging corruption, record the guest instruction, VA, translated PA, access width, permissions, and device side effect before changing the translation layer.

## Useful investigation split

If correct guest instructions produce the wrong CPU state, inspect decode/emission and architecture strategies. If the wrong bytes are fetched, inspect translation, backing, and invalidation. If the correct PA reaches a device with the wrong result, investigate that device. A host access violation is not automatically the guest's architectural data abort.
