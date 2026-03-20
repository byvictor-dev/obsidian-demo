---
created: 2026-03-20
tags:
  - Tools/Docker
  - Infrastructure
  - ReleaseProcesses
aliases:
  - 2026-03-20 Image Based Release Processes - Good or Bad?
---
# Overview
Image based release processes rely on images like [[Docker]] to run your app code and all it's dependencies. This is hotly contested.
## Pros
- Repeatability
    - Consistency?
- Versioning
- Sounds cool
- [[Docker - Security]]
- Reusability
    - Runs basically everywhere
    - Runs on my machine -> ship my machine
## Cons
- Docker images are not truly repeatable (not immutable build system)
    - If the filesystem under the docker host changes, it can result in a different docker image
- Slow compared to native
    - [[Caching]]
- Feels simple but actually complicated which introduces bad edge cases when it breaks
    - [[Person Personsdottir]] struggled with this
# Images Arch
![Docker 2026-03-20 13.58.33.excalidraw](Docker%202026-03-20%2013.58.33.excalidraw.md)
# Different Approaches
## Docker
## Nix
## AppImage
# Notes