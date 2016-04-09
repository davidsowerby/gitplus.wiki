| name                  | type                     | default                   | purpose                                                                              |
|-----------------------|--------------------------|---------------------------|--------------------------------------------------------------------------------------|
| projectDir            | File                     | null                      | The root directory for GitLocal. Uses projectDirParent+projectName if not set        |
| createLocalRepo       | boolean                  | false                     | if true create a local repo                                                          |
| createRemoteRepo      | boolean                  | false                     | if true create a remote repo                                                         |
| cloneRemoteRepo       | boolean                  | false                     | if true clone remote repo to projectDir                                              |
| projectName           | String                   | null                      | name of project if createProject true. Uses remoeRepoName if not defined             |
| createProject         | boolean                  | false                     | true to generate a project. Requires projectCreator                                  |
| projectDirParent      | File                     | current dir               | the parent directory for projectDir                                                  |
| projectCreator        | ProjectCreator           | null                      | creates a development project if createProject true                                  |
| gitRemoteFactory      | GitRemoteFactory         | DefaultGitRemoteFactory   | creates instances of GitRemote for remoteServiceProvider                             |
| projectDescription    | String                   | empty string              | a project description, for remote repo                                               |
| projectHomePage       | String                   | null                      | a project home page, for remote repo                                                 |
| publicProject         | boolean                  | false                     | if true, remote repo is public                                                       |
| confirmRemoteDelete   | String                   | see repoDeleteApprover    | a verification string to confirm remote repo delete, works with repoDeleteApprover   |
| remoteRepoHtmlUrl     | String                   | null                      | htttp url for remote repo                                                            |
| useWiki               | boolean                  | true                      | passed as part of creating remote repo. May not be supported by all remote providers |
| remoteServiceProvider | ServiceProvider          | GITHUB                    | provider of remote repo (and issues)                                                 |
| cloneUrl              | String                   | null                      | URL to clone from. Set automatically from remoteRepoHtmlUrl                          |
| propertiesLoader      | BuildPropertiesLoader    | FileBuildPropertiesLoader | Loads build properties such as API tokens                                            |
| repoDeleteApprover    | RemoteRepoDeleteApprover |                           | approves / rejects calls to delete remote repo, used with confirmRemoteDelete        |
| taggerName            | String                   | load from properties      | the user name to put on a tag when tag() called                                      |
| taggerEmail           | String                   | load from properties      | the user email to put on a tag when tag() called                                     |
| remoteRepoUser        | String                   | null                      | user name for remote repo                                                            |
| remoteRepoName        | String                   | null                      | repo name for remote repo                                                            |
| issueLabels           | Map<String, String>      | defaultIssueLabels        | labels to merge into new remote repo, used with mergeIssueLabels, createRemoteRepo   |
| mergeIssueLabels      | boolean                  | false                     | if true, merge issueLabels into this repo                                            |
| cloneExistsResponse   | CloneExistsResponse      | EXCEPTION                 | provides options when clone() called, and local copy already exists                  |
| fileDeleteApprover    | FileDeleteApprover       | null                      | approves / rejects calls to delete a file. A bit of protection from config errors    |
|                       |                          |                           |                                                                                      |
|                       |                          |                           |                                                                                      |