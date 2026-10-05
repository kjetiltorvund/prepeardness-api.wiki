# Roadmap

One line per item. Link to a proposal page for anything bigger (see [[Change Proposal Template]]). Numbers like `#1` refer to [[Known Issues]].

## Now
- [ ] Make expiry reminders work (#1). This is the core feature.
- [ ] Fix barcode lookup (#2)

## Next
- [ ] Implement batch create and delete (#3)
- [ ] 404s and consistent error responses (#4)
- [ ] URL-encode PostgREST query values (#5)

## Later / ideas
- [ ] Switch dates to `LocalDate` (#9). Needs a decision.
- [ ] Clean up duplicate service methods (#7)
- [ ] Configurable reminder recipients and lead time (currently hard-coded to 3 days)
- [ ] _Add your own feature ideas here_

## Done
- [x] `replaced` property and filter on `GET /articles` (a9c3297)
- [x] Create endpoint returns the created instance (9247f11)
- [x] `createdAt` set on create (fbdc809)
