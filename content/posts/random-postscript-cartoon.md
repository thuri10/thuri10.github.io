---
title: "One File, Endless Cats: Abusing PostScript to Print a Different Cartoon Every Time"
subtitle: "Raw PostScript, deterministic PRNGs, and generative art for the page"
date: 2026-12-22T00:20:00+03:00
draft: false
lightgallery: true
featuredImage: "/postscript/random-cat-hero.png"
featuredImagePreview: "/postscript/random-cat-banner.png"
featuredImageLightgallery: true
featuredImageCaption: "One output of `random_cat.ps`: a randomly chosen hat, face, color, and speech-bubble phrase."
authors: ["Thuri"]
tags: ["postscript", "printing", "prng", "generative-art", "low-level"]
summary: "How raw PostScript turns a printer into a clock-seeded generative art engine, why Ghostscript's default rand sequence is deterministic, and how the tricks fit together to produce a different cartoon on every print."
toc:
    enable: true
    auto: false
code:
    maxShownLines: 300
images: ["/postscript/random-cat-hero.png"]
description: "A deep dive into raw PostScript printing, deterministic PRNG seeds, and the tricks behind a program that draws a randomized cartoon cat each time it is printed."
---

Most of the time, a printer receives a finished raster image or a flattened page description. But a PostScript-capable printer is really running a small programming language. If you send it raw PostScript, the printer's interpreter executes your program: it has an operand stack, dictionaries, arithmetic, loops, procedures, and a 2D drawing canvas.

That means a print job does not have to be static. With about 250 lines of PostScript, we can make the printer draw a cartoon cat whose background, fur color, eyes, mouth, hat, speech bubble, gaze direction, and confetti are chosen fresh at print time.

This post explains how the generator works and the tricks behind it: how raw PostScript reaches the interpreter, why the default `rand` stream repeats, how the seed is built from changing interpreter state, and how random numbers become independent drawing decisions.

<!-- more -->

{{< admonition tip "The trick in one sentence" >}}
A PostScript printer executes raw jobs as code. Break the deterministic default seed by mixing `realtime`, `usertime`, `/PageCount`, and `rand` into `srand`, then use the seeded stream to choose every feature before drawing a single shape.
{{< /admonition >}}

## Why a printer can execute your drawing

A normal application print path flattens your document before it reaches the device. A raw PostScript job skips that translation and goes straight to the interpreter:

{{< mermaid >}}
flowchart LR
    subgraph normal["Normal print path"]
        direction LR
        App[Application] --> Driver[Printer driver] --> Raster[Flattened page / raster]
    end

    subgraph raw["Raw PostScript path"]
        direction LR
        PS[random_cat.ps] --> Interp[PostScript interpreter] --> Draw[PRNG + drawing code]
    end

    Raster --> Printer[Printer]
    Draw --> Printer
{{< /mermaid >}}

PostScript is a stack-based language. This is a valid PostScript program:

```postscript
%!PS
3 4 add
```

The interpreter pushes `3`, pushes `4`, and then `add` consumes both values and pushes `7`. Definitions use `def`:

```postscript
/rnd { rand exch mod } def
```

Now `6 rnd` leaves an integer in the range `0` through `5` on the stack. Let us trace it:

```text
6 rand      -> 6 <random-integer>
exch        -> <random-integer> 6
mod         -> <random-integer mod 6>
```

That is the entire random-feature mechanism. The rest of the program is ordinary computer graphics: decide which features to draw, then draw them.

## The deterministic trap inside `rand`

The first tempting version of the program calls `rand` and uses the result directly. It looks random, but it will often print the exact same cat every time.

Why? Many PostScript interpreters initialize their pseudo-random generator with the same fixed seed after a reset. In Ghostscript before any seeding, the sequence starts like this:

```text
16807
282475249
...
```

In Ghostscript, asking for the first two values before any `srand` prints `16807` and `282475249`. That is the classic Park–Miller generator, and it is entirely deterministic. If the printer resets its interpreter between jobs, then `rand` runs down the same sequence from the same starting point for every print. The "random" drawing becomes a fixed drawing.

The fix is to explicitly seed the generator with something that changes between jobs. PostScript provides `srand`, which consumes an integer seed, and `realtime` and `usertime`, which expose time values. Some devices also expose `/PageCount` through the page device dictionary.

