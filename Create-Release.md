Nota uses [lerna](https://github.com/lerna/lerna) for package and release management.

## Create new release flow

Minor -> `npm run release_minor`

Patch -> `npm run release_patch`

This will prompt to create a local commit and tag for all packages:

<img width="1090" alt="root@44b6aed8dd25appnota_src# npm run release_minor" src="https://user-images.githubusercontent.com/3665307/172290211-1d8f64f6-00d8-4857-a5bf-0c48ae1e20ec.png">

Next if content is correct, push to github using the created version tag. For example, for v2.8.0:

```
git push origin
git push origin v2.8.0
```

Releases are then created from the new tag by using the github UI