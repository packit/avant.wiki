# User Guide


## Comparison to BugZilla-based process

| Aspect              | Old Workflow (Bugzilla + fedora-review-service)                                         | New Workflow (Forgejo + CI)                                                                       |
|---------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **Submission**      | Create a Bugzilla ticket, upload the SRPM/Spec to a server, and paste links into the ticket.  | Push to Git and open a Pull Request. Integrated directly with source code.                     |
| **Feedback Trigger**| `fedora-review-service` starts a build on COPR and posts after a delay when it's complete.                | Checks run instantly when a PR is opened or updated.                                           |
| **Feedback Format** | One long text comment in Bugzilla, combining all results into a single report.            | Separate pass/fail checks shown directly in the PR UI.                                         |
| **Failure Analysis**| Must check the report to find the root cause, often buried in text.                        | Clear at-a-glance failures (e.g., “Installability Test”) with direct links to detailed logs.   |
| **Iteration Cycle** | Fix the issue, rebuild/upload the SRPM, and post new links in a comment.                  | Commit and push changes. The PR updates automatically and all checks re-run.                   |

## Usage

The service currently runs for [review](https://codeberg.org/avant/review) 
repository on codeberg.org for testing purposes.

The workflow is simple, when you need to submit a package,
prepare the patches and `.spec` file for your package.

```bash
git clone https://codeberg.org/avant/review.git
cd review
git checkout new_review
git add .
git commit -m "Package Review: <your-package-name>"
```

Then, you can start a review for a package by creating a pull request.

<img alt="image" src="https://github.com/user-attachments/assets/1eb376a4-f22e-40d4-b28f-2f0f7e49a165" />

As the PR is created, the service will start to run tasks on the package.

<img width="975" height="421" alt="image" src="https://github.com/user-attachments/assets/73e27e6e-19b2-4ab4-9b8e-4c2d489dc325" />

You have to wait until the tasks are completed, they will turn green or red depending on the result of the tasks.


Currently, the service runs these three tasks:

- copr build
- installability test
- rpmlint check

After a successful COPR build, the service will post a `fedora-review` tool formatted output from the service.

In this example, the package is clearly broken, we can also see it below that the package fails to install in a clean mock build. Navigate to the details page and look for the task run relating to your PR to look for the logs.

<img alt="image" src="https://github.com/user-attachments/assets/35b46811-d2ed-4f2a-9c7f-06f573e9aefd" />
<img alt="image" src="https://github.com/user-attachments/assets/98eb6436-1fc1-4d21-a296-e76a57aec3a1" />
<img alt="image" src="https://github.com/user-attachments/assets/015e7cc1-9eae-495e-b6b4-664309409715" />
<img alt="image" src="https://github.com/user-attachments/assets/20cb5c11-783b-4b32-a21a-cddf4d56847d" />


Once you are aware the package is broken, you can make the necessary fixes and push the changes again the service will start to run the tasks again.

Someone from the packaging team will review the package and approve it if everything is fine.
Once, you are happy with the package, you can close the PR and then you can look for a sponsor to secure a dist-git repo for the package.

