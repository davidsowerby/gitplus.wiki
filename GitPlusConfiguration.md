| name                  | type                     | purpose                                                                              | default                   |
|-----------------------|--------------------------|--------------------------------------------------------------------------------------|---------------------------|
| cloneExistsResponse   | CloneExistsResponse      | provides options when clone() called, and local copy already exists                  | EXCEPTION                 |
| cloneRemoteRepo       | boolean                  | if true clone remote repo to projectDir                                              | false                     |
| cloneUrl              | String                   | URL to clone from. Set automatically from remoteRepoHtmlUrl                          | null                      |
| confirmRemoteDelete   | String                   | a verification string to confirm remote repo delete, works with repoDeleteApprover   | see repoDeleteApprover    |
| createLocalRepo       | boolean                  | if true create a local repo                                                          | false                     |
| createProject         | boolean                  | true to generate a project. Requires projectCreator                                  | false                     |
| createRemoteRepo      | boolean                  | if true create a remote repo                                                         | false                     |
| fileDeleteApprover    | FileDeleteApprover       | approves / rejects calls to delete a file. A bit of protection from config errors    | null                      |
| gitRemoteFactory      | GitRemoteFactory         | creates instances of GitRemote for remoteServiceProvider                             | DefaultGitRemoteFactory   |
| issueLabels           | Map<String, String>      | labels to merge into new remote repo, used with mergeIssueLabels, createRemoteRepo   | defaultIssueLabels        |
| mergeIssueLabels      | boolean                  | if true, merge issueLabels into this repo                                            | false                     |
| projectCreator        | ProjectCreator           | creates a development project if createProject true                                  | null                      |
| projectDescription    | String                   | a project description, for remote repo                                               | empty string              |
| projectDir            | File                     | The root directory for GitLocal. Uses projectDirParent+projectName if not set        | null                      |
| projectDirParent      | File                     | the parent directory for projectDir                                                  | current dir               |
| projectHomePage       | String                   | a project home page, for remote repo                                                 | null                      |
| projectName           | String                   | name of project if createProject true. Uses remoeRepoName if not defined             | null                      |
| propertiesLoader      | BuildPropertiesLoader    | Loads build properties such as API tokens                                            | FileBuildPropertiesLoader |
| publicProject         | boolean                  | if true, remote repo is public                                                       | false                     |
| remoteRepoHtmlUrl     | String                   | htttp url for remote repo                                                            | null                      |
| remoteRepoName        | String                   | repo name for remote repo                                                            | null                      |
| remoteRepoUser        | String                   | user name for remote repo                                                            | null                      |
| remoteServiceProvider | ServiceProvider          | provider of remote repo (and issues)                                                 | GITHUB                    |
| repoDeleteApprover    | RemoteRepoDeleteApprover | approves / rejects calls to delete remote repo, used with confirmRemoteDelete        |                           |
| taggerEmail           | String                   | the user email to put on a tag when tag() called                                     | load from properties      |
| taggerName            | String                   | the user name to put on a tag when tag() called                                      | load from properties      |
| useWiki               | boolean                  | passed as part of creating remote repo. May not be supported by all remote providers | true                      |
|                       |                          |                                                                                      |                           |
|                       |                          |                                                                                      |                           |