This page details the steps for making a new CsvInsight release.

Outline:

#. Determine new version number (e.g. bump the major, minor or bugfix version)
#. Update HISTORY.rst, include new version
#. Update setup.py, include new version
#. Run: `git ci AUTHORS.rst HISTORY.rst -m "preparing new release"`
#. Run: `python setup.py sdist`
#. Run: `twine upload sdist/*`