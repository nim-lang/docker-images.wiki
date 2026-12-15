1. Add the new version to `targetVersions` in `dockerfilesgenerator.nim`:
```diff
const
  targetVersions = [
+   "2.2.8", "2.2.6", "2.2.4", "2.2.2", "2.2.0", "2.0.14", "2.0.12", "2.0.10", "2.0.8",
-   "2.2.6", "2.2.4", "2.2.2", "2.2.0", "2.0.14", "2.0.12", "2.0.10", "2.0.8",
    "2.0.6", "2.0.4", "2.0.2", "2.0.0", "1.6.18", "1.6.16", "1.6.14", "1.6.12",
    "1.6.10", "1.6.8", "1.6.6", "1.6.4", "1.6.2", "1.6.0",
  ]
```

2. Add the new version and update the tags in `versions` in `libraryfilegenerator.nim`:
```diff
let versions = [
+ (version: "2.2.8", tags: @["2.2.8", "2.2", "2", "latest"]),
+ (version: "2.2.6", tags: @["2.2.6"]),
- (version: "2.2.6", tags: @["2.2.6", "2.2", "2", "latest"]),
  (version: "2.2.4", tags: @["2.2.4"]),
  (version: "2.2.2", tags: @["2.2.2"]),
  (version: "2.2.0", tags: @["2.2.0"]),
  (version: "2.0.14", tags: @["2.0.14", "2.0"]),
  (version: "2.0.12", tags: @["2.0.12"]),
  (version: "2.0.10", tags: @["2.0.10"]),
  (version: "2.0.8", tags: @["2.0.8"]),
  (version: "2.0.6", tags: @["2.0.6"]),
  (version: "2.0.4", tags: @["2.0.4"]),
  (version: "2.0.2", tags: @["2.0.2"]),
  (version: "2.0.0", tags: @["2.0.0"]),
  (version: "1.6.18", tags: @["1.6.18", "1.6", "1"]),
  (version: "1.6.16", tags: @["1.6.16"]),
  (version: "1.6.14", tags: @["1.6.14"]),
  (version: "1.6.12", tags: @["1.6.12"]),
  (version: "1.6.10", tags: @["1.6.10"]),
  (version: "1.6.8", tags: @["1.6.8"]),
  (version: "1.6.6", tags: @["1.6.6"]),
  (version: "1.6.4", tags: @["1.6.4"]),
  (version: "1.6.2", tags: @["1.6.2"]),
  (version: "1.6.0", tags: @["1.6.0"]),
]
```

3. Add the new version to `.github/workflows/22x.yml`.

4. Generate Dockerfiles:
```shell
$ nimble run dockerfilesgenerator
```

5. Commit, merge to master, tag the new version, and push:
```shell
git checkout develop && git add . && git commit -m "Add 2.2.8" && git checkout master && git merge develop && git tag 2.2.8 && git push --all && git push --tags && git checkout develop
```

6. Generate manifest:
```shell
nimble run libraryfilegenerator
```

7. Update the manifest in [official-images](https://github.com/docker-library/official-images/).