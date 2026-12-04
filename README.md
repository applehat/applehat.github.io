# applehat.github.io

Redirects for project sites that moved to the InfusionSet organization:

- `applehat.github.io/TwiistOff/…` → `infusionset.github.io/TwiistOff/…`
- `applehat.github.io/CassetteSpoof/…` → `infusionset.github.io/CassetteSpoof/…`

Each folder's `index.html` redirects with a meta refresh (no JavaScript needed); `404.html` forwards deeper paths,
keeping the rest of the path, the query and the fragment. Add a key to `moved` in both files to forward another site.
