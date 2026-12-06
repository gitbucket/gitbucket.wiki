The GitBucket api/webhook is designed for compatibility with [GitHub's implementation](https://docs.github.com/en/free-pro-team@latest/rest).

The API endpoints are reachable under: `http(s)://yourgitbucket/api/v3`

GitBucket does not fully implement the GitHub API/webhook and respects only a subset of parameters. If you find some behavior different from GitHub, it can be a GitBucket bug or a feature not yet implemented :).

## Authentication

 * [x] [personal OAUTH token in header](https://docs.github.com/en/free-pro-team@latest/rest/overview/resources-in-the-rest-api#oauth2-token-sent-in-a-header)
   * The tokens can be created via the UI, by going into the "Account Settings" menu and selecting the "Applications" tab.
 * [x] [Basic Authentication](https://docs.github.com/en/free-pro-team@latest/rest/overview/other-authentication-methods#basic-authentication) (since v4.3)
 * [x] [OAuth2 Token (sent as a parameter)](https://docs.github.com/en/free-pro-team@latest/developers/apps/authorizing-oauth-apps) (since v4.31.0)
 * [ ] [<del>OAuth2 Key/Secret</del>](https://docs.github.com/en/free-pro-team@latest/rest/overview/resources-in-the-rest-api#oauth2-keysecret) not supported yet.


## API

 * Root Endpoint
   * [List endpoints](https://web.archive.org/web/20160625135719/https://developer.github.com/v3/#root-endpoint) (since v4.3, Only rate-limit endpoint explained)
 * Issues
   * [List issues for a repository](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#list-issues-for-a-repository) (since v4.9)
   * [Get an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#get-an-issue) (since v4.8)
   * [Create an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#create-an-issue) (since v4.9)
   * Comments
     * [List issue comments](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#list-issue-comments)
     * [Get an issue comment](https://docs.github.com/en/rest/reference/issues#get-an-issue-comment) (since v4.35.0)
     * [Update an issue comment](https://docs.github.com/en/rest/reference/issues#update-an-issue-comment) (since v4.35.0)
     * [Create an issue Comment](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#create-an-issue-comment)
     * [Delete an issue comment](https://docs.github.com/en/rest/reference/issues#delete-an-issue-comment) (since v4.35.0)
   * Labels
     * [List labels for a repository](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#list-labels-for-a-repository) (since v3.11)
     * [Get a label](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#get-a-label) (since v3.11)
     * [Create a label](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#create-a-label) (since v3.11)
     * [Update a label](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#update-a-label) (since v3.11)
     * [Delete a label](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#delete-a-label) (since v3.11)
     * [List labels for an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#list-labels-for-an-issue) (since v4.30)
     * [Add labels to an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#add-labels-to-an-issue) (since v4.30)
     * [Remove a label from an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#remove-a-label-from-an-issue) (since v4.30)
     * [Replace all labels for an issue](https://github.com/octokit/plugin-enterprise-compatibility.js/issues/61) (since v4.30)
     * [Remove all labels from an issue](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#remove-all-labels-from-an-issue) (since v4.30)
   * Milestones
     * [List milestones](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#list-milestones) (since v4.35.0)
     * [Create a milestone](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#create-a-milestone) (since v4.35.0)
     * [Get a milestone](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#get-a-milestone) (since v4.35.0)
     * [Update a milestone](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#update-a-milestone) (since v4.35.0)
     * [Delete a milestone](https://docs.github.com/en/free-pro-team@latest/rest/reference/issues#delete-a-milestone) (since v4.35.0)
 * Pull Requests
   * [List pull requests](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#list-pull-requests)
   * [Create a pull request](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#create-a-pull-request) (since v4.30)
   * [Get a pull request](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#get-a-pull-request)
   * [Update a pull request](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#update-a-pull-request) (since v4.35.0)
   * [List commits on a pull request](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#list-commits-on-a-pull-request)
   * [Check if a pull request has been merged](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#check-if-a-pull-request-has-been-merged) (since v4.30)
   * [Merge a pull request](https://docs.github.com/en/free-pro-team@latest/rest/reference/pulls#merge-a-pull-request) (since v4.35.0)
 * Repositories
   * [List public repositories](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-public-repositories) (since v4.35.0)
   * [List repositories for the authenticated user](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repositories-for-the-authenticated-user) (404 in v4.48.0, fixed in v4.49.0)
   * [List repositories for a user](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repositories-for-a-user)
   * [List organization repositories](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-organization-repositories)
   * [List repository tags](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repository-tags) (since v4.35.0)
   * [Get a repository](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-a-repository)
   * Get a repository by ID: `GET /repositories/{id}` (since v4.47.0)
   * [Create a repository for the authenticated user](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#create-a-repository-for-the-authenticated-user)
   * [Create an organization-repository](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#create-an-organization-repository)
   * [Enabling and disabling branch protection](https://web.archive.org/web/20160216211709/https://developer.github.com/v3/repos/#enabling-and-disabling-branch-protection) (since v3.11)
   * Forks
     * [List forks](https://docs.github.com/en/rest/repos/forks#list-forks) (since v4.47.0)
     * [Create a fork](https://docs.github.com/en/rest/repos/forks#create-a-fork) (since v4.47.0)
   * Status
     * [Create a commit Status](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#create-a-commit-status)
     * [List Statuses for a specific Ref](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-commit-statuses-for-a-reference)
     * [Get the combined Status for a specific Ref](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-the-combined-status-for-a-specific-reference)
   * Branches
     * [List all branches for this repository](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-branches) (since v4.3)
     * [Get a branch](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-a-branch) (since v4.30)
     * [Get branch protection](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-branch-protection) (since v4.35.0)
     * [Delete branch protection](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#delete-branch-protection) (since v4.35.0)
     * [Get status checks protection](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-status-checks-protection) (since v4.35.0)
     * [Get all status check contexts](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-all-status-check-contexts) (since v4.35.0)
   * Commits
     * [List commits](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-commits) (since v4.34)
     * [List branches for HEAD commit](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-branches-for-head-commit) (since v4.35.0)
     * [Get a commit](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-a-commit) (since v4.17)
   * Contents
     * [Get a repository README](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-a-repository-readme) (since v4.35.0)
     * [Get repository content](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-repository-content) (since v4.3)
     * [Create or update file contents](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#create-or-update-file-contents) (since v4.31)
   * Reference
     * List all references: `GET /repos/{owner}/{repo}/git/refs` (since v4.37.0)
     * [Get a reference](https://docs.github.com/en/free-pro-team@latest/rest/reference/git#get-a-reference) (since v4.3)
     * [Create a reference](https://docs.github.com/en/free-pro-team@latest/rest/reference/git#create-a-reference) (since v4.35.0)
     * [Update a reference](https://docs.github.com/en/free-pro-team@latest/rest/reference/git#update-a-reference) (since v4.35.0)
     * [Delete a reference](https://docs.github.com/en/free-pro-team@latest/rest/reference/git#delete-a-reference) (since v4.35.0)
   * Collaborators
     * [List repository collaborators](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repository-collaborators) (since v4.3)
     * [Check if a user is a repository collaborator](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#check-if-a-user-is-a-repository-collaborator) (since v4.35.0)
     * [Add user as a collaborator](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#add-a-repository-collaborator) (since v4.30)
     * [Remove user as a collaborator](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#remove-a-repository-collaborator) (since v4.30)
     * [Get repository permissions for a user](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-repository-permissions-for-a-user) (since v4.35.0)
   * Webhooks
     * [List repository webhooks](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repository-webhooks) (since v4.35.0)
     * [Create a repository webhook](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#create-a-repository-webhook) (since v4.35.0)
     * [Get a repository webhook](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#get-a-repository-webhook) (since v4.35.0)
     * [Update a repository webhook](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#update-a-repository-webhook) (since v4.35.0)
     * [Delete a repository webhook](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#delete-a-repository-webhook) (since v4.35.0)
 * Releases (GitBucket identifies releases by tag name and assets by `file_id`, not by numeric IDs)
   * [List releases](https://docs.github.com/en/rest/releases/releases#list-releases) (since v4.31.0)
   * [Get the latest release](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) (since v4.31.0)
   * [Get a release by tag name](https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name) (since v4.31.0)
   * [Create a release](https://docs.github.com/en/rest/releases/releases#create-a-release) (since v4.31.0)
   * [Update a release](https://docs.github.com/en/rest/releases/releases#update-a-release): `PATCH /repos/{owner}/{repo}/releases/{tag}` (since v4.31.0)
   * [Delete a release](https://docs.github.com/en/rest/releases/releases#delete-a-release): `DELETE /repos/{owner}/{repo}/releases/{tag}` (since v4.31.0)
   * [Upload a release asset](https://docs.github.com/en/rest/releases/assets#upload-a-release-asset): `POST /repos/{owner}/{repo}/releases/{tag}/assets?name={name}` on the API host, not an upload host (since v4.31.0; v4.48.0 and older can store large uploads truncated, fixed in v4.49.0)
   * [Get a release asset](https://docs.github.com/en/rest/releases/assets#get-a-release-asset): `GET /repos/{owner}/{repo}/releases/{tag}/assets/{file_id}` (since v4.31.0)
 * Users
   * [Get a user](https://docs.github.com/en/free-pro-team@latest/rest/reference/users#get-a-user)
   * [Get the authenticated user](https://docs.github.com/en/free-pro-team@latest/rest/reference/users#get-the-authenticated-user)
   * [Get a user using their ID](https://docs.github.com/en/rest/users/users#get-a-user-using-their-id) (since v4.48.0)
   * [Update the authenticated user](https://docs.github.com/en/free-pro-team@latest/rest/reference/users#update-the-authenticated-user) (since v4.30)
   * [Get all users](https://docs.github.com/en/free-pro-team@latest/rest/reference/users#list-users) (since v4.30)
   * [List repositories for a user](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-repositories-for-a-user) (since v4.3)
   * [Create a new user](https://docs.github.com/en/enterprise-server@2.21/rest/reference/enterprise-admin#create-a-user) (since v4.30)
   * [Suspend a user](https://docs.github.com/en/enterprise-server@2.21/rest/reference/enterprise-admin#suspend-a-user) (since v4.30)
   * [Unsuspend a user](https://docs.github.com/en/enterprise-server@2.21/rest/reference/enterprise-admin#unsuspend-a-user) (since v4.30)
 * Groups
   * [List your groups](https://docs.github.com/en/rest/orgs/orgs#list-organizations-for-the-authenticated-user) (since v4.30; 404 in v4.48.0, fixed in v4.49.0)
   * [List groups for a user](https://docs.github.com/en/rest/orgs/orgs#list-organizations-for-a-user) (since v4.30)
   * [List all groups](https://docs.github.com/en/free-pro-team@latest/rest/reference/orgs#list-organizations) (since v4.30)
   * [Get a group](https://docs.github.com/en/free-pro-team@latest/rest/reference/orgs#get-an-organization) (since v4.3)
   * [List repositories for this group](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#list-organization-repositories) (since v4.3)
   * [Create a new group](https://docs.github.com/en/enterprise-server@2.21/rest/reference/enterprise-admin#create-an-organization) (since v4.31.0)
 * GitBucket-only
   * List installed plugins: `GET /gitbucket/plugins` (since v4.23.0)
   * Get raw file contents: `GET /repos/{owner}/{repo}/raw/{ref}/{path}` (since v3.10)
   * Close or reopen an issue or pull request with a comment: `POST /repos/{owner}/{repo}/issues/{number}/comments?action=close` or `?action=reopen` (since v3.13)

### Example

With a default local installation, having created a token for the `root` user, calling

```
curl -H "Authorization: token 6b690aa9e528c54835619b2cb717f61035e9a013" http://localhost:8080/api/v3/user
```

answers

```
{"login":"root","email":"root@localhost","type":"User","site_admin":true,"created_at":"2016-04-01T13:27:12Z","url":"http://localhost:8080/api/v3/users/root","html_url":"http://localhost:8080/root"}
```

## WebHook Events

 * [CreateEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#create)
 * [IssuesEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#issues)
 * [IssueCommentEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#issue_comment)
 * [PullRequestReviewCommentEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#pull_request_review_comment)
 * [PullRequestEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#pull_request)
 * [PushEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#push)
 * [GollumEvent](https://docs.github.com/en/free-pro-team@latest/developers/webhooks-and-events/webhook-events-and-payloads#gollum)