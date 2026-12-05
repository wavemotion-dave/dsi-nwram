# DSi NWRAM Allocator

Allocates a **256 KB** or **512 KB** block of semi-fast "New" Working RAM (**NWRAM**) for Nintendo DSi homebrew programs.

> **License:** Copyright © 2026 Dave Bernazzani (`wavemotion-dave`). You are free to use and modify these routines in any way you see fit, provided `wavemotion-dave` is thanked profusely.

---

## Overview

The Nintendo DSi features **768 KB** of *New Working RAM* (NWRAM), of which **512 KB** is generally available to homebrew programs. The older DS Lite and DS Phat lack NWRAM, containing only legacy WRAM (which is much smaller and typically dedicated to the ARM7 processor).

### Why Use NWRAM?
* **32-bit Bus Width:** Fast throughput even without caching.
* **Ideal for Bulk Data & LUTs:** Great for storing large lookup tables or staging memory buffers to copy in and out of Main RAM.
* **Cache Friendly:** Because NWRAM is uncached by default, accessing it relieves pressure on the preciously small ARM9 data cache—preventing large reads/writes from evicting active data lines.
* **No Bus Contention:** ARM7 and DMA transfers can continue on their merry way.

---

## API Usage

### `ptr = WRAM_Allocate(WRAM_SIZE_256K or WRAM_SIZE_512K)`

Returns a pointer to the start of a **256 KB** or **512 KB** chunk of NWRAM when running in DSi mode. 

* **DSi Mode:** Returns a valid memory pointer to the allocated NWRAM block.
* **DS Lite / DS Compatibility Mode (e.g., R4 flashcarts):** Returns `NULL`.

---

## ARM9 Memory Timings Comparison

*Measurements are in **33.51 MHz bus cycles**.*

> **Notes:**
> * **Clock Ratio:** `1 bus cycle` = `2 ARM9 CPU cycles` @ 67 MHz, or `4 ARM9 CPU cycles` @ 134 MHz (DSi Mode).
> * **Access Types:** **`Nxx`** = Non-Sequential (the next read is *not* immediately after the previous address); **`Sxx`** = Sequential (e.g., `S32` is a 32-bit sequential read).

| Attribute | Main RAM (Cache Hit) | Main RAM (Miss / Uncached) | LCD VRAM (`VRAM_x_LCD`) | DSi NWRAM (Banks A, B, C) |
| :--- | :--- | :--- | :--- | :--- |
| **Bus Width** | 32-bit (Internal) | 16-bit | 16-bit | **32-bit** |
| **Data Read (N32 / S32)** | 0.5 / 0.5 cyc *(1 CPU cyc @ 67MHz)* | 23 cyc (fill) / 10 N32, 2 S32 | 5 cyc / 2 cyc | **4 cyc / 1 cyc** |
| **Data Read (N16 / S16)** | 0.5 / 0.5 cyc | 23 cyc (fill) / 9 N16, 1 S16 | 4 cyc / 1 cyc | **4 cyc / 1 cyc** |
| **Code Fetch (N32)** | 0.5 cyc | 23 cyc (fill) / 9 cyc (uncached) | 5 cyc | **4 cyc** |
| **CPU Writes (32-bit)** | ~0.5 cyc *(if WB not full)* | ~10 N32 / 2 S32 *(stalls on WB)* | 5 N32 / 2 S32 *(bypasses WB)* | **4 N32 / 1 S32** *(bypasses WB)* |
| **8-bit Writes** | Supported | Supported | Ignored on ARM9 | **Supported** |
| **Bus Contention** | None | Yes *(ARM7 & DMA)* | None in LCDC mode *(+1 if BG/OBJ/Tex)* | **None** *(Exclusive to core/DSP)* |
| **MPU Cacheability** | Cached (`0x02000000`) | Uncached (`+0x00800000` mirror) | Uncached | **Uncached** *(default libnds)* |

### Key Takeaways
* **Write Buffer (WB):** The ARM9 uses an 8-word Write Buffer. Main RAM is write-through, meaning bulk writes stall down to `2 cycles/word`. NWRAM bypasses the WB entirely.
* **2× Sequential Throughput:** NWRAM achieves double the sequential 32-bit throughput compared to VRAM and uncached Main RAM (`1 cycle` vs. `2 cycles` per word).
* **Cache Miss Penalty:** Main RAM cache misses fetch an entire 8-word (32-byte) cache line, costing roughly `23–24 bus cycles`.
