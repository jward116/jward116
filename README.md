# Justin Ward

I build web apps and data tools by directing AI coding tools. I set the requirements, read and edit the code (Python, JavaScript and SQL), and test the result before anyone relies on it.

My background is 16 years in law enforcement, where a report has to match the evidence and hold up in court. I check AI output the same way.

Open to full-time remote work: **[justin721ward@gmail.com](mailto:justin721ward@gmail.com)**

## VIN Decoder

Type in a vehicle's VIN and see its details, safety recalls, owner complaints and crash-test ratings, from free U.S. government data.

<a href="https://vin-decoder-ashen-three.vercel.app/?vin=1HGCM82633A004352">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/vin-decoder-dark.png">
    <img src="images/vin-decoder-light.png" alt="The VIN Decoder showing a 2003 Honda Accord: 13 recalls, 2,014 owner complaints, and a chart of the parts owners complain about most">
  </picture>
</a>

**[Open the live demo](https://vin-decoder-ashen-three.vercel.app/?vin=1HGCM82633A004352)** · **[Read the code](https://github.com/jward116/vin-lookup)**

- Government recall records use a different name for some vehicles, so a simple lookup of a 2020 Silverado shows no recalls. This finds them, and says which name it used.
- The same Python code runs the web page and a command-line tool, with no framework, database or API key.
- Recalls of the car itself are kept apart from recalls of parts sold for it, and "do not drive" warnings come first.
- Automated tests cover the decoder and the web page, in a real browser.

## Other projects

The code for these is private.

- **Fishing map.** A map for a few friends that keeps working with no phone signal. Waypoints and catches are saved on the phone and sync once it is back online. Lake depth lines are drawn from U.S. Geological Survey measurements.<br>*TypeScript, Next.js, PostgreSQL, MapLibre*
- **Motocross track directory.** Midwest tracks, races and riders, fed by programs that collect and check the facts. The site is offline for now.<br>*TypeScript, Next.js, PostgreSQL, Python*
- **Spec checker.** An AI model reads motorcycle makers' own spec pages. Code then rejects numbers that can't be right and leaves a blank instead of a guess.<br>*Python, GitHub Actions*

## How I work with AI

- **I decide what gets built,** and what it must never do.
- **AI output is a draft.** I check it against the source before I rely on it.
- **Tests guard what matters,** so a later change can't quietly break it.

## Tools

Python, JavaScript, TypeScript, SQL (PostgreSQL), React, Next.js, Supabase, Vercel, GitHub Actions, pytest, Playwright, Claude Code
