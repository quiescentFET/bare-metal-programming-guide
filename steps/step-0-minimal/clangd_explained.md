- **`--target=arm-none-eabi`** — Sets the compilation target to ARM, with no OS ("none") and the embedded ABI ("eabi").

- **`-mcpu=cortex-m4`** — Generates code specifically for the Cortex-M4 processor. Enables the instruction set and scheduling optimizations for that CPU.

- **`-mthumb`** — Use the Thumb instruction set (16/32-bit mixed) instead of the full 32-bit ARM instruction set. Cortex-M4 only supports Thumb-2, so this is required.

- **`-mfloat-abi=hard`** — Use hardware floating-point calling conventions — float arguments are passed in FPU registers (`s0`, `s1`, etc.) rather than integer registers. Requires an FPU to be present.

- **`-mfpu=fpv4-sp-d16`** — Specifies the exact FPU type: FPv4 single-precision with 16 double-word registers. This matches the Cortex-M4's built-in FPU. "sp" means single-precision only (no hardware double support).
