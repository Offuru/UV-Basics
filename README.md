# UV Basics

## What is UV and why use it

Code distribution in Python works by importing packages from different sources. The package installation is handled by a package manager, the default being `pip`. By default `pip` installs all packages in the Python root directory, which makes managing different projects using different dependencies very difficult. There are 2 ways to solve this issue: have separate Python versions installed for each project (Anaconda, hard to work with and intesive when it comes to space and management) or by creating a virtual environment folder, usually named `.venv`, in the project root and storing all dependencies there, detaching the Python version.

To make this easy to manage we can use [UV](https://docs.astral.sh/uv/), a Python package manager written in Rust, which allows us to store envinronment information inside just a few small files, which we can then use to recreate the environment the project was developed in. Thus it makes managing project dependencies and portability trivial.

## How to use

First, install [UV](https://docs.astral.sh/uv/getting-started/installation/) (preferably install as standalone).

You can now create a new project by running

```bash
uv init <project-name>
```

which will create a new folder containing the following important files: `.python-version` and `pyproject.toml`. These will be used to manage and recreate the environment.

By default uv will use the default Python version available, but it can be configured to both use and download specific Python version, see [Python versions](https://docs.astral.sh/uv/concepts/python-versions/#managed-and-system-python-installations).

You can sync the dependencies files with your environment by running:

```bash
uv sync
```

This will create (or update if already present) a `.venv` directory that will contain all the dependencies of the project.

You can then activate the environment in the command line by running

```bash
./.venv/Scripts/activate
```

Or from the UI in most IDEs.

If you start from scratch you can run 

```bash
uv venv
```

to create a virtual environment.

If you want to add more dependencies you use:

```bash
uv add <package-name>
```

and you also specify the source if needed (this will install Pytorch with CUDA, if not specified the cpu version will be installed):

```bash
uv add torch torchvision --index-url "https://download.pytorch.org/whl/cu118"
```

For more information see the [docs](https://docs.astral.sh/uv/getting-started/features/).