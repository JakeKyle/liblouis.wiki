# Installing Liblouis in Python on Windows

These steps are a temporary solution while we wait for liblouis to be available as a python package on PyPI (see progress here [[https://github.com/liblouis/liblouis/issues/1700][Issue #1700]]).

1. Download and extract the latest liblouis Windows build, from link on liblouis.io/downloads
1. Note the full path to liblouis.dll in the bin directory of this.
1. Download and extract the latest liblouis source code from same page.
1. Find the python directory within this.
1. Create a ```pyproject.toml``` file here with minimal contents:

    ```
    [build-system]
    requires = ["setuptools", "wheel"]
    build-backend = "setuptools.build_meta"
    ```

    (this is a new step necessary because pip is deprecating using setup.py)
1. Navigate to louis directory within the python directory of liblouis source code.
1. Find the __init__.py.in file within this.
1. Find and edit the following string "###LIBLOUIS_SONAME###" to full path of dll eg. "C:\\user\\name\\liblouis-win64\\bin\\liblouis.dll" (you need to escape backslashes)
1. Save this file as __init__.py (removing "in" extension)
1. Open a Command Prompt in the liblouis source code python directory.
1. Type: pip install .
1. Hit enter




