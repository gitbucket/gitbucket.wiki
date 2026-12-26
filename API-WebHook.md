The GitBucket api/webhook is designed for compatibility with [GitHub's implementation](https://docs.github.com/en/rest).

The API endpoints are reachable under: `http(s)://yourgitbucket/api/v3`

GitBucket does not fully implement the GitHub API/webhook and respects only a subset of parameters. If you find some behavior different from GitHub, it can be a GitBucket bug or a feature not yet implemented :).

## Authentication

 * [x] [personal OAUTH token in header](https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api#authenticating-with-a-personal-access-token)
   * The tokens can be created via the UI, by going into the "Account Settings" menu and selecting the "Applications" tab.
 * [x] [Basic Authentication](https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api#using-basic-authentication) (since v4.3)
 * [x] [OAuth2 Token (sent as a parameter)](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) (since v4.31.0)
 * [ ] [<del>OAuth2 Key/Secret</del>](https://web.archive.org/web/20201029061730/https://docs.github.com/en/free-pro-team@latest/rest/overview/resources-in-the-rest-api#oauth2-keysecret) not supported yet.


## API

 * Root Endpoint
   * [List endpoints](https://web.archive.org/web/20160625135719/https://developer.github.com/v3/#root-endpoint) (since v4.3, Only rate-limit endpoint explained)
 * Issues
   * [List issues for a repository](https://docs.github.com/en/rest/issues/issues#list-repository-issues) (since v4.9)
   * [Get an issue](https://docs.github.com/en/rest/issues/issues#get-an-issue) (since v4.8)
   * [Create an issue](https://docs.github.com/en/rest/issues/issues#create-an-issue) (since v4.9)
   * Comments
     * [List issue comments](https://docs.github.com/en/rest/issues/comments#list-issue-comments)
     * [Get an issue comment](https://docs.github.com/en/rest/issues/comments#get-an-issue-comment) (since v4.35.0)
     * [Update an issue comment](https://docs.github.com/en/rest/issues/comments#update-an-issue-comment) (since v4.35.0)
     * [Create an issue Comment](https://docs.github.com/en/rest/issues/comments#create-an-issue-comment)
     * [Delete an issue comment](https://docs.github.com/en/rest/issues/comments#delete-an-issue-comment) (since v4.35.0)
   * Labels
     * [List labels for a repository](https://docs.github.com/en/rest/issues/labels#list-labels-for-a-repository) (since v3.11)
     * [Get a label](https://docs.github.com/en/rest/issues/labels#get-a-label) (since v3.11)
     * [Create a label](https://docs.github.com/en/rest/issues/labels#create-a-label) (since v3.11)
     * [Update a label](https://docs.github.com/en/rest/issues/labels#update-a-label) (since v3.11)
     * [Delete a label](https://docs.github.com/en/rest/issues/labels#delete-a-label) (since v3.11)
     * [List labels for an issue](https://docs.github.com/en/rest/issues/labels#list-labels-for-an-issue) (since v4.30)
     * [Add labels to an issue](https://docs.github.com/en/rest/issues/labels#add-labels-to-an-issue) (since v4.30)
     * [Remove a label from an issue](https://docs.github.com/en/rest/issues/labels#remove-a-label-from-an-issue) (since v4.30)
     * [Replace all labels for an issue](https://github.com/octokit/plugin-enterprise-compatibility.js/issues/61) (since v4.30)
     * [Remove all labels from an issue](https://docs.github.com/en/rest/issues/labels#remove-all-labels-from-an-issue) (since v4.30)
   * Milestones
     * [List milestones](https://docs.github.com/en/rest/issues/milestones#list-milestones) (since v4.35.0)
     * [Create a milestone](https://docs.github.com/en/rest/issues/milestones#create-a-milestone) (since v4.35.0)
     * [Get a milestone](https://docs.github.com/en/rest/issues/milestones#get-a-milestone) (since v4.35.0)
     * [Update a milestone](https://docs.github.com/en/rest/issues/milestones#update-a-milestone) (since v4.35.0)
     * [Delete a milestone](https://docs.github.com/en/rest/issues/milestones#delete-a-milestone) (since v4.35.0)
 * Pull Requests
   * [List pull requests](https://docs.github.com/en/rest/pulls/pulls#list-pull-requests)
   * [Create a pull request](https://docs.github.com/en/rest/pulls/pulls#create-a-pull-request) (since v4.30)
   * [Get a pull request](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request)
   * [Update a pull request](https://docs.github.com/en/rest/pulls/pulls#update-a-pull-request) (since v4.35.0)
   * [List commits on a pull request](https://docs.github.com/en/rest/pulls/pulls#list-commits-on-a-pull-request)
   * [Check if a pull request has been merged](https://docs.github.com/en/rest/pulls/pulls#check-if-a-pull-request-has-been-merged) (since v4.30)
   * [Merge a pull request](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request) (since v4.35.0)
 * Repositories (repository objects have `has_wiki`, `created_at`, `updated_at` and `pushed_at` since v4.49.0; `updated_at` changes when the repository settings are saved, `pushed_at` with pushes, merges, commits in the web UI and wiki edits)
   * [List public repositories](https://docs.github.com/en/rest/repos/repos#list-public-repositories) (since v4.35.0)
   * [List repositories for the authenticated user](https://docs.github.com/en/rest/repos/repos#list-repositories-for-the-authenticated-user) (404 in v4.48.0, fixed in v4.49.0)
   * [List repositories for a user](https://docs.github.com/en/rest/repos/repos#list-repositories-for-a-user)
   * [List organization repositories](https://docs.github.com/en/rest/repos/repos#list-organization-repositories)
   * [List repository tags](https://docs.github.com/en/rest/repos/repos#list-repository-tags) (since v4.35.0)
   * [Get a repository](https://docs.github.com/en/rest/repos/repos#get-a-repository)
   * Get a repository by ID: `GET /repositories/{id}` (since v4.47.0)
   * [Create a repository for the authenticated user](https://docs.github.com/en/rest/repos/repos#create-a-repository-for-the-authenticated-user)
   * [Create an organization-repository](https://docs.github.com/en/rest/repos/repos#create-an-organization-repository)
   * [Enabling and disabling branch protection](https://web.archive.org/web/20160216211709/https://developer.github.com/v3/repos/#enabling-and-disabling-branch-protection) (since v3.11)
   * Forks
     * [List forks](https://docs.github.com/en/rest/repos/forks#list-forks) (since v4.47.0)
     * [Create a fork](https://docs.github.com/en/rest/repos/forks#create-a-fork) (since v4.47.0)
   * Status
     * [Create a commit Status](https://docs.github.com/en/rest/commits/statuses#create-a-commit-status)
     * [List Statuses for a specific Ref](https://docs.github.com/en/rest/commits/statuses#list-commit-statuses-for-a-reference)
     * [Get the combined Status for a specific Ref](https://docs.github.com/en/rest/commits/statuses#get-the-combined-status-for-a-specific-reference)
   * Branches
     * [List all branches for this repository](https://docs.github.com/en/rest/branches/branches#list-branches) (since v4.3)
     * [Get a branch](https://docs.github.com/en/rest/branches/branches#get-a-branch) (since v4.30)
     * [Get branch protection](https://docs.github.com/en/rest/branches/branch-protection#get-branch-protection) (since v4.35.0)
     * [Delete branch protection](https://docs.github.com/en/rest/branches/branch-protection#delete-branch-protection) (since v4.35.0)
     * [Get status checks protection](https://docs.github.com/en/rest/branches/branch-protection#get-status-checks-protection) (since v4.35.0)
     * [Get all status check contexts](https://docs.github.com/en/rest/branches/branch-protection#get-all-status-check-contexts) (since v4.35.0)
   * Commits
     * [List commits](https://docs.github.com/en/rest/commits/commits#list-commits) (since v4.34)
     * [List branches for HEAD commit](https://docs.github.com/en/rest/commits/commits#list-branches-for-head-commit) (since v4.35.0)
     * [Get a commit](https://docs.github.com/en/rest/commits/commits#get-a-commit) (since v4.17)
   * Contents
     * [Get a repository README](https://docs.github.com/en/rest/repos/contents#get-a-repository-readme) (since v4.35.0)
     * [Get repository content](https://docs.github.com/en/rest/repos/contents#get-repository-content) (since v4.3; the raw file with `Accept: application/vnd.github.v3.raw`, also with `application/vnd.github.raw` since v4.49.0)
     * [Create or update file contents](https://docs.github.com/en/rest/repos/contents#create-or-update-file-contents) (since v4.31)
   * Reference
     * List all references: `GET /repos/{owner}/{repo}/git/refs` (since v4.37.0)
     * [Get a reference](https://docs.github.com/en/rest/git/refs#get-a-reference) (since v4.3)
     * [Create a reference](https://docs.github.com/en/rest/git/refs#create-a-reference) (since v4.35.0)
     * [Update a reference](https://docs.github.com/en/rest/git/refs#update-a-reference) (since v4.35.0)
     * [Delete a reference](https://docs.github.com/en/rest/git/refs#delete-a-reference) (since v4.35.0)
   * Collaborators
     * [List repository collaborators](https://docs.github.com/en/rest/collaborators/collaborators#list-repository-collaborators) (since v4.3)
     * [Check if a user is a repository collaborator](https://docs.github.com/en/rest/collaborators/collaborators#check-if-a-user-is-a-repository-collaborator) (since v4.35.0)
     * [Add user as a collaborator](https://docs.github.com/en/rest/collaborators/collaborators#add-a-repository-collaborator) (since v4.30)
     * [Remove user as a collaborator](https://docs.github.com/en/rest/collaborators/collaborators#remove-a-repository-collaborator) (since v4.30)
     * [Get repository permissions for a user](https://docs.github.com/en/rest/collaborators/collaborators#get-repository-permissions-for-a-user) (since v4.35.0)
   * Webhooks
     * [List repository webhooks](https://docs.github.com/en/rest/repos/webhooks#list-repository-webhooks) (since v4.35.0)
     * [Create a repository webhook](https://docs.github.com/en/rest/repos/webhooks#create-a-repository-webhook) (since v4.35.0)
     * [Get a repository webhook](https://docs.github.com/en/rest/repos/webhooks#get-a-repository-webhook) (since v4.35.0)
     * [Update a repository webhook](https://docs.github.com/en/rest/repos/webhooks#update-a-repository-webhook) (since v4.35.0)
     * [Delete a repository webhook](https://docs.github.com/en/rest/repos/webhooks#delete-a-repository-webhook) (since v4.35.0)
 * Releases (GitBucket identifies releases by tag name and assets by `file_id`, not by numeric IDs; release and asset objects have `created_at` and `updated_at`, assets `content_type`, since v4.49.0)
   * [List releases](https://docs.github.com/en/rest/releases/releases#list-releases) (since v4.31.0)
   * [Get the latest release](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) (since v4.31.0)
   * [Get a release by tag name](https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name) (since v4.31.0)
   * [Create a release](https://docs.github.com/en/rest/releases/releases#create-a-release) (since v4.31.0)
   * [Update a release](https://docs.github.com/en/rest/releases/releases#update-a-release): `PATCH /repos/{owner}/{repo}/releases/{tag}` (since v4.31.0)
   * [Delete a release](https://docs.github.com/en/rest/releases/releases#delete-a-release): `DELETE /repos/{owner}/{repo}/releases/{tag}` (since v4.31.0)
   * [Upload a release asset](https://docs.github.com/en/rest/releases/assets#upload-a-release-asset): `POST /repos/{owner}/{repo}/releases/{tag}/assets?name={name}` on the API host, not an upload host (since v4.31.0; v4.48.0 and older can store large uploads truncated, fixed in v4.49.0)
   * [Get a release asset](https://docs.github.com/en/rest/releases/assets#get-a-release-asset): `GET /repos/{owner}/{repo}/releases/{tag}/assets/{file_id}` (since v4.31.0; the file itself with `Accept: application/octet-stream` since v4.49.0)
 * Users (user objects have `name`, the full name, since v4.49.0)
   * [Get a user](https://docs.github.com/en/rest/users/users#get-a-user)
   * [Get the authenticated user](https://docs.github.com/en/rest/users/users#get-the-authenticated-user)
   * [Get a user using their ID](https://docs.github.com/en/rest/users/users#get-a-user-using-their-id) (since v4.48.0)
   * [Update the authenticated user](https://docs.github.com/en/rest/users/users#update-the-authenticated-user) (since v4.30)
   * [Get all users](https://docs.github.com/en/rest/users/users#list-users) (since v4.30)
   * [List repositories for a user](https://docs.github.com/en/rest/repos/repos#list-repositories-for-a-user) (since v4.3)
   * [Create a new user](https://docs.github.com/en/enterprise-server@latest/rest/enterprise-admin/users#create-a-user) (since v4.30)
   * [Suspend a user](https://docs.github.com/en/enterprise-server@latest/rest/enterprise-admin/users#suspend-a-user) (since v4.30)
   * [Unsuspend a user](https://docs.github.com/en/enterprise-server@latest/rest/enterprise-admin/users#unsuspend-a-user) (since v4.30)
 * Groups
   * [List your groups](https://docs.github.com/en/rest/orgs/orgs#list-organizations-for-the-authenticated-user) (since v4.30; 404 in v4.48.0, fixed in v4.49.0)
   * [List groups for a user](https://docs.github.com/en/rest/orgs/orgs#list-organizations-for-a-user) (since v4.30)
   * [List all groups](https://docs.github.com/en/rest/orgs/orgs#list-organizations) (since v4.30)
   * [Get a group](https://docs.github.com/en/rest/orgs/orgs#get-an-organization) (since v4.3)
   * [List repositories for this group](https://docs.github.com/en/rest/repos/repos#list-organization-repositories) (since v4.3)
   * [Create a new group](https://docs.github.com/en/enterprise-server@latest/rest/enterprise-admin/orgs#create-an-organization) (since v4.31.0)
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

 * [CreateEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#create)
 * [IssuesEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#issues)
 * [IssueCommentEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#issue_comment)
 * [PullRequestReviewCommentEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request_review_comment)
 * [PullRequestEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request)
 * [PushEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#push)
 * [GollumEvent](https://docs.github.com/en/webhooks/webhook-events-and-payloads#gollum)