It is to note that this checklist is used by the *Ikarus Developers* for a new release of the library. In order to learn more about the usage aspects of Ikarus, refer to the [documentation](https://ikarus-project.github.io/dev/).

For a new release, the following steps are to be carried out:
- [ ] add new version in dune.module
- [ ] Change version in src/CMakeLists.txt and in CMakeLists.txt
- [ ] Check if all release files are created correctly (Docker containers, ikarus-examples,...)
- [ ] Update the release badge in README.md
- [ ] Ensure CHANGELOG.md is updated correctly with all significant pull request details
- [ ] Update LICENSE.md if new contributors are added
- [ ] Rebase private repositories to the new release
- [ ] Push the tag with version the name written as v*.*, create annotated tag!!! git tag -a! https://stackoverflow.com/questions/5002555/can-a-lightweight-tag-be-converted-to-an-annotated-tag
- [ ] Add badges to doi and software heritage https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://github.com/ikarus-project/ikarus
- [ ] Modify the citation details in ikarus/utils/init.hh
- [ ] Check readmes at docker hub

The release notes should contain the sections "**What's Changed?**", "**Full Change Log**," "**Blog Posts Added**". As a reference, the [release notes of v0.3](https://github.com/ikarus-project/ikarus/releases/tag/v0.3) can be used.
