---
title: "512 Bytes of Chaos: Full DakaRand in a Boot Sector"
subtitle: "How I got DakaRand's full SHA-256 → scrypt → AES-CTR chain running without an operating system"
date: 2026-12-22T00:52:00+03:00
draft: false
lightgallery: true
featuredImage: "/dakarand/dakarand-hero.png"
featuredImagePreview: "/dakarand/dakarand-banner.png"
featuredImageLightgallery: true
featuredImageCaption: "DakaRand on bare metal: PIT/TSC timing samples, SHA-256, scrypt, and AES-CTR."
authors: ["Thuri"]
tags: ["dakarand", "boot-sector", "entropy", "scrypt", "aes", "low-level", "x86"]
summary: "Notes from getting Dan Kaminsky's DakaRand pipeline running on bare metal: PIT/TSC jitter, SHA-256, scrypt, and AES-CTR from a two-stage boot image."
toc:
    enable: true
    auto: false
code:
    maxShownLines: 300
images: ["/dakarand/dakarand-hero.png"]
description: "Building full DakaRand on bare metal: a 512-byte boot sector, a protected-mode stage 2, PIT/TSC jitter sampling, SHA-256, scrypt, and AES-CTR."
---

I wanted to see how much of Dan Kaminsky's DakaRand could run before an OS exists. Not just the timing sampler, but the whole thing: collect jitter, run it through SHA-256, feed that into scrypt, and use the result as an AES-CTR key.

It turns out all of it fits in a small bootable image. The first sector is a real 512-byte boot sector. It loads a 7 KB stage 2, which switches to 32-bit protected mode, grabs timing samples from the PIT and the TSC, runs the crypto, and prints the final 32 bytes to VGA text memory.

<!-- more -->

I split the code between assembly for the boot path and freestanding C for the crypto. The parts that matter are below.

## The pipeline

DakaRand has a few entropy modes. I followed the RDTSC one: measure a fixed sleep with `rdtsc`, turn the cycle deltas into bits, and hash everything. On a normal OS that sleep is `usleep(1000)`. On bare metal it's a PIT one-shot of about a millisecond.

The flow looks like this:

{{< mermaid >}}
flowchart LR
    A["PIT2 one-shot<br/>~1 ms"] --> B["RDTSC before / after"]
    B --> C["raw 32-bit delta"]
    C --> D["popcount parity"]
    D --> E{"two samples differ?"}
    E -->|yes| F["accept bit = !a"]
    E -->|no| G["discard pair"]
    C --> H["SHA-256 transcript"]
    F --> H
    H --> I["32-byte kesha"]
    I --> J["scrypt<br/>N=32768 r=8 p=1"]
    J --> K["64-byte scrypt output"]
    K --> L["AES-256-CTR<br/>key=first 32 bytes IV=0"]
    L --> M["32-byte output"]
{{< /mermaid >}}

The parameters I ended up using:

| Stage | Setting | Value |
| --- | --- | --- |
| Timing source | PIT channel 2 + TSC | one-shot count `1193` ≈ 1 ms |
| Raw sample | low 32 bits of `rdtsc` delta | `uint32_t` |
| Bit extraction | `popcount(sample) & 1` | parity bit |
| Debiasing | two samples `a`, `b`; accept only if `a != b` | output `!a` |
| Transcript | SHA-256 over raw samples + accepted bits | 32-byte `kesha` |
| KDF | scrypt, salt = 32 zero bytes, `dkLen=64` | `N=32768`, `r=8`, `p=1` |
| Expansion | AES-256-CTR, key = `sk[0:32]`, IV = zero | 32-byte output |

The core of the original loop is small enough to keep the same structure here:

