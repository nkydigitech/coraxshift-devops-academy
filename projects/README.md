# Student projects

These are the reference applications students read, run, containerise and ship during the course assignments.

Both were designed and built by **Rukevwe Ubioworo**, co-mentor at Coraxshift, and are used with his written permission (given 27 November 2026). The course never leans on other people's code for its exercises.

| Project | What it is | Proposed use |
|---|---|---|
| [Table & Taste](table-and-taste) | Restaurant ordering and table reservation app (React + Vite + Express, 11 pages) | Brownfield exercise: write the Dockerfile, add a CI test step, then deploy |
| [AutoMarket](automarket) | Car marketplace with browse, filter and compare (React + Vite + Express, 12 pages) | Alternate or extension exercise |

## Why these are useful as assignments

Neither app ships a Dockerfile or a single test, and both run on mock data. That is deliberate teaching value: the student is handed a codebase they did not write, with no packaging and no safety net, and has to make it build, containerise it, test it and ship it. That is the real job.

## The main thread is CoraxReads, not these

The course spine is **CoraxReads** in [`labs/`](../labs), which students build up from "it runs on my machine" to a deployed, monitored, recoverable service, and which the capstone is built around. These two apps are the interruption: a codebase that is not yours.

## How students use them

1. Read the project README before touching the code.
2. Follow the assignment page for the exact steps expected.
3. Work on your own copy. These are reference implementations, not files to edit in place.

## Credit and reuse

Part of the paid Coraxshift course material. Students may read, run and reuse the patterns in their own portfolio work. They may not be redistributed, resold or republished. See the repository [LICENSE](../LICENSE).
