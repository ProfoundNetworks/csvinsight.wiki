This page details the steps for making a new CsvInsight release.

Outline:

1. Determine new version number (e.g. bump the major, minor or bugfix version)
2. Update HISTORY.rst, include new version
3. Update setup.py, include new version
4. Run: `git ci AUTHORS.rst HISTORY.rst -m "preparing new release"`
5. Run: `python setup.py sdist`
6. Run: `twine upload sdist/*`