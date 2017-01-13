This page is a statement of how things should be, not how things currently are. This design document should be used to further work on our project until we can meet the desired design.

# Check
A check pipeline runs tests on a newly opened or modified pull request. GitHub will send a web hook when a PR is created or modified. Zuul reacts to these hooks by way of a trigger, and a pipeline can be configured to react to such a trigger.

A check pipeline is [http://docs.openstack.org/infra/zuul/zuul.html#pipelines](independent), and tests the change as presented, as if it were merged immediately. The check pipeline will set a commit [status](https://developer.github.com/v3/repos/statuses/) on the commit that is the tip of the PR to `pending`. Zuul names this status the same name as the pipeline that generates it (e.g. check_github).

When the jobs pass or fail, Zuul will set the status to either `success` or `failure`, and will provide a link to the logs URL from the job(s) executions.

**On success, Zuul will also add a [pull request review](https://developer.github.com/v3/pulls/reviews/) with an event of `approve`. This provides our system with the ability to query whether we've passed the check pipeline, and to trigger the gate pipeline. Additionally, when the check pipeline starts, it will dismiss any review it has added to the pull request.**

**On failure, Zuul will also comment on the pull request indicating the failure, and add a pull request review with an event of `request_changes`. This clearly indicates to the pull request viewers that the check job(s) have failed.**

## Check triggers
Triggers are via web hooks sent from github. The following hooks are used as triggers:
* `pr-open`
* `pr-change`
* `pr-reopen`
* `pr-comment` with a comment value of `recheck`

# Gate
A gate pipeline is a [DependentPipelineManager](http://docs.openstack.org/infra/zuul/zuul.html#pipelines) which creates a queue of changes to be tested together to be merged. Gate pipelines should be triggered when a pull request has reached a state in which it _could_ be merged and humans have approved the change to be merged. A gate pipeline will execute a series of tests which may or may not be the same tests as the check pipeline, and it will do so in an efficient way regarding other changes in the same queue. Gate pipelines are triggered through GitHub events as well.

**A gate pipeline has requirements before it can be entered. For GitHub, we require that a change has passed the check pipeline already, and that a human with write access has approved the change for merging, and that no other humans with write access have requested changes via a review.**

When the jobs attached to the pipeline start, a status named for the pipeline will be set to `pending`.

When the jobs attached to the pipeline pass, the status will be set to `success`, and the change will be merged via the GitHub API.

If the jobs attached to the pipeline fail, the status will be set to `failure`.

## Gate triggers
Triggers are via web hooks sent from github. The following hooks are used as triggers:
* **`pull_request_review` with an event of `approve`**
* `pr-comment` with a comment value of `gate-recheck`

## Gate requirements
Requirements are based on the state of the pull request, which will need to be examined to determine.
* **[reviews](https://developer.github.com/v3/pulls/reviews/#list-reviews-on-a-pull-request) with state of `approve` from our user and at at least one other user with write access.**
* **[reviews](https://developer.github.com/v3/pulls/reviews/#list-reviews-on-a-pull-request) absence of any reviews with state `REQUEST_CHANGES` from users with write access**