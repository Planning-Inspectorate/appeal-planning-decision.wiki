I mentioned on our call this morning that I'd like to use Semantic Release to generate versioning numbers for release artefacts. This sits entirely outside of the application (so works for binaries, Docker images, Helm charts, npm libraries etc) and I've used it very successfully for a few years.

It relies upon people using the correct syntax for their commits - it'll only be run in the `master` branch, so you're welcome to use whatever you want in `feature` (et al) branches. **If you do that, you must rebase into the correct format for PRs**

**tl;dr** use these formats:
```
# To change the minor number
feat(component): description of change

# To change the patch number
fix(component): description of change
```

I can then generate the changelog the new version number for the artefact.

You can read more about it [here](https://semantic-release.gitbook.io/semantic-release/)