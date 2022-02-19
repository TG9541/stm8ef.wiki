# Build and Test Automation

## We now use GitHub Actions

Since [Travis-CI.org](https://travis-ci.org/) was discontinued a while ago STM8 eForth migrated to GitHub Actions (which is far more convenient to use) instead of moving to [Travis-CI.com](https://travis-ci.com/). At this point I'd like to thank Travis-CI for helping to make STM8 eForth better!

The docs below will be updated eventually - until then please ignore the Travis-CI set-up guide. GitHub Actions should work out of the box.

In the meantime please have a look at the [GitHub Action Workflow](https://github.com/TG9541/stm8ef/blob/master/.github/workflows/build-test.yml).

## Building and Testing with Docker containers 

STM8 eForth uses Travis-CI and Docker containers for build and test automation. The build system is based on old fashioned Make, the test automation is a bit of a unique beast in the world of embedded control.  

## The Continuous Integration Framework

STM8 eForth test automation is part of a continuous integration process which uses the GitHub "protected branches" feature (`master` is protected), [Travis-CI](https://travis-ci.org/) (free for FOSS projects). It uses a [Docker image](https://hub.docker.com/r/tg9541/docker-sdcc/) with the tool chain, which includes [uCsim](http://mazsola.iit.uni-miskolc.hu/~drdani/embedded/ucsim/), for building, testing, and deploying STM8 eForth binaries to [GitHub Releases](https://github.com/TG9541/stm8ef/releases).

Besides the STM8 eForth repository, the relevant configuration items are:

* [Test board configuration](https://github.com/TG9541/stm8ef/tree/master/test)
* [Travis-CI configuration](https://github.com/TG9541/stm8ef/blob/master/.travis.yml)
* [Travis-CI STM8EF test result](https://travis-ci.org/TG9541/stm8ef)
* [docker-sdcc Dockerfile](https://github.com/TG9541/docker-sdcc)

The test automation is part of the STM8 eForth Framework, and its designed to reduce the effort of reproducing the build, and test process.

The required steps are:

1. fork the STM8 eForth repository
2. create a Travis-CI account
3. link your fork to your Travis-CI account
4. create a set of [secure credentials for deployment](https://docs.travis-ci.com/user/deployment/releases/)
5. copy the credentials into your [.travis.yml](https://github.com/TG9541/stm8ef/blob/e338f7dc833b7460d86d5faf995b30e04e9df3c9/.travis.yml#L19)

Feel free to file a "support ticket" in the issue tracker if you need more information.

## Travis-CI Configuration

This project uses the free Travis-CI services for FOSS projects for quality assurance (commits and pull requests), and releases (triggered by tagging in the `master` branch). Downstream projects use a similar method for Forth code test and release automation based on STM8 eForth binary releases. 

This section describes how forks and downstream projects can easily replicate the setup.

### Steps on Tracis-CI:
Create and configure a Travis-CI account

* create a free [Travis-CI](https://travis-ci.org) account
* link your GitHub account to Travis-CI
* on GitHub, fork TG9541/stm8ef
* on Travis-CI, sync your repositories, find your fork in the repository list and activate it
* edit `.travis.yml` in your fork to point to your repository
* test your set-up by triggering a build manually

### Steps on GitHub

Protect your `master` branch in settings by checking the following in GitHub "Stettings/Branches/Branch Protection"

* "Protect this branch"
* "Dismiss stale pull request approvals when new commits are pushed"
* Optionally: "Require review from Code Owners"
* "Require status checks to pass before merging"
* "Require branches to be up to date before merging"
* "continuous-integration/travis-ci"
* Optionally: Include "Enforce all configured restrictions for administrators".

### Configure Release Automation

An automated release to GitHub Releases works by giving Travis-CI a GitHub "access token":
 
* install the Travis CLI tool
* run `travis setup releases --force` for creating a secure token
  * enter your credentials (will be encrypted and only usable between your Travis-CI and GitHub accounts)
  * compare your new `.travis.yml` with the one in this repository, add missing lines
* tag your master branch to check if release works

## Using `utils/tester.fs`

The library file [utils/tester.fs](https://github.com/TG9541/stm8ef/blob/master/lib/utils/tester.fs) provides a facility for testing Forth words.

As an example, the core word `SWAP` can be tested with the following code:
```
#require utils/tester.fs

T{ 511 1 SWAP -> 1 511 }T
```

`T{` is just "syntactic sugar", `511 1 SWAP` is what we want to test, `->` saves stack depth and result values, and `}T` compares the saved results with the expected values on the stack.

It's also possible to run regression tests on words that output text to the console. The following example tests `.( ..)` (comment-print):

```
#require utils/tester.fs

T{e .( abc123) e-> 6 444 }T
```

`T{e` redirects the console output to a test output word that counts characters, and sums up their ordinal value, `.( abc123)` is the phrase under test, `e->` restores the console output vector, and puts the result of the test output word to the stack. `}T` compares the results with the expected values.

A practical way for getting the compare values is to first run the test with dummy values, and then copy the expected result to the test code.

The effectiveness of the comparison is limited: swapped characters can't be detected. Applying a CRC instead of a sum would improve detection but for automated regression tests the presented approach is sufficient.

Please refer to [test/board.fs](https://github.com/TG9541/stm8ef/blob/master/test/board.fs) for the collection of tests currently run against the STM8 eForth core.