```c
for (i = 0; i < 32; i++) {
    bits = 0;
    while (bits < 8) {
        ra = sample();
        rb = sample();
        sha256_update(&c, &ra, 4);
        sha256_update(&c, &rb, 4);
        a = popcount(ra) & 1;
        b = popcount(rb) & 1;
        if (a != b) {
            bit = a ? 0 : 1;
            sha256_update(&c, &bit, 1);
            bits++;
        }
    }
}
```

Most of the boot image is scaffolding around that loop. There is no OS, no libc, no OpenSSL, and no scheduler to sleep on.

## Why there are two stages

The compiled stage 2 is 7,040 bytes. That isn't going to fit in a 512-byte boot sector, so the image is split in two. Stage 1 is a real-mode sector at `0x7C00`; stage 2 is the protected-mode payload, loaded at `0x10000`.

{{< image src="/dakarand/dakarand-memory-map.png" caption="The boot image layout: a 512-byte stage 1 loads stage 2 at 0x10000. Stage 2 enters 32-bit protected mode and gives scrypt a 32 MB V buffer at 0x01000000." alt="Boot architecture and memory map for the DakaRand boot image" >}}

The handoff between the two stages looks like this:

{{< mermaid >}}
sequenceDiagram
    participant BIOS
    participant S1 as Stage 1 at 0x7C00
    participant S2 as Stage 2 at 0x10000
    participant PM as Protected mode
    participant C as stage2_main
    BIOS->>S1: load sector 0 and jump
    S1->>S1: INT 13h load 64 sectors
    S1->>S2: far jump 1000:0000
    S2->>PM: A20, GDT, CR0.PE
    PM->>C: flat 32-bit call
    C->>C: PIT/TSC → SHA-256 → scrypt → AES-CTR
{{< /mermaid >}}

### Stage 1: loading stage 2

Stage 1 uses BIOS `int 13h` to load 64 sectors from the 1.44 MiB floppy image into `1000:0000`. Stage 2 only needs 14 sectors, but 64 sectors gives 32 KiB of room and keeps the loader simple. The CHS loop starts at cylinder 0, head 0, sector 2, then walks through 18 sectors per track, flips to head 1, and moves to the next cylinder.

```x86asm {title="stage1.S", open=true}
.code16
.intel_syntax noprefix

.set STAGE2_SECTORS, 64          # 32 KiB, enough for the full stage2

.global _start
_start:
    # normalize CS:IP to 0000:7cxx in case the BIOS entered via 07c0:0000
    .byte 0xea
    .word real_start
    .word 0x0000

real_start:
    cli
    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7c00
    sti
    cld

    mov [boot_drive], dl

    # load STAGE2_SECTORS sectors starting at sector 2 into 1000:0000
    mov ax, 0x1000
    mov es, ax
    xor bx, bx
    xor ch, ch
    xor dh, dh
    mov cl, 2
    mov bp, STAGE2_SECTORS

read_loop:
    mov byte ptr [retries], 3
retry:
    mov ax, 0x0201
    mov dl, [boot_drive]
    int 0x13
    jnc ok
    xor ah, ah
    mov dl, [boot_drive]
    int 0x13
    dec byte ptr [retries]
    jnz retry
    jmp fail

ok:
    add bx, 512
    inc cl
    cmp cl, 19
    jb next
    mov cl, 1
    inc dh
    cmp dh, 2
    jb next
    xor dh, dh
    inc ch
next:
    dec bp
    jnz read_loop

    # jump to 1000:0000
    mov ax, 0x1000
    push ax
    xor ax, ax
    push ax
    retf

fail:
    mov al, 'E'
    mov ah, 0x0e
    int 0x10
hang:
    cli
    hlt
    jmp hang

boot_drive: .byte 0
retries:    .byte 0

code_end:
.fill 510 - (code_end - _start), 1, 0
.word 0xaa55
```

The first far jump is there because some BIOSes enter the sector through `07c0:0000` while others use `0000:7c00`. Without normalizing CS, the absolute addresses linked at `0x7C00` are wrong. Failed `int 13h` reads get a disk reset and up to three retries. The last two bytes are `55 aa`, and the sector is linked at `0x7C00` so the absolute symbols resolve.

