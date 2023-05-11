# Procedure
Developers involved in the project shall follow guidelines listed below for their additions to be implemented into the functioning application. This guide outlines the standards and best practices required for your feature/task to be considered complete. This guide should also be used as reference for individuals reviewing another individuals code.

## Pull Requests
A pull request MUST be submitted for the feature to be merged into develop branch. Please follow the guidance below for the various states of your pull request and best practice to prepare it for review.

### Draft -> Public Review
When you create a pull request you should start the pull request as a draft. Pull requests shall target the develop branch always!
#### Requirements
- Your branch shall have all action pipelines passing
- Your branch shall have ALL areas of the template filled out
  - **NOTE:** Certain sections may be omitted with an N/A response however this N/A response must be accompanied by a reasoning. Ex: _N/A (no forward facing changes to screenshot)_
- Your branch shall meet feature/task requirements (_see [User Acceptance](#user-acceptance)_)
- The pull request shall be up to date with the develop branch
- The pull request shall maintain the testing requirements (_see [Testing](#testing)_)

### Review -> Merged
Once your pull request has moved from draft to 'ready for review', you must meet the following criteria before your branch can be merged into develop.
#### Requirements
- The pull request shall meet all the requirements for _**Draft -> Public Review**_
- The pull request shall have all threads resolved
- The pull request shall have _at minimum_ 2 accepted reviews

Once these requirements have been met, the developer may merge their changes into the develop branch.

## Testing
We follow two testing strategies to ensure a wide coverage of our applications functionality. We are utilizing playwright to handle the end-to-end tests and pyunit for our unit testing. Coverage reports are produced automatically when running _**--tests all**_ in our cli tool for running tests.

```sh
poetry run python -m tests.cli
```
_adding --tests all is optional here (the default is all)_

### Requirements
- Our tests shall maintain a C0 coverage of >75%
- All new features added shall add testing to cover behavior
  - New code (ie function/class/file) shall have been partially covered by added testing
- You shall follow test driven development principles, our tests will be written first
- You shall follow the standards outlined for each testing framework below

### End-to-End
```sh
poetry run python -m tests.cli --test playwright
```
#### Standards
- New tests shall be placed in the project directory: _**tests/feature/**_
- Large feature additions should have a dedicated folder labeled after the feature with smaller test files broken down inside the directory.
  - A 'large addition' is typically a feature with 3 or more points (use best judgement), or several pages added.
  - File names should make sense relative to the things it is testing and follow snake_case conventions
- Tests shall be written as functions following the syntax _**test_name**_ and follow snake_case format.
- Test docstrings shall be written from the perspective of the user and outline what the test is attempting to achieve.
**Example Test:**
```python
def test_add_documents_in_sidebar():
   '''
   As I user, when I open the sidebar I shall see
   a link to the add documents page.
   '''
   # playwright tests here
```

### Unit tests
```sh
poetry run python -m tests.cli --test pyunit
```


#### Standards

## Branch Strategy
**Always branch off of develop!**

_When working on a new feature_
1. Checkout develop branch
2. Create new branch off of develop
3. Merge develop changes periodically
4. Create PR with base set to develop

_When working on a release (end of sprint)_
1. Checkout develop branch
2. Branch off develop, name the new branch with format: **_release\_\{version_number\}_**
    - See versioning: [Versioning](#versioning)
3. Create PR for this branch with base set to _**main**_

# User Acceptance
User Acceptance Criteria is added to each of the stories on Jira and also documented in the Sprint # Artifacts.

# Versioning
To simplify versioning, we will tie versioning to our sprint number.
For example, on sprint 1, our release version produced is version 1 and would therefore be named **_release\_1.0_**. This format is considered _**major.minor**_ where major represents sprint version and minor represents additional patches made to the sprint version (which shouldn't hopefully be necessary)