When it is time to release a new version of ACE (either a minor or major version), you can follow the steps below:

1. On the repo's main page, click on "Releases" in the right side bar
2. Go to Draft a new release, then under "select a tag", make a new version tag (e.g. v2.0.1) targeting the right branch
3. Specify the release title, generate release notes for the changelog, set it as the latest release, then publish
4. For PyPI, if the release tag didn't automatically trigger the CI actions, you can run them manually, locally following [these](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi) python docs
5. The goal is to get an access/API token for your PyPI account, copying from the upstream, and uploading the distribution to PyPI using twine
6. Don't forget to close the appropriate milestone after the release