### Stage 2: getting into protected mode

Stage 2 is linked at `0x10000` and starts in 16-bit real mode. It turns on A20, loads a three-entry GDT, sets `CR0.PE`, and jumps to a flat 32-bit code segment. Then it sets up flat data segments, moves the stack to `0x90000`, zeroes `.bss`, and calls `stage2_main()`.

```x86asm {title="stage2_start.S", open=true}
.code16
.intel_syntax noprefix

.global _start
_start:
    cli
    cld

    # fast A20 gate
    in al, 0x92
    or al, 0x02
    and al, 0xfe
    out 0x92, al

    # 32-bit address prefix: stage2 lives above 64 KiB
    .byte 0x67, 0x0f, 0x01, 0x15
    .long gdt_desc

    mov eax, cr0
    or eax, 1
    mov cr0, eax

    # far jump to selector 0x08 with a 32-bit offset
    .byte 0x66, 0xea
    .long pm_entry
    .word 0x0008

.code32
pm_entry:
    mov ax, 0x10
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ss, ax
    mov esp, 0x00090000
    cld

    mov edi, offset __bss_start
    mov ecx, offset __bss_end
    sub ecx, edi
    xor eax, eax
    rep stosb

    call stage2_main

hang:
    cli
    hlt
    jmp hang

.align 8
gdt:
    .quad 0x0000000000000000
    .quad 0x00cf9a000000ffff      # 0x08: flat 32-bit code
    .quad 0x00cf92000000ffff      # 0x10: flat 32-bit data
gdt_end:

gdt_desc:
    .word gdt_end - gdt - 1
    .long gdt
```

The raw bytes around `lgdt` are there because stage 2 sits above 64 KiB. In `.code16`, a normal `lgdt [gdt_desc]` uses a 16-bit displacement and truncates `0x10070`. The `0x67` address-size prefix plus a 32-bit displacement fixes that. The far jump needs `0x66` for the same reason: `pm_entry` is at `0x10024`, not a 16-bit offset.

Stage 1 loads stage 2 into `1000:0000`, but the C code is linked at flat `0x10000`. That works because selector `0x08` has a zero base and selector `0x10` is a flat data segment. In real mode `1000:0000` and in protected mode `0x08:0x10000` are the same physical byte.

## Sampling PIT2 with RDTSC

The timing probe is simple: start a PIT channel 2 one-shot, read `rdtsc`, wait for the PIT output to go high, read `rdtsc` again, and subtract.

{{< image src="/dakarand/dakarand-clock-jitter.png" caption="One probe: PIT channel 2 is programmed for a one-shot delay, RDTSC is read before and after polling OUT high, and the resulting 32-bit delta is reduced to one parity bit." alt="PIT channel 2 one-shot timing measured with RDTSC" >}}

The PIT runs at `1,193,182 Hz`. Channel 0 is tied to the BIOS timer interrupt, so I used channel 2, the one normally wired to the PC speaker. Port `0x61` bit 0 is the channel 2 gate, bit 1 is the speaker data enable, and bit 5 is the channel 2 OUT status. Writing `0xB0` to port `0x43` selects channel 2, lobyte/hibyte, mode 0, binary. The count goes to port `0x42`.

Count `1193` is close enough to one millisecond:

```text
1193 / 1,193,182 Hz = 999.85 microseconds
```

Mode 0 makes OUT go low when the control word is written and go high when the counter reaches zero. That gives a clean timing window:

