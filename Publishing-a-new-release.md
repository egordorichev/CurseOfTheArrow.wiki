**Important**: This wiki page is intended for the CurseOfTheArrow maintainers.

## Creating a new release:
- Open the cloned github repository in git shell
- Type `git tag 1.7` (replace 1.7 with the new version numbers)
- Type `git push origin --tags`
- Wait for the Travis build to finish
- Open the releases page and edit the draft release
- Type the changelog
- Publish the release

## Reverting a release:
- Delete the draft release if it was created
- Open the cloned github repository in git shell
- Type `git push --delete origin TAG_NAME`
- Type `git tag --delete TAG_NAME`