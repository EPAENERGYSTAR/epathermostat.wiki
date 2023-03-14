# Gitflow

We have been using [Gitflow](https://github.com/petervanderdoes/gitflow-avh) (AVH Edition) for handling branches in git.

This document won't attempt to try to explain the intricacies of gitflow, which can become a complex and opinionated beast. This will only attempt to describe the way that gitflow has been used for the EPA project.

Currently we have the following branches under the epathermostat repo:

* `master` (currently the released version of the 1.7.x branch)
* `develop` (currently the "development" version of the 1.7.x branch. This is used for testing various changes prior to creating releases)
* `feature/epathermostat_2.0`: The main development branch for the 2.x version of epathermostat.

All of the following branches derive from `feature/epathermostat_2.0`

* `feature/epa2.0_line_voltage`: Branch for line voltage thermostats that maintains some parity with `feature/epathermostat_2.0`.
* `feature/epa2.0_canada_postal_code_test`: Test to see if we could do Canadian postal codes. Spoiler: we could. Stale.
* `feature/epa2.0_canadian_thermostats`: Test for Canadian Thermostats. Stale.
* `feature/epa2.0_egregious_tau`: Branch for testing egregious taus. Can likely be deleted.
* `feature/epa2.0_gremlin`: Branch to determine how much data we could delete before everything fell apart. A historical curiosity.
* `feature/epa2.0_tau_experiments`: Experiments with Tau. Somewhat current.
* `feature/epa2.0_this_hour_has_60_minutes`: Experiments with checks for more than 60 minutes of runtime. Stale.

## Initialize

In order to use gitflow you'll need to do the following:

* Download gitflow and install it on your local machine (see the installation instructions in the repo above.)
* Run `git flow init -d` in your copy of the `epathermostat` repo. 
    - Note: You'll need to do this in every copy of the repo.

## Releases

In order to cut a release branch use the following command:

`git flow release start [release version number]`

This will create a release based off of the develop branch. If you'd prefer to use a different branch use the following:

`git flow release start [release version number] feature/epathermostat_2.0`

This will create a release from the `feature/epathermostat_2.0` branch.

## New development 

Creating new branches under gitflow is cheap and cheerful (some might say too cheap and/or cheerful).

To create a new branch based off of `feature/epathermostat_2.0` use the following:

`git flow feature start [feature_name] feature/epathermostat_2.0`

When done with the feature you can simply use the following to merge the branch back into `feature/epathermostat_2.0`:

`git flow feature finish` (you can also use the name of a feature branch to merge that back in).

## Merging other feature branches

You'll note that there are several feature branches above. Eventually you may want to merge them into the original code. Great! Here's how you can do that without losing what's left of your hair.

First you'll want to ensure that all branches are up-to-date. Do a `git fetch` to make sure that everything is in sync.

Next, you'll want to checkout the feature branch. Let's merge in `feature/epa2.0_line_voltage` as an example.

`git checkout feature/epa2.0_line_voltage`

`git merge feature/epa2.0_line_voltage`

Make sure that things are still as you expect and that things weren't overwritten along the way.

Then:

`git flow feature finish feature/epa2.0_line_voltage`

And you're all set.

## Merging 2.x back into 1.7.x

Eventually we'll release the 2.x branch of the `epathermostat` software. This will pose issues because the `develop` and `feature/epathermostat_2.0` branches have diverged significantly.

First step: do not panic.

You can merge in the other feature branches for epa2.0 as necessary. You'll want to do this because their parent is going away soon. See above for details on how to make that happen.

First, make sure you're in `feature/epathermosat_2.0`

`git checkout feature/epathermostat_2.0`

If you are feeling brave type the following:

`git flow feature finish`

And follow the instructions.

If this doesn't work you'll need to do some more digging to determine how to get things situated properly. Again, do not panic. 