```c
static inline u8 inb(u16 port) {
    u8 v;
    __asm__ volatile("inb %1, %0" : "=a"(v) : "Nd"(port));
    return v;
}
static inline void outb(u16 port, u8 v) {
    __asm__ volatile("outb %0, %1" :: "a"(v), "Nd"(port));
}
static inline u32 rdtsc_low(void) {
    u32 lo, hi;
    __asm__ volatile("rdtsc" : "=a"(lo), "=d"(hi));
    return lo;
}

u32 daka_sample_raw(void) {
    u32 t0, t1;
    outb(0x43, 0xb0);                     /* PIT2, mode 0, lobyte/hibyte */
    outb(0x42, (u8)(DAKA_PIT_COUNT & 0xff));
    outb(0x42, (u8)(DAKA_PIT_COUNT >> 8));
    t0 = rdtsc_low();
    while ((inb(0x61) & 0x20) == 0) { }   /* wait for PIT2 OUT high */
    t1 = rdtsc_low();
    return t1 - t0;
}
```

That delta bounces around. Interrupts land in the middle of the polling loop, DRAM refresh and bus arbitration add their own delays, and the PIT and TSC are separate oscillators anyway. Two probes back to back on the same machine won't return the same cycle count.

Only the low 32 bits are kept. At 3 GHz, a 1 ms window is around 3,000,000 cycles, so there's plenty of headroom. The original `measure_usleep_with_rdtsc()` also casts the 64-bit difference down to an `int`.

## Turning deltas into bits

A raw delta isn't uniform. It's a big number with a noisy low end, and the lowest bit can easily be biased. DakaRand takes the parity of the popcount instead:

```c
static u32 pop_parity(u32 x) {
    x ^= x >> 16;
    x ^= x >> 8;
    x ^= x >> 4;
    x ^= x >> 2;
    x ^= x >> 1;
    return x & 1;
}
```

That squeezes 32 bits down to one: `1` for an odd number of set bits, `0` for even.

A single parity bit can still be biased. DakaRand takes two samples, `a` and `b`, and throws both away if their parities match. If they differ, it accepts `!a`:

| `a` | `b` | Result |
| --- | --- | --- |
| 0 | 0 | reject |
| 1 | 1 | reject |
| 0 | 1 | accept bit `1` |
| 1 | 0 | accept bit `0` |

{{< mermaid >}}
flowchart TD
    A["sample a"] --> B["sample b"]
    B --> C{"a == b?"}
    C -->|yes| D["discard both"]
    D --> A
    C -->|no| E["accept bit = !a"]
    E --> F["feed accepted bit to SHA-256"]
{{< /mermaid >}}

```c
a = count_ones(raw_a) & 1;
b = count_ones(raw_b) & 1;
if (a != b) {
    a ? SHA256_Update(&hashctx, &zero, 1)
      : SHA256_Update(&hashctx, &one, 1);
    bits++;
}
```

The raw samples are hashed whether or not the pair is accepted. A rejected pair still contains timing information, so dropping it before hashing would throw entropy away. The boot version follows the original here.

## Hashing everything, including rejected pairs

The SHA-256 stage hashes more than the 256 accepted bits. For each pair, `raw_a` goes in as four native little-endian bytes, then `raw_b`, and then if the parities differ, one more byte for the accepted bit. The loop stops once 32 output bytes have been filled, which works out to 256 accepted bits.

{{< mermaid >}}
flowchart LR
    RA["raw_a<br/>4 bytes LE"] --> H["SHA-256 update"]
    RB["raw_b<br/>4 bytes LE"] --> H
    RA --> P{"a != b?"}
    RB --> P
    P -->|yes| BIT["bit byte<br/>0 or 1"] --> H
    H --> K["kesha<br/>32 bytes"]
{{< /mermaid >}}

```c {title="daka_timing_digest()"}
void daka_timing_digest(u8 kesha[32]) {
    sha256_ctx c;
    u32 i, bits, a, b, ra, rb;
    u8 bit;
    sha256_init(&c);
    for (i = 0; i < 32; i++) {
        bits = 0;
        while (bits < 8) {
            ra = daka_sample_raw();
            rb = daka_sample_raw();
            sha256_update(&c, (const u8 *)&ra, 4);
            sha256_update(&c, (const u8 *)&rb, 4);
            a = pop_parity(ra);
            b = pop_parity(rb);
            if (a != b) {
                bit = (u8)(a ? 0 : 1);
                sha256_update(&c, &bit, 1);
                bits++;
            }
        }
    }
    sha256_final(&c, kesha);
}
```

