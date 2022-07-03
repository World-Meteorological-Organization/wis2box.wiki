The following are step by step instructions on how to package a wis2box release.

## Building the Release Packages

### Upstream packages

| Package name | Release tag | Package indexes |Container registries  | Notes  |
|---|---|---|---|---|
| csv2bufr  | x  | [PyPI](https://pypi.org/project/csv2bufr)| | https://github.com/wmo-im/csv2bufr#releasing |
| bufr2geojson  | x  |  | ghcr.io |  https://github.com/wmo-im/bufr2geojson#releasing |
|  wis2box-api |  x |   | ghcr.io| https://github.com/wmo-im/wis2box-api#releasing |
|  wis2box-ui |  x |   |  ghcr.io|  https://github.com/wmo-im/wis2box-ui#releasing |

* Remember the versions, which will be used later on in the release process.

### Source Code

#### Step 1

Make sure the source builds and works locally, and the docs build with no errors

#### Step 2

Make sure the source passes GitHub Actions CI

#### Step 3

wis2box follows the [Semantic Versioning Specification (SemVer)](https://semver.org).

Create a release tag against master:

- update desired branch with `x.y.z` in `wis2box/__init__.py`
- pin versions of csv2bufr and bufr2geojson in `requirements.txt` and `Dockerfile`
- pin versions of wis2box-api and wis2box-ui in `docker/docker-compose.yml`
- commit the above updates:

```bash
# in branch master
git commit -m 'pin dependencies' requirements.txt Dockerfile docker/docker-compose.yml
git commit -m 'update release version x.y.z' wis2box/__init__.py
git push origin main # or branch if releasing from a branch
```

Release tags are in the format `x.y.z`

If releasing from main:

```bash
git tag -a x.y.z -m 'tagging release x.y.z'
git push --tags
```

If releasing from a branch:
```bash
git checkout x.y
git tag -a x.y.z -m 'tagging release x.y.z'
git push --tags
```

#### Step 4

* Update DockerHub
  * TODO: WMO to add
* Update GitHub Container Registry

```bash
docker build -t wis2box:local .  # note SHA
docker tag $SHA ghcr.io/wmo-im/wis2box:x.y.z
docker image push ghcr.io/wmo-im/wis2box:0.2.0
```




#### Step 5

Update demo server: TBD

#### Step 6

- Post announcement to wis2box GitHub Discussions: 

```
The wis2box team announces the release of wis2box x.y.z.

<release highlights>

Downloads
---------

Releases are available at https://github.com/wmo-im/wis2box/releases

Version x.y.x (YYYY-MM-DD)
--------------------------

[Bulleted list of enhancements / bug fixes]

All contributions are always welcome.  Feedback is welcome via GitHub [issues](https://github.com/wmo-im/wis2box/issues) or [discussions](https://github.com/wmo-im/wis2box/discussions).

The wis2box team
https://docs.wis2box.wis.wmo.int
```

- Tweet release
- TODO: other communication channels?


### Step 7

Create a release on GitHub.

- Go to https://github.com/wmo-im/wis2box/releases
- Click 'Draft a new release'
- Under 'Tag Version' add the relevant release tag (x.y.z)
- Release title should be `wis2box x.y.z`
- Release description should be:
  - major or minor releases: `wis2box x.y.z has been released. See the [release announcement](URL) for more information.`
    - `URL` should be a link to the announcement made on wis2box Discussions
  - patch/bugfix releases:  `wis2box x.y.z has been released.  This release is a maintenance/bugfix release.`

### Step 8

Update version in master back to dev (x.y.dev0)