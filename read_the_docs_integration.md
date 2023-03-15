# Read the Docs integration

The `epathermostat` repository is linked to the [Read the Docs](https://readthedocs.org/projects/epathermostat/) documentation using a [Webhook](https://github.com/EPAENERGYSTAR/epathermostat/settings/hooks) on Github. This Webhook is fired off when the following conditions are met:

* Pull requests
    - Pull request assigned, auto merge disabled, auto merge enabled, closed, converted to draft, demilestoned, dequeued, edited, enqueued, labeled, locked, milestoned, opened, ready for review, reopened, review request removed, review requested, synchronized, unassigned, unlabeled, or unlocked. 
* Push requests
    - Git push to a repository

The "payload" URL is the following URL:

* `https://readthedocs.org/api/v2/webhook/github/epathermostat/`

Currently we're using the configuration from the following location:

* [https://docs.readthedocs.io/en/stable/config-file/v2.html](https://docs.readthedocs.io/en/stable/config-file/v2.html)

The file is stored under the `epathermostat/.readthedocs.yaml` location in the project directory. 

At some point this may need to be updated with future versions of Python or configuration changes. 