That's the same order `read_random()` uses in the original DakaRand. I replay the raw samples in Python to check that the C digest matches `hashlib.sha256` byte for byte.

The SHA-256 code is plain freestanding C: constants, the compression function, streaming state, and final padding. Nothing is linked in from OpenSSL or libc.

## scrypt and the 32 MB problem

This is the part that won't fit in a sector, and the main reason stage 2 needs protected mode.

DakaRand feeds `kesha` into `crypto_scrypt` with a 32-byte password, 32 zero bytes of salt, `N = 32768`, `r = 8`, `p = 1`, and a 64-byte output.

{{< mermaid >}}
flowchart LR
    P["kesha 32 B"] --> PB1["PBKDF2-HMAC-SHA256<br/>c=1"]
    S["32 zero bytes"] --> PB1
    PB1 --> B["B = 128 × r bytes"]
    B --> RM["ROMix<br/>N=32768 r=8"]
    V["V buffer<br/>32 MB"] --> RM
    RM --> PB2["PBKDF2-HMAC-SHA256<br/>key=kesha salt=B"]
    P --> PB2
    PB2 --> SK["64-byte output"]
{{< /mermaid >}}

The V buffer size is:

```text
V size = 128 × r × N bytes
       = 128 × 8 × 32768
       = 33,554,432 bytes
       = 32 MiB
```

Stage 2 puts V at `0x01000000`. That's above the 1 MiB real-mode boundary, so A20 has to be on before scrypt runs. Fast A20 through port `0x92` is enough for QEMU and most PC hardware.

### How scrypt is put together

The wrapper is short; most of the work is in ROMix and BlockMix:

```c {title="daka_scrypt() and ROMix"}
static void romix(u8 *B, u32 N, u32 r, u8 *V, u8 *Y) {
    u32 i, j, k, blen = 128 * r;
    for (i = 0; i < N; i++) {
        memcpy(V + i * blen, B, blen);
        blockmix(B, Y, r);
    }
    for (i = 0; i < N; i++) {
        j = load_le32(B + (2 * r - 1) * 64) & (N - 1);
        k = j * blen;
        for (j = 0; j < blen; j++) B[j] ^= V[k + j];
        blockmix(B, Y, r);
    }
}

void daka_scrypt(const u8 *P, u32 Plen, const u8 *S, u32 Slen,
                 u32 N, u32 r, u32 p, u8 *out, u32 outlen, u8 *V) {
    u8 B[SCRYPT_BUF], Y[SCRYPT_BUF];
    u32 i;
    pbkdf2_sha256_c1(P, Plen, S, Slen, B, 128 * r * p);
    for (i = 0; i < p; i++) romix(B + i * 128 * r, N, r, V, Y);
    pbkdf2_sha256_c1(P, Plen, B, 128 * r * p, out, outlen);
}
```

`daka_scrypt` makes two PBKDF2-HMAC-SHA256 calls, both with `c = 1`. The first expands `kesha` and the zero salt into the 1024-byte `B` buffer. ROMix fills `V` with `N` copies while repeatedly running BlockMix, then does the random-access pass that XORs in `V[j]`. The second PBKDF2 call hashes `B` and produces the 64-byte result.

BlockMix works on 16 blocks of 64 bytes. It seeds a 64-byte state from the last block, XORs each block into that state, runs Salsa20/8, stores the intermediate, and swaps the even blocks ahead of the odd ones at the end. Salsa20/8 is four double rounds of the usual ARX quarter-round mix.

