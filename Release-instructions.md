# Release instructions

## Preparations

PyPI and TestPyPI only accept API tokens for uploads. TestPyPI is a separate site with its own accounts, so you need a token from each.

1. Go to https://pypi.org/manage/account/token/.
2. Set `Token name` to `pypi` and select `Scope` `Entire account`.
3. Click `Create token` and copy the token.
4. Repeat at https://test.pypi.org/manage/account/token/ to get a TestPyPI token. Register at https://test.pypi.org/account/register/ first if you have no account there.
5. Store both tokens in `~/.pypirc`.

Here is an example of `~/.pypirc` configuration file:

```
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username = __token__
password = <PYPI TOKEN>

[testpypi]
repository = https://test.pypi.org/legacy/
username = __token__
password = <TESTPYPI TOKEN>
```

The token value includes the `pypi-` prefix.

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). Flit is run with `uvx`, so it does not need to be installed separately.

## Setting the version number

The version is stored in `pyproject.toml` and is set with `uv version`, so the file does not need to be edited by hand.

```
export VERSION=X.Y.Z
uv version $VERSION
```

Set `VERSION` without the `v` prefix, for example `0.2.3`. The git tag adds the `v`.

Run `uv version` without arguments to show the current version. Add `--dry-run` to see the result without changing anything.

## Test build

```
uvx flit build
```

## Release

Follow the steps to publish release to PyPI https://pypi.org/project/certy/.

1. Make sure you are at `main` branch and the working directory is clean: `git status`.
   Flit builds the package from the files on disk, so uncommitted changes would end up in the release.
2. Set the version number:
   ```
   export VERSION=X.Y.Z
   uv version $VERSION
   ```
3. Optionally, test the release process by uploading to TestPyPI:
   ```
   uvx flit publish --repository testpypi
   ```
   Packages can be deleted from test.pypi.org but NOT reuploaded with the same version. To delete, go to https://test.pypi.org/manage/projects/, click manage on package and delete.
4. Commit the change:
   ```
   git add pyproject.toml
   git commit -m "Release version $VERSION"
   ```
5. Tag the release: `git tag v$VERSION`
6. Publish the release to PyPI: `uvx flit publish`
7. Check that the publish was successful at https://pypi.org/project/certy/#files
8. Push changes: `git push && git push --tags`
9. Create github release by submitting form at https://github.com/tsaarni/python-certy/releases/new.

For flit documentation for `pyproject.toml` see https://flit.pypa.io/en/stable/pyproject_toml.html.

## Links

- https://pypi.org
- https://test.pypi.org