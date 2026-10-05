# Preparedness API

A Spring Boot API for tracking an emergency-preparedness stock: what you have, where it's placed, and when it expires. It emails a reminder when items have expired or will expire soon.

Setup, local running and deployment steps live in the repo ([README](https://github.com/kjetiltorvund/prepeardness-api/blob/main/README.md), [DEPLOYMENT](https://github.com/kjetiltorvund/prepeardness-api/blob/main/docs/DEPLOYMENT.md)). This wiki is for **planning changes**.

## Pages

| Page | Use it for |
|---|---|
| [[Architecture]] | How the app fits together today. Read before changing structure. |
| [[API]] | The endpoints and whether each one works. |
| [[Known Issues]] | Bugs and gaps found in the code, waiting to be scheduled. |
| [[Roadmap]] | What's planned, in what order. |
| [[Decision Log]] | Why things are the way they are (lightweight ADRs). |
| [[Change Proposal Template]] | Copy this when planning a non-trivial change. |

## How to plan a change

1. Write it down: a short line in [[Roadmap]], or a full page from [[Change Proposal Template]] if it touches more than one layer or changes the API.
2. Check [[Known Issues]] for anything the change depends on or would fix along the way.
3. If the change involves a real choice (e.g. replacing Supabase REST with JDBC), record the outcome in [[Decision Log]].
4. When it ships, move the Roadmap item to *Done* and update [[API]] / [[Architecture]] if they changed.
