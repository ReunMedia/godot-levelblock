# Contributor Guide

_This is not a comprehensive guide but rather a documented list of notes and useful tips for contributors and maintainers._

## Tests

- [ ] Test compatibility with Godot 4.3 (oldest supported version)

## New Release Checklist

- [ ] Update CHANGELOG
- [ ] Sync README and CHANGELOG to `addons/level_block`
- [ ] Update `version` in `plugin.cfg`
- [ ] `git tag`
- [ ] `git push --follow-tags`
- [ ] Create release in GitHub
- [ ] Submit to [Asset Library](https://godotengine.org/asset-library/asset/1924) and [Godot Asset Store](https://store.godotengine.org/asset/reunmedia/levelblock/)

### Uploading a New Version to Godot Asset Store

- [ ] Download `.zip` from [releases](https://github.com/ReunMedia/godot-levelblock/releases)
- [ ] Go to [asset version management](https://store.godotengine.org/asset/reunmedia/levelblock/manage/#versions) and upload the downloaded zip as the file
- [ ] Copy Version Changelog from [CHANGELOG.md](CHANGELOG.md)
