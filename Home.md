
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

Packages can be delete on test.pypi.org. Go to https://test.pypi.org/manage/projects/, click manage on package and delete.