Only V lives above 1 MiB. `B`, `Y`, and the SHA-256 contexts stay on the stage 2 stack at `0x90000`.

## AES-CTR at the end

The 64-byte scrypt output isn't returned directly. DakaRand uses the first 32 bytes as an AES-256 key, sets the IV to zero, and encrypts 32 zero bytes in counter mode. The ciphertext is the final output.

```c {title="stage2_main() output path"}
for (i = 0; i < 32; i++) salt[i] = 0;
daka_scrypt(kesha, 32, salt, 32,
            DAKA_SCRYPT_N, DAKA_SCRYPT_R, DAKA_SCRYPT_P,
            sk, 64, (u8 *)SCRYPT_V_ADDR);

{
    u8 iv[16], zero[32];
    for (i = 0; i < 16; i++) iv[i] = 0;
    for (i = 0; i < 32; i++) zero[i] = 0;
    daka_aes256_ctr(sk, iv, zero, out, 32);
}
```

The CTR mode is standard AES-CTR:

```c
void daka_aes256_ctr(const u8 key[32], const u8 iv[16],
                     const u8 *in, u8 *out, u32 len) {
    u32 rk[60], n, i;
    u8 ctr[16], ks[16];
    memcpy(ctr, iv, 16);
    aes256_expand(key, rk);
    while (len) {
        aes256_encrypt_block(rk, ctr, ks);
        n = len < 16 ? len : 16;
        for (i = 0; i < n; i++) out[i] = (u8)((in ? in[i] : 0) ^ ks[i]);
        for (i = 16; i > 0; i--) {
            if (++ctr[i - 1] != 0) break;
        }
        out += n; if (in) in += n; len -= n;
    }
}
```

The boot screen prints SHA256, AESKEY, and OUT so each step can be checked. DakaRand itself only returns the final buffer; the digest and scrypt key are internal.

> **One oddity in the original code:** DakaRand 1.0's `cs_init()` copies the 64-byte scrypt output straight into OpenSSL's `AES_KEY.rd_key` and sets `rounds = 14` without calling `AES_set_encrypt_key`. That leaves most of the AES round keys zero, which looks like a bug rather than a design choice. The code here does a normal AES-256 key schedule from the first 32 bytes of scrypt output. If you need output that matches the original `cs_init()` bug for bug, the raw schedule has to be copied instead.

## Testing it

Running scrypt with `N=32768` inside Unicorn was too slow, so I tested the complete boot path with `N=16` and PIT count `40`, logged the raw samples the emulator fed to stage 2, and replayed them in Python. The SHA-256, scrypt, and AES-CTR results matched.

```text
FULL DAKARAND (TSC vs PIT, SHA256, scrypt, AES-CTR)
SHA256: 8814F9CB426B074087849E943AB15DDFA68C50B57B28595E2C7BC0D44E17C3A1
AESKEY: AF850376C903AEA55B4730B26FD1A9012D6C3AE7C39BE9CF3FE908953FDA8C62
OUT:    D00A53C714094847F5960AB5DE2DA716CBDB5ED622555B4324E5F7EF83013F69
```

The same C crypto code also passes host checks against `hashlib.sha256`, `hashlib.scrypt`, and `cryptography`'s AES-CTR with the production `N=32768`.

The final image is 1,474,560 bytes: 512 bytes of boot sector, 7,040 bytes of stage 2, and the rest zero padding to floppy size.

## What I got out of it

On a normal machine DakaRand is a userspace program built on `usleep()`, `gettimeofday()`, and OpenSSL. Pulling those away makes the entropy source easier to see. The slow clock is a real 8254 channel, the fast clock is `rdtsc`, and the output changes because the PIT edge and the TSC never line up by exactly the same number of cycles twice.

The source is split into `stage1.S`, `stage2_start.S`, and `dakarand_full.c`. `stage1.S` is the 512-byte sector; the rest is stage 2.
