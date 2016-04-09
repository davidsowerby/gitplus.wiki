| name                  | type                     | purpose                                                                              | default                   |
|-----------------------|--------------------------|--------------------------------------------------------------------------------------|---------------------------|
| projectDir            | File                     | The root directory for GitLocal. Uses projectDirParent+projectName if not set        | null                      |
| createLocalRepo       | boolean                  | if true create a local repo                                                          | false                     |
| createRemoteRepo      | boolean                  | if true create a remote repo                                                         | false                     |
| cloneRemoteRepo       | boolean                  | if true clone remote repo to projectDir                                              | false                     |
| projectName           | String                   | name of project if createProject true. Uses remoeRepoName if not defined             | null                      |
| createProject         | boolean                  | true to generate a project. Requires projectCreator                                  | false                     |
| projectDirParent      | File                     | the parent directory for projectDir                                                  | current dir               |
| projectCreator        | ProjectCreator           | creates a development project if createProject true                                  | null                      |
| gitRemoteFactory      | GitRemoteFactory         | creates instances of GitRemote for remoteServiceProvider                             | DefaultGitRemoteFactory   |
| projectDescription    | String                   | a project description, for remote repo                                               | empty string              |
| projectHomePage       | String                   | a project home page, for remote repo                                                 | null                      |
| publicProject         | boolean                  | if true, remote repo is public                                                       | false                     |
| confirmRemoteDelete   | String                   | a verification string to confirm remote repo delete, works with repoDeleteApprover   | see repoDeleteApprover    |
| remoteRepoHtmlUrl     | String                   | htttp url for remote repo                                                            | null                      |
| useWiki               | boolean                  | passed as part of creating remote repo. May not be supported by all remote providers | true                      |
| remoteServiceProvider | ServiceProvider          | provider of remote repo (and issues)                                                 | GITHUB                    |
| cloneUrl              | String                   | URL to clone from. Set automatically from remoteRepoHtmlUrl                          | null                      |
| propertiesLoader      | BuildPropertiesLoader    | Loads build properties such as API tokens                                            | FileBuildPropertiesLoader |
| repoDeleteApprover    | RemoteRepoDeleteApprover | approves / rejects calls to delete remote repo, used with confirmRemoteDelete        |                           |
| taggerName            | String                   | the user name to put on a tag when tag() called                                      | load from properties      |
| taggerEmail           | String                   | the user email to put on a tag when tag() called                                     | load from properties      |
| remoteRepoUser        | String                   | user name for remote repo                                                            | null                      |
| remoteRepoName        | String                   | repo name for remote repo                                                            | null                      |
| issueLabels           | Map<String, String>      | labels to merge into new remote repo, used with mergeIssueLabels, createRemoteRepo   | defaultIssueLabels        |
| mergeIssueLabels      | boolean                  | if true, merge issueLabels into this repo                                            | false                     |
| cloneExistsResponse   | CloneExistsResponse      | provides options when clone() called, and local copy already exists                  | EXCEPTION                 |
| fileDeleteApprover    | FileDeleteApprover       | approves / rejects calls to delete a file. A bit of protection from config errors    | null                      |
|                       |                          |                                                                                      |                           |
|                       |                          |                                                                                      |                           |