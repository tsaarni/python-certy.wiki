# Release instructions

## Preparations

First, generate an API token for your account or project

1. Go to https://pypi.org/manage/account/token/.
2. Set `Token name` to `pypi` and select `Scope` `Entire account`.
3. Click `Create token` and copy the token.
4. Follow the instructions on the page to store the token in `~/.pypirc`.

Here is an example of `~/.pypirc` configuration file:

```
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username = __token__
password = <TOKEN>

[testpypi]
repository = https://test.pypi.org/legacy/
username = <USER>
```

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). Flit is run with `uvx`, so it does not need to be installed separately.

## Setting the version number

The version is stored in `pyproject.toml` and is set with `uv version`, so the file does not need to be edited by hand.

```
uv version                  # show current version
uv version X.Y.Z            # set the version
uv version --bump patch     # or bump it: patch / minor / major
```

Add `--dry-run` to see the result without changing anything.

## Test build

```
uvx flit build
```

## Upload release to testpypi

Testpypi is for testing the release process.

```
export VERSION=X.Y.Z
git status                  # make sure the working directory is clean
uv version $VERSION
uvx flit publish --repository testpypi
```

Packages can be deleted from test.pypi.org but NOT reuploaded with the same version. To delete, go to https://test.pypi.org/manage/projects/, click manage on package and delete.

When happy with the results, proceed with publishing to pypi.

## Upload release to pypi

Follow the steps to publish release to PyPi https://pypi.org/project/certy/.

1. Make sure you are at `main` branch and the working directory is clean: `git status`.
2. Set the version number, unless already done for the testpypi upload:
   ```
   export VERSION=X.Y.Z
   uv version $VERSION
   ```
3. Commit the change:
   ```
   git add pyproject.toml
   git commit -m "Release version $VERSION"
   ```
4. Tag the release: `git tag v$VERSION`
5. Publish the release to pypi: `uvx flit publish`
6. Check that the publish was successful at https://pypi.org/project/certy/#files
7. Push changes: `git push && git push --tags`
8. Create github release by submitting form at https://github.com/tsaarni/python-certy/releases/new.

For flit documentation for `pyproject.toml` see https://flit.pypa.io/en/stable/pyproject_toml.html.

## Links

- https://pypi.org
- https://test.pypi.org