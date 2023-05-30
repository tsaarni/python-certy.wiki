
## Publish release

PyPI homepages

* https://pypi.org
* https://test.pypi.org

The pypi configuration should be stored in `~/.pypirc.

Upload release to testpypi

```bash
git clean -fdx
flit publish --repository testpypi
```

Packages can be deleted from test.pypi.org but NOT reuploaded with the same version. 
To delete, go to https://test.pypi.org/manage/projects/, click manage on package and delete.
Update package version in `src/certy/__init__.py` and run `rm -r dist`.

