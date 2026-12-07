```text
    **** COMMODORE 64 BASIC V2 ****

 64K RAM SYSTEM  38911 BASIC BYTES FREE

READY.
L┌"PCOLIS",8,1

SEARCHING FOR PCOLIS
LOADING
READY.
R╭
```

## Lead developer for 30 years. Low level since day one.

I write code that talks straight to the metal, and I make it last.

The demoscene spirit never left me. I'm still obsessed with optimization and SIMD, and with every
new technique that makes code **simpler and faster at the same time**. KISS and performance aren't a trade-off.
They're the same discipline.

### 🎚️ Zenon Media: 30 years and counting

I've been **lead developer at Zenon Media** for three decades, and the go-to person for the hard stuff:
the audio stack all the way down to the bits, plus plenty of other topics most people would rather not touch.

Most of that work is proprietary, so it isn't on this page. Here's what I can say about it:

- **Real-time, low-latency audio**: the layer where a missed deadline is something you hear
- **Code that has to run for years**, not demos that run for three minutes
- **Leading the team** and owning the architecture, the performance and the hard calls
- **Shipping**, again and again, on every platform we need

### ⚙️ Toolbox

- **Languages:** C++26, C, assembly
- **Libraries:** STL, Boost
- **Performance:** SIMD, lock-free concurrency, cache-aware data layouts
- **Platforms:** multi-platform by design, standard C++ first
- **Toolchain:** CMake, Ninja, LLVM / clang, clangd, clang-tidy, vcpkg, doctest, GitHub / GitLab CI
- **Craft:** KISS and Clean Code. Fast code doesn't have to be unreadable.
- **Always on the lookout:** new language features and tools that cut complexity and cycles at the same time
- **AI:** prompting is part of my toolkit, like a debugger or a profiler. Same rigor, much faster.

### 🐛 Upstream

Found and reported an ABI incompatibility between **clang-cl** and the latest **MSVC STL** (`std::strong_ordering`):
[microsoft/STL#6504](https://github.com/microsoft/STL/issues/6504) ·
[llvm/llvm-project#237188](https://github.com/llvm/llvm-project/issues/237188) ·
fix in [llvm/llvm-project#237634](https://github.com/llvm/llvm-project/pull/237634)

### 🗺️ Memory map

```text
$0000  TI-99/4A ...... BASIC. Picked over the VIC-20. Then came Hebdogiciel. The first GOTO.
$1000  C64 / CPC ..... 6502 and Z80 assembly. Among one of the first to crack Ocean's
                       CPC protection, built on the Z80's R register.
$2000  Amiga ......... 68000 assembly using SEKA, my home turf. Lead coder of Ackerlight,
                       arguably Europe's #1 Amiga group in 1989.
$3000  Game dev ...... Wings of Glory, an Amiga remake of 1942. Reached RC, never released.
$4000  PC ............ x86 assembly, then C, then C++. Rust is next.
$5000  Zenon Media ... Lead developer. 30 years and counting.
$FFFC  RESET ......... Back to C64 demos, for the love of real optimization and challenge.
```

> *The scene taught me that one cycle matters.
> Modern C++ taught me that abstractions can be free.
> AI taught me to go 10x faster without giving up either.*

### 📡 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Patrick%20Colis-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patrick-colis-9670b42/)

