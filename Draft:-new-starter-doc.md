The aim of this document is to collate all links in a dev-friendly way. The setup is also ordered for easier completion. 

# Tools
## Delivery
Slack
* General chat and announcements 
* Requesting a PR review

Google
* Google Calendar for scheduling
* Google Meet is preferred over Slack huddles

Jira
* The [board](https://govukverify.atlassian.net/jira/software/c/projects/AUT/boards/193) is fairly standard except for the "sign off review" column. A ticket is only moved to "sign off review" once it has been merged. Then, once a week, all devs join the "Play down the review column" session to discuss merged tickets and move tickets to the "done" column.

Confluence

Mural

## Technical
IntelliJ 

VS Code

GitHub

AWS & Terraform

Splunk

Grafana

# Setup
1. [One Login new starter guide](https://di-team-manual.london.cloudapps.digital/new-starter-guide/). If you notice anything missing or outdated, please raise a PR [here](https://github.com/alphagov/digital-identity-team-manual/tree/626b8abda050800eae88c77c0d0d6f1e4ec749cc/source/new-starter-guide).

2. Set up a pre-commit git hook to run `./gradlew spotlessCheck`
***

# Style and formatting
Commit messages

PR style

Terraform

# General workflow
1. Attend the kick-off session for the ticket you will be picking up, or request a kick-off if needed.
2. Assign yourself to the ticket and move to "in progress".
3. Complete dev work. 
4. For any substantial work, ensure commit messages follow [the guide] which will likely require rebasing.
5. Raise a PR (for larger tickets, raising multiple PRs is encouraged).
6. Post the PR in the #di-auth-developers Slack channel, mentioning @di-login-developers. When someone starts reviewing a PR they tend to add the :eyes: reaction. Once the PR is approved, this is changed to a :tick: reaction.
7. 

# Alerting

* TODO need to update guide to install Java 17
* TODO new starter guide says gds-cli is used for AWS accounts but it should be control tower and SSO





