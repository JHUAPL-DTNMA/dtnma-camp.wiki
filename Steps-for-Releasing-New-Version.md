When it is time to release a new version of CAMP (either a minor or major version), you can follow the two procedures below.

## Pre-release Steps

1. Ensure the source version markings are updated:
   * The "version" field of [`pyproject.toml`](https://github.com/JHUAPL-DTNMA/dtnma-camp/blob/main/pyproject.toml#L7) has the correct value.
   * The "sonar.projectVersion" field of [`sonar-project.properties`](https://github.com/JHUAPL-DTNMA/dtnma-camp/blob/main/sonar-project.properties#L6) has the correct value.
1. If necessary, update the copyright year in the following files:
   * [`apply_license.sh`](https://github.com/JHUAPL-DTNMA/dtnma-camp/blob/main/apply_license.sh#L37)
   * [`docs/conf.py`](https://github.com/JHUAPL-DTNMA/dtnma-camp/blob/main/docs/conf.py#L38)
1. Ensure the license markings are all up-to-date using:
   ```sh
   ./apply_license.sh
   ```
   and if necessary commit the updates to the main branch.
1. Verify that all issues and PRs targeting the associated milestone are completed or closed.

## Release Steps

1. On the repo's main page, click on "Releases" in the right side bar
1. Go to Draft a new release, then under "select a tag", make a new version tag (e.g. "v2.0.1") targeting the correct (main) branch.
1. Specify the release title, generate release notes for the changelog, set it as the latest release, then publish.
1. Close the associated milestone after the release, verifying that there are no open issues or PRs.
1. Check if the release tag automatically triggered a CI action by going to the Actions tab and seeing if there are any jobs run for the tag.
   For PyPi, if the release tag didn't automatically trigger the CI action follow the procedure below in [[Manual PyPi Release]] section.
1. On the main branch, update its `pyproject.toml` version number to distinguish it as [greater than new tag version](https://packaging.python.org/en/latest/specifications/version-specifiers/#summary-of-permitted-suffixes-and-relative-ordering) by appending `.post0`.

## Manual PyPi Release
You can run them manually in a local working copy of the repo on the tag (run `git checkout vX.Y.Z`), locally following [these](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi) python docs.
   The goal is to get an access/API token for your PyPI account, copying from the upstream, and uploading the distribution to PyPI using twine
   Specifically the following steps:
   ```sh
   python3 -m build --sdist
   python3 -m build --wheel
   twine check dist/*
   # only if the check succeeds
   twine upload dist/*
   ```
