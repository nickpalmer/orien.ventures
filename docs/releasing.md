# Releasing

`.github/workflows/site.yml` checks and publishes the site.

| Event | What happens |
|---|---|
| Pull request, merge to `main` | Checks only. Nothing is published. |
| Push of a `v*` tag | Publishes to https://orien.ventures and creates a GitHub release |

To release what is on `main`:

```bash
git checkout main && git pull
git tag v1.0.0 && git push origin v1.0.0
```

After publishing, the run waits until the site serves the new version and every file answers.
`/version.json` names the commit it serves. There is no test site: look at the change locally
before tagging.

**Roll back:** Actions → site → Run workflow, and choose the earlier tag. Do not move tags.

## Setup, once

Until this is done, a tag fails without publishing.

1. Create a fine-grained token for this repository only, with **Contents: Read and write**. Its
   resource owner is the account that owns the repository, so moving the repository needs a new one.
2. In Settings → Environments, create `production`, limited to tags `v*`, with yourself as required
   reviewer and the token as the secret `PAGES_PUBLISH_TOKEN`.
3. Create the branch `gh-pages` from `main`, so both hold the same files.
4. In Settings → Pages, change the branch from `main` to `gh-pages` and check that the custom domain is
   still orien.ventures.

**Until step 4, every merge to `main` still goes live immediately**, because Pages serves `main`.


Tokens expire. When one does, the publish job fails and the site stays as it was. The workflow's own
token cannot be used because GitHub does not start a Pages build for its pushes.
