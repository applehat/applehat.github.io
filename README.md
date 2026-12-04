# applehat.github.io

Redirects for project sites that moved to the InfusionSet organization:

- `applehat.github.io/TwiistOff/…` → `infusionset.github.io/TwiistOff/…`
- `applehat.github.io/CassetteSpoof/…` → `infusionset.github.io/CassetteSpoof/…`

Every page is the same template: it reads the path, says what moved ("The CassetteSpoof tool has moved", "The
TwiistOff documentation has moved"), shows the new address with the rest of the path, query and fragment kept, and
goes there after 5 seconds ("Go now" and "Stay on this page" buttons). `404.html` serves deeper paths; each
folder's `index.html` also redirects without JavaScript. Any other path gets a short "has moved" card with both links.
To forward another site, add it to `SITES` in the template (all three files) and give it a folder.
