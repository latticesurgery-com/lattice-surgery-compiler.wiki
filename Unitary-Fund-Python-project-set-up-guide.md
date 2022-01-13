# UF Python project setup guide

## General reccomendations

Many ideas here revolve around python scripts, installed with pip, to be called from the command line (E.g. `black`,`mypy`). So make sure that your python env's `bin` folder is in the path `$PATH`. This is taken care automatically when using tools like pipenv.

## Topics
### Issue Template:

Issue templates are a great way to get better input from users and developers, when requesting work to be done or reporting a bug.

To set them up, create the folder `.github/ISSUE_TEMPLATE/` and add issue templates there, for example `.github/ISSUE_TEMPLATE/bug_report.md`.
An excellent example for issue templates to look at is [Mitiq](https://github.com/unitaryfund/mitiq/tree/master/.github/ISSUE_TEMPLATE).


### Enforce typing with `mypy`
Enforcing type correctness [can be very beneficial](https://dropbox.tech/application/our-journey-to-type-checking-4-million-lines-of-python#why-type-checking) to mid size to large projects.

[Mypy](http://mypy-lang.org/) is a static a powerful analysis tool that can enforce type correctness. 

To typecheck all files in directory `src`:
```
mypy src
```

If some of your packages you include has missing or incomplete type annotations you can try: 

```
mypy --ignore-missing-imports src
```

A common problem found when checking an existing code base with mypy, is the list of [sub classe instances](https://stackoverflow.com/questions/53275080/mypy-creating-a-type-that-accepts-list-of-instances-of-subclasses).
Just changing the appropriate `List`s to `Sequence`s in the type annotations should fix the problem.

### Formatting with flake8 and black:
TODO


### Packaging and ebnvironment set up with `Setupcfg`
To install the requirements to a virtual env:
TODO

### Pre commit hooks:
Pre-commit can run checks on your code every time you run `git commit`. It's enabled by adding a `.pre-commit-config.yaml` file to the root of your repository.
Check out [this example](https://github.com/latticesurgery-com/lattice-surgery-compiler/blob/a7aec567f6cf79f249ff439c9473e2ca01aa9ddf/.pre-commit-config.yaml) to set up pre-commit to run `black`,`isort`,`flake8` and `mypy`.

Follow [this guide](https://pre-commit.com/#install) to set up pre commit. Make sure that the bin of the env where you installed pre-commit is in your `$PATH`. Also if you want to force pre-commit to run on all files, you can use `pre-commit run --all-files`.

#### Enable pre-commit.ci (2 min)
Runs the pre-commit checks on every pull request. Highly desirable as it can handle all formatting and type checking.
- Go to https://pre-commit.ci/
- Log in with Githib
- Authorize the pre-commit ci github app
- Add an installation
- Select the organization
- Under repository access add the desired repository