This is the seeding routine used in the cartoon:

```postscript {title="clock-seeded rseed", wrap=true}
/pagecount {
  currentpagedevice /PageCount known {
    currentpagedevice /PageCount get
  } { 0 } ifelse
} def

/rseed {
  realtime cvi 1000003 mod
  usertime cvi 1000003 mod
  add
  pagecount 1000003 mod
  add
  rand 1073741789 mod
  add
  1073741789 mod
  srand
} def

rseed
```

Each line has a purpose:

- `realtime` gives wall-clock time in seconds. `cvi` converts it to an integer.
- `usertime` gives interpreter or CPU time.
- `pagecount` returns the device's `/PageCount` if that key exists, otherwise `0`. The `known` check keeps the program from crashing on devices that do not expose it.
- `rand` adds one more piece of interpreter state before reseeding.
- The `mod` operations mix the values and keep them inside PostScript's signed 32-bit integer range.
- `srand` consumes the final seed and initializes the generator.

{{< admonition warning "Ghostscript gotcha: do not pop `srand`" >}}
`srand` does not leave a useful previous-seed value on the stack. Do not write `srand pop`; that causes a stack underflow.
{{< /admonition >}}

{{< admonition bug "The one-second collision window" >}}
`realtime` has one-second resolution. If the same file runs twice inside the same second on an interpreter that resets `rand` and `usertime`, the two outputs can collide. In testing, several back-to-back Ghostscript renders did occasionally match. On a real printer, a page takes more than a second to print, and `/PageCount` usually changes, so the collision window is much smaller. The window only matters for rapid-fire automated rendering; a persistent counter in the seed closes it completely.
{{< /admonition >}}

## Deciding features before drawing

Randomness is easiest to reason about when every random choice is made up front. The cartoon does that in one block:

```postscript {title="feature selection", wrap=true}
/bgcol {
  3 { 80 rnd 175 add 255 div } repeat setrgbcolor
} def

/c1 100 rnd 100 add def
/c2 100 rnd 100 add def
/c3 100 rnd 100 add def

/eyeStyle   3 rnd def
/mouthStyle 3 rnd def
/hatStyle   4 rnd def
/phraseText phrase def
/gazeX 20 rnd 10 sub def
/gazeY 12 rnd 6 sub def
```

That turns the seeded stream into a small set of independent decisions:

| Variable | Random expression | Range / choices | Controls |
| --- | --- | --- | --- |
| `c1`, `c2`, `c3` | `100 rnd 100 add` | 100–199 per RGB channel | Fur color |
| `eyeStyle` | `3 rnd` | `0`, `1`, `2` | Normal, happy, or X eyes |
| `mouthStyle` | `3 rnd` | `0`, `1`, `2` | Smile, open mouth, or cat "w" mouth |
| `hatStyle` | `4 rnd` | `0`, `1`, `2`, `3` | None, top hat, party hat, or crown |
| `phraseText` | `phrase` | One of 7 strings | Speech-bubble text |
| `gazeX`, `gazeY` | `20 rnd 10 sub`, `12 rnd 6 sub` | Small signed offsets | Pupil direction |

{{< mermaid >}}
flowchart TD
    A["realtime + usertime + PageCount + rand"] --> B["mod, add, srand"]
    B --> C["seeded rand stream"]
    C --> D["choose features before drawing"]
    D --> E["background color"]
    D --> F["fur RGB"]
    D --> G["eye / mouth / hat style"]
    D --> H["phrase, gaze, confetti"]
    E --> I["draw page"]
    F --> I
    G --> I
    H --> I
{{< /mermaid >}}

The phrase picker is a good example of how compact stack code can be:

```postscript {title="phrase picker", wrap=true}
/phrases [
  (Randomness is a lifestyle.)
  (I was seeded by the clock.)
  (Today's odds: 50/50.)
  (Do not feed the PRNG.)
  (I predict... nothing.)
  (Hello, entropy!)
  (Print me again!)
] def

/phrase { phrases dup length rnd get } def
```

Tracing `phrase`:

```text
phrases             -> <array>
dup length          -> <array> <length>
rnd                 -> <array> <index>
get                 -> <string>
```

