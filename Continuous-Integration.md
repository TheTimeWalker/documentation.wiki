# Goals

- Automated builds after every git push.
- [Coding guidelines](Coding-Guidelines) checks with [cpplint](https://github.com/cpplint/cpplint).

# GitHub Actions

[GitHub Actions](https://github.com/features/actions) are used as the continuous integration platform.  
The action scripts are stored in the folder `.github/workflows/`.

# Creating a Release

A release is automatically created with a GitHub action if a new tag is created.
- Release tag format: `v<MAJOR>.<MINOR>.<FIX>`  
  Example: `v0.4.1`
- Only tags starting with `v` are used for an automated release build.
- Release tags should only be created from the master branch.

## Release Example

1. Checkout latest master branch:

        git checkout master
        git pull

1. Create a release tag to trigger a release build:

        git tag -a v0.4.0 "Milestone x.y release"
        git push origin v0.4.0 

1. Check the Actions tab in the GitHub repository.  
   A build should have been started and after a successful run a new release is created with the build artifacts attached.