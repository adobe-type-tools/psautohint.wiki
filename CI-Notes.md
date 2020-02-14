### What happens when I...

* **...push branch commits?**
The [**Test Python Package** Action](https://github.com/adobe-type-tools/psautohint/actions) will run. This runs the test suite, static analysis, and code coverage [for a variety of operating system/Python version configurations](https://github.com/adobe-type-tools/psautohint/wiki/GitHub-Actions).

* **...create a Pull Request?**
same as branch commit, **plus**
  * AppVeyor runs the test suite in Windows for Python 3.6 and 3.7, analyzes coverage, and uploads the coverage report to codecov.io
  * TravisCI runs the test suite in Linux and MacOS for Python 3.6 and 3.7
  * LGTM.com analyzes any changed C/C++ or Python code for a variety of vulnerabilities and comments in the Pull Request as to whether any alerts were created or fixed with the Pull Request.

Merges to master and tags (releases) will have the above run as well. Additionally, tags will trigger the creation of distributable Python wheels which will be uploaded to PyPI (for use in `pip`).

**NOTE**:
For any of these events, CI actions can be skipped by including **[skip ci]** in your commit message/Pull Request title. Individual services can be skipped by including **[skip _service-name_]**, i.e. **[skip travis]**, **[skip appveyor]**, **[skip github]**. **[skip _whatever_]** should generally be used when there are minor/inconsequential or non-code changes, such as to documentation. If in doubt, don't skip.