Branching uses `ifelse`, which takes a boolean and two procedure bodies. The eye drawing looks like this:

```postscript
eyeStyle 0 eq {
  % normal eyes
} {
  eyeStyle 1 eq {
    % happy eyes
  } {
    % X eyes
  } ifelse
} ifelse
```

Because the choice was made before any drawing started, adding a new feature at the top of the file does not shift the random values used by earlier features. The random stream stays stable as the program evolves.

## A quick tour of the drawing code

The page uses PostScript's default coordinate system: origin at the bottom-left, units in points, and a 612 by 792 canvas for US Letter.

A filled circle is just an arc:

```postscript
306 390 130 0 360 arc fill
```

That draws the cat's head, centered at `(306, 390)` with radius `130`. Rectangles are drawn with `rectfill`:

```postscript
0 0 612 132 rectfill
```

The tail uses `curveto` for a cubic Bézier curve. It is drawn twice: first with a thick dark stroke, then with a thinner colored stroke on top, producing an outlined shape.

```postscript
0.16 0.12 0.23 setrgbcolor 26 setlinewidth 1 setlinecap
newpath 375 185 moveto 465 185 510 265 470 330 curveto stroke
catcolor 16 setlinewidth
newpath 375 185 moveto 465 185 510 265 470 330 curveto stroke
```

One PostScript detail that surprises people: `fill` and `stroke` consume the current path. If you want both a fill and an outline for the same shape, build the path twice:

```postscript
gsave
  306 250 translate 1 1.3 scale
  newpath 0 0 82 0 360 arc fill
grestore

gsave
  306 250 translate 1 1.3 scale
  0.16 0.12 0.23 setrgbcolor 6 setlinewidth
  newpath 0 0 82 0 360 arc stroke
grestore
```

The `gsave ... grestore` pair saves and restores the graphics state. By translating to the body center and scaling the Y axis by `1.3`, a circle becomes an oval. This is how the body, feet, and shadow are drawn without needing a separate ellipse primitive.

Centering the speech-bubble text uses `stringwidth`:

```postscript
/centertext {
  moveto
  dup stringwidth pop 2 div neg 0 rmoveto
  show
} def
```

`stringwidth` pushes the string's width and height. `pop` drops the height, `2 div` halves the width, and `neg` turns it into a leftward move. `rmoveto` shifts the current point so `show` draws the string centered around the original `x`.

## Four prints, four different cats

Because the seed changes with the clock and the rest of the drawing is derived from the seeded stream, the same program produces different results on separate runs. Here are four separate outputs:

{{< image src="/postscript/random-cat-variants.png" caption="Four executions of the same PostScript file. The background, fur, eyes, mouth, hat, phrase, gaze, and confetti all come from the seeded PRNG." alt="Four different random cartoon cats arranged in a two by two grid" >}}

The variation is not just color. The body of the program actually follows different drawing branches depending on `eyeStyle`, `mouthStyle`, and `hatStyle`. The phrase array is indexed with a random number, and the 40 confetti dots each get random coordinates, radii, and colors.

## Tricks and pitfalls in the implementation

Several details make the trick work correctly:

- **`srand` does not return a previous seed in Ghostscript.** Writing `srand pop` causes a stack underflow; the seed value is consumed silently.
- **Painting clears the path.** `fill` and `stroke` consume the current path. The body is built twice because it needs both a fill and an outline.
- **`rand` is deterministic across jobs.** It repeats the same PRNG stream unless it is seeded from changing interpreter or clock state.
- **`realtime` has one-second resolution.** Rapid automated renders can collide; a real page takes longer to print, and `/PageCount` usually changes.
- **Seed arithmetic must stay inside 32-bit integers.** The `mod` steps keep the mixed time and random values from overflowing.
- **`/PageCount` is device-dependent.** The `known` check makes the page-count contribution optional.
- **Raw PostScript is executable code.** That is the property the trick depends on: a raw job is a program, not a static image.
- **Not every printer speaks PostScript.** Host-based printers only understand their own raster protocol; PostScript-capable devices and interpreters such as Ghostscript execute the program directly.

The larger idea is that a printer's page description language is a runtime. Once you start treating PostScript as a program instead of a document format, every printer command becomes a drawing primitive and every bit of interpreter state becomes potential input to your generator.

