
# Change Log for gitplus


# [0.30.0.0](https://github.com/davidsowerby/gitplus/tree/0.30.0.0) (2017-09-07)

## Summary

- Fix [146](https://github.com/davidsowerby/gitplus/issues/146) API keys called only when needed
- Fix [148](https://github.com/davidsowerby/gitplus/issues/148) Readme and GitHub info updated
- Fix [145](https://github.com/davidsowerby/gitplus/issues/145) Version property added to local and remote configurations
- Fix [147](https://github.com/davidsowerby/gitplus/issues/147) Dependencies updated, all now at latest.  Tests amended to reflect a change in clone behaviour


## Issues closed

### Enhancements
- [132](https://github.com/davidsowerby/gitplus/issues/132) Provide a mock GitPlus
- [141](https://github.com/davidsowerby/gitplus/issues/141) FileBuildPropertiesLoader should look for GRADLE_HOME
- [142](https://github.com/davidsowerby/gitplus/issues/142) Should be able to circumvent FileBuildPropertiesLoader
- [144](https://github.com/davidsowerby/gitplus/issues/144) config should have apikKeyLocation
- [145](https://github.com/davidsowerby/gitplus/issues/145) add a config version
- [146](https://github.com/davidsowerby/gitplus/issues/146) load api keys only when needed
- [88](https://github.com/davidsowerby/gitplus/issues/88) FileBuildPropertiesLoader should allow other file sources
 

### Tasks
- [147](https://github.com/davidsowerby/gitplus/issues/147) check dependency versions
- [148](https://github.com/davidsowerby/gitplus/issues/148) Update Readme and GitHub info
 


## Detail

Fix [146](https://github.com/davidsowerby/gitplus/issues/146) API keys called only when needed

GitPlus now manages access to API (and other properties) instead of GitRemote
GitLocal and GitRemote have a new 'parent' property pointing them back to their parent GitPlus instance
Fix [88](https://github.com/davidsowerby/gitplus/issues/88), Fix [144](https://github.com/davidsowerby/gitplus/issues/144), Fix [142](https://github.com/davidsowerby/gitplus/issues/142), Fix [141](https://github.com/davidsowerby/gitplus/issues/141) GitPlus now has a GitPlusConfiguration and some methods to support loading properties from different sources, and different loader implementations if required

Also:

Fix [132](https://github.com/davidsowerby/gitplus/issues/132) several mock functions provided in the 'test' package


---

Fix [148](https://github.com/davidsowerby/gitplus/issues/148) Readme and GitHub info updated


---

Fix [145](https://github.com/davidsowerby/gitplus/issues/145) Version property added to local and remote configurations


---

Fix [147](https://github.com/davidsowerby/gitplus/issues/147) Dependencies updated, all now at latest.  Tests amended to reflect a change in clone behaviour

Tests which previously passed (even when run on earlier versions) were failing becuase of a change in behaviour.  Previously, a clone would result in having the default branch checked out, but it seems now that it is the 'master' branch which is checked out, even if, say, 'develop' is the default.  The puzzle is how or when this changed


---
---

# [0.29.3.0.222ca19](https://github.com/davidsowerby/gitplus/tree/0.29.3.0.222ca19) (2017-07-24)

## Summary

- Fix [139](https://github.com/davidsowerby/gitplus/issues/139) AssertionError caught when issue number or repo is incorrect, and GitRemoteException thrown


## Issues closed

### Fixes
- [139](https://github.com/davidsowerby/gitplus/issues/139) GitHubRemote.getIssue() with incorrect repo or issue number throws AssertionError
 


## Detail

Fix [139](https://github.com/davidsowerby/gitplus/issues/139) AssertionError caught when issue number or repo is incorrect, and GitRemoteException thrown


---
---

# [0.29.2.1.d3355a7](https://github.com/davidsowerby/gitplus/tree/0.29.2.1.d3355a7) (2017-07-24)

## Summary

- kaytee-plugin to 0.15.2.0
- Fix [138](https://github.com/davidsowerby/gitplus/issues/138) Updated jcabi-github to 0.32 and Kotlin to 1.1.3-2
- Updated Kotlin to 1.1.3


## Issues closed

### Tasks
- [138](https://github.com/davidsowerby/gitplus/issues/138) com.jcabi:jcabi-github 0.32
 


## Detail

kaytee-plugin to 0.15.2.0


---

Fix [138](https://github.com/davidsowerby/gitplus/issues/138) Updated jcabi-github to 0.32 and Kotlin to 1.1.3-2


---

Updated Kotlin to 1.1.3


---
---

# [0.29.0.0.c862b83](https://github.com/davidsowerby/gitplus/tree/0.29.0.0.c862b83) (2017-06-26)

## Summary

- Fix [138](https://github.com/davidsowerby/gitplus/issues/138) Additional convenience methods added for common configurations
- Fix [137](https://github.com/davidsowerby/gitplus/issues/137) remote.verifyFromLocal() replaces local.verifyRemoteFromLocal()
- kaytee plugin to 0.12.4.0
- Fix [129](https://github.com/davidsowerby/gitplus/issues/129) and Fix [134](https://github.com/davidsowerby/gitplus/issues/134) Update JGit
- Fix [135](https://github.com/davidsowerby/gitplus/issues/135) Added pull with specific branch
- kaytee plugin to 0.12.2.0
- Fix [130](https://github.com/davidsowerby/gitplus/issues/130) 'latestCommit' renamed 'headCommit'.  Logic in GitLocal.headCommit simplified


## Issues closed

### Quality
- [130](https://github.com/davidsowerby/gitplus/issues/130) 'latestCommit' should be 'headCommit' - all variations
 

### Enhancements
- [135](https://github.com/davidsowerby/gitplus/issues/135) Add pull with specific branch
- [137](https://github.com/davidsowerby/gitplus/issues/137) GitPlus.local.verifyRemoteFromLocal should be GitPlus.remote.verifyFromLocal
 

### Tasks
- [129](https://github.com/davidsowerby/gitplus/issues/129) org.eclipse.jgit:org.eclipse.jgit 4.7.1.201706071930-r
- [134](https://github.com/davidsowerby/gitplus/issues/134) org.eclipse.jgit:org.eclipse.jgit 4.8.0.201706111038-r
- [138](https://github.com/davidsowerby/gitplus/issues/138) com.jcabi:jcabi-github 0.32
 


## Detail

Fix [138](https://github.com/davidsowerby/gitplus/issues/138) Additional convenience methods added for common configurations

kaytee plugin to 0.12.8.0


---

Fix [137](https://github.com/davidsowerby/gitplus/issues/137) remote.verifyFromLocal() replaces local.verifyRemoteFromLocal()

kaytee plugin to 0.12.7.0


---

kaytee plugin to 0.12.4.0


---

Fix [129](https://github.com/davidsowerby/gitplus/issues/129) and Fix [134](https://github.com/davidsowerby/gitplus/issues/134) Update JGit


---

Fix [135](https://github.com/davidsowerby/gitplus/issues/135) Added pull with specific branch


---

kaytee plugin to 0.12.2.0


---

Fix [130](https://github.com/davidsowerby/gitplus/issues/130) 'latestCommit' renamed 'headCommit'.  Logic in GitLocal.headCommit simplified


---
---

# [0.27.2.0.f5f8f0e](https://github.com/davidsowerby/gitplus/tree/0.27.2.0.f5f8f0e) (2017-06-12)

## Summary

- Update kaytee-plugin to 0.11.3.0


## Issues closed
   None

## Detail

Update kaytee-plugin to 0.11.3.0


---
---

# [0.27.1.0.79b9406](https://github.com/davidsowerby/gitplus/tree/0.27.1.0.79b9406) (2017-06-12)

## Summary

- Bintray user defined
- Disabled merge to master - failed for no obvious reason, manual merge succeeded


## Issues closed
   None

## Detail

Bintray user defined


---

Disabled merge to master - failed for no obvious reason, manual merge succeeded


---
---

# [0.27.1.0.cbe99aa](https://github.com/davidsowerby/gitplus/tree/0.27.1.0.cbe99aa) (2017-06-12)

## Summary

- Updated kaytee-plugin.  Prepared for KayTee build, switched to new version numbering scheme
- Fix [123](https://github.com/davidsowerby/gitplus/issues/123) validate() in GitLocalConfiguration and GitRemoteConfiguration take configuration object as parameter


## Issues closed

### Enhancements
- [123](https://github.com/davidsowerby/gitplus/issues/123) Configuration.validate() should use configuration as parameter
 


## Detail

Updated kaytee-plugin.  Prepared for KayTee build, switched to new version numbering scheme


---

Fix [123](https://github.com/davidsowerby/gitplus/issues/123) validate() in GitLocalConfiguration and GitRemoteConfiguration take configuration object as parameter

Also updated KayTee plugin


---
---

# [0.26.3.88](https://github.com/davidsowerby/gitplus/tree/0.26.3.88) (2017-05-25)

## Summary

- Expanded exception message for Git repo not initialised


## Issues closed
   None

## Detail

Expanded exception message for Git repo not initialised


---
---

# [0.26.2.87](https://github.com/davidsowerby/gitplus/tree/0.26.2.87) (2017-05-24)

## Summary

- GitInitChecker re-evaluates if local 'initDone' property is false
- Additional debug logging, update simplycd-lifecycle and its configuration


## Issues closed
   None

## Detail

GitInitChecker re-evaluates if local 'initDone' property is false


---

Additional debug logging, update simplycd-lifecycle and its configuration


---
---

# [0.26.0.85](https://github.com/davidsowerby/gitplus/tree/0.26.0.85) (2017-05-21)

## Summary

- Also fixed compiler warning in GitLocal
- Fix [125](https://github.com/davidsowerby/gitplus/issues/125) GitLocal.mergeBranch() added


## Issues closed

### Enhancements
- [125](https://github.com/davidsowerby/gitplus/issues/125) Add merge to GitLocal
 


## Detail

Also fixed compiler warning in GitLocal

GitRemoteUrlMapper refers back to remoteConfiguration instead of remote, eases external use

Also fixed compiler warning in GitLocal


---

Fix [125](https://github.com/davidsowerby/gitplus/issues/125) GitLocal.mergeBranch() added


---
---

# [0.25.0.84](https://github.com/davidsowerby/gitplus/tree/0.25.0.84) (2017-05-19)

## Summary

- Fix [124](https://github.com/davidsowerby/gitplus/issues/124) Url for wikiLocal clone corrected
- Moved point of config debug output, it was mis-leading before preparation complete


## Issues closed

### Fixes
- [124](https://github.com/davidsowerby/gitplus/issues/124) wiki is cloned from GitLocal url
 


## Detail

Fix [124](https://github.com/davidsowerby/gitplus/issues/124) Url for wikiLocal clone corrected


---

Moved point of config debug output, it was mis-leading before preparation complete


---
---

# [0.24.6.81](https://github.com/davidsowerby/gitplus/tree/0.24.6.81) (2017-05-17)

## Summary

- Additional debug logging, including configuration at time of GitPlus.execute()


## Issues closed
   None

## Detail

Additional debug logging, including configuration at time of GitPlus.execute()


---
---

# [0.24.5.80](https://github.com/davidsowerby/gitplus/tree/0.24.5.80) (2017-05-16)

## Summary

- Reversed earlier change and made local and remote configuration properties read only to avoid breaking Kotlin delegation
- configuration for GitRemote, GitLocal and WikiLocal all made var
- Fix [119](https://github.com/davidsowerby/gitplus/issues/119) Updated to com.jcabi:jcabi-github:0.31
- Fix [121](https://github.com/davidsowerby/gitplus/issues/121) Objects in local and remote configuration annotated @JsonIgnore
- Fix [120](https://github.com/davidsowerby/gitplus/issues/120) Default value of 'develop' in GitBranch constructor


## Issues closed

### Quality
- [118](https://github.com/davidsowerby/gitplus/issues/118) No output to console during integration tests
- [122](https://github.com/davidsowerby/gitplus/issues/122) Compile warnings in WikiLocal
 

### Enhancements
- [120](https://github.com/davidsowerby/gitplus/issues/120) Parameterless constructor for GitBranch
- [121](https://github.com/davidsowerby/gitplus/issues/121) Make configuration Jackson friendly (GitLocal, WikiLocal and GitRemote)
 

### Tasks
- [119](https://github.com/davidsowerby/gitplus/issues/119) com.jcabi:jcabi-github 0.31 has just been released
 


## Detail

Reversed earlier change and made local and remote configuration properties read only to avoid breaking Kotlin delegation

Also fix [122](https://github.com/davidsowerby/gitplus/issues/122) removing duplicated delegation


---

configuration for GitRemote, GitLocal and WikiLocal all made var


---

Fix [119](https://github.com/davidsowerby/gitplus/issues/119) Updated to com.jcabi:jcabi-github:0.31


---

Fix [121](https://github.com/davidsowerby/gitplus/issues/121) Objects in local and remote configuration annotated @JsonIgnore


---

Fix [120](https://github.com/davidsowerby/gitplus/issues/120) Default value of 'develop' in GitBranch constructor

Also Fix [118](https://github.com/davidsowerby/gitplus/issues/118) Logging to console during tests


---
---

# [0.24.0.75](https://github.com/davidsowerby/gitplus/tree/0.24.0.75) (2017-05-08)

## Summary

- GitLocal adds checkoutCommit with branch, pushTag() and pushAllTags().  GitSHA has additional short() method
- Update Kotlin version
- Fix [115](https://github.com/davidsowerby/gitplus/issues/115) Update jcabi-github
- Fix [117](https://github.com/davidsowerby/gitplus/issues/117) Update JGit
- short() added to GitSHA


## Issues closed

### Tasks
- [114](https://github.com/davidsowerby/gitplus/issues/114) org.eclipse.jgit:org.eclipse.jgit 4.6.1.201703071140-r 
- [115](https://github.com/davidsowerby/gitplus/issues/115) com.jcabi:jcabi-github 0.30
- [116](https://github.com/davidsowerby/gitplus/issues/116) org.eclipse.jgit:org.eclipse.jgit 4.5.1.201703201650-r
- [117](https://github.com/davidsowerby/gitplus/issues/117) org.eclipse.jgit:org.eclipse.jgit 4.7.0.201704051617-r
 


## Detail

GitLocal adds checkoutCommit with branch, pushTag() and pushAllTags().  GitSHA has additional short() method


---

Update Kotlin version


---

Fix [115](https://github.com/davidsowerby/gitplus/issues/115) Update jcabi-github

Close issues for earlier versions: Fix [113](https://github.com/davidsowerby/gitplus/issues/113)


---

Fix [117](https://github.com/davidsowerby/gitplus/issues/117) Update JGit

Close issues for earlier versions: Fix [116](https://github.com/davidsowerby/gitplus/issues/116), Fix [114](https://github.com/davidsowerby/gitplus/issues/114)


---

short() added to GitSHA


---
---

# [0.19.2.70](https://github.com/davidsowerby/gitplus/tree/0.19.2.70) (2016-12-30)

## Summary

- Fix [112](https://github.com/davidsowerby/gitplus/issues/112) Uses simplycd-lifecylce for build


## Issues closed

### Tasks
- [112](https://github.com/davidsowerby/gitplus/issues/112) Use simplycd-lifecycle for build
 


## Detail

Fix [112](https://github.com/davidsowerby/gitplus/issues/112) Uses simplycd-lifecylce for build

Gradle updated to v3.2.1


---
---

# [0.19.1.69](https://github.com/davidsowerby/gitplus/tree/0.19.1.69) (2016-12-30)

## Summary

- Fix [111](https://github.com/davidsowerby/gitplus/issues/111) Update Kotlin
- Fix [108](https://github.com/davidsowerby/gitplus/issues/108) Update JGit
- Fix [110](https://github.com/davidsowerby/gitplus/issues/110) Introduced check for Git repo init state


## Issues closed

### Fixes
- [110](https://github.com/davidsowerby/gitplus/issues/110) GitLocal.add gives misleading error when not initialised
 

### Tasks
- [108](https://github.com/davidsowerby/gitplus/issues/108) org.eclipse.jgit:org.eclipse.jgit 4.6.0.201612231935-r released
- [111](https://github.com/davidsowerby/gitplus/issues/111) Update kotlin to 1.0.6
 


## Detail

Fix [111](https://github.com/davidsowerby/gitplus/issues/111) Update Kotlin


---

Fix [108](https://github.com/davidsowerby/gitplus/issues/108) Update JGit


---

Fix [110](https://github.com/davidsowerby/gitplus/issues/110) Introduced check for Git repo init state

Tests improved to verify exception messages correct


---
---

# [0.19.0.68](https://github.com/davidsowerby/gitplus/tree/0.19.0.68) (2016-12-27)

## Summary

- Fix [109](https://github.com/davidsowerby/gitplus/issues/109) tag() sets both name and body


## Issues closed

### Fixes
- [109](https://github.com/davidsowerby/gitplus/issues/109) GitLocal.tag() should have second param for tag body
 


## Detail

Fix [109](https://github.com/davidsowerby/gitplus/issues/109) tag() sets both name and body


---
---

# [0.18.4.67](https://github.com/davidsowerby/gitplus/tree/0.18.4.67) (2016-12-24)

## Summary

- Fix [107](https://github.com/davidsowerby/gitplus/issues/107) WikiLocal does not set remote.repoName


## Issues closed

### Fixes
- [107](https://github.com/davidsowerby/gitplus/issues/107) When wiki active, remote.repoName overwritten with wiki name
 


## Detail

Fix [107](https://github.com/davidsowerby/gitplus/issues/107) WikiLocal does not set remote.repoName


---
---

# [0.18.3.66](https://github.com/davidsowerby/gitplus/tree/0.18.3.66) (2016-12-22)

## Summary

- Fix [106](https://github.com/davidsowerby/gitplus/issues/106) Allow GitLocal.close() even if not initialised


## Issues closed

### Fixes
- [106](https://github.com/davidsowerby/gitplus/issues/106) lateinit property git has not been initialized when GitPlus is closed
 


## Detail

Fix [106](https://github.com/davidsowerby/gitplus/issues/106) Allow GitLocal.close() even if not initialised


---
---

# [0.18.2.65](https://github.com/davidsowerby/gitplus/tree/0.18.2.65) (2016-12-22)

## Summary

- Fix [105](https://github.com/davidsowerby/gitplus/issues/105) Active state added to GitRemoteConfiguration.copy()


## Issues closed

### Fixes
- [105](https://github.com/davidsowerby/gitplus/issues/105) active state is missing from GitRemoteConfiguration.copy()
 


## Detail

Fix [105](https://github.com/davidsowerby/gitplus/issues/105) Active state added to GitRemoteConfiguration.copy()

There is no equivalent method in GitLocalConfiguration


---
---

# [0.18.1.64](https://github.com/davidsowerby/gitplus/tree/0.18.1.64) (2016-12-22)

## Summary

- Fix [104](https://github.com/davidsowerby/gitplus/issues/104) Configuration validation inhibited when not active


## Issues closed

### Fixes
- [104](https://github.com/davidsowerby/gitplus/issues/104) Disable configuration validation for non-active elements
 

### Enhancements
- [94](https://github.com/davidsowerby/gitplus/issues/94) Reduce config required for basic use
 


## Detail

Fix [104](https://github.com/davidsowerby/gitplus/issues/104) Configuration validation inhibited when not active

 This also solves simplifies basic use. Fix [94](https://github.com/davidsowerby/gitplus/issues/94)


---
---

# [0.18.0.63](https://github.com/davidsowerby/gitplus/tree/0.18.0.63) (2016-12-22)

## Summary

- Fix [102](https://github.com/davidsowerby/gitplus/issues/102) Use of resources clarified


## Issues closed

### Quality
- [102](https://github.com/davidsowerby/gitplus/issues/102) Construction of DefaultGitLocal requires resources?
- [103](https://github.com/davidsowerby/gitplus/issues/103) Should be no need to call GitLocal.prepare() externally
 


## Detail

Fix [102](https://github.com/davidsowerby/gitplus/issues/102) Use of resources clarified

Documentation updated to illustrate construction with try-resources block

Also improved documentation regarding use of GitLocal.prepare().  Fix [103](https://github.com/davidsowerby/gitplus/issues/103)
Added some tests


---
---

# [0.18.0.62](https://github.com/davidsowerby/gitplus/tree/0.18.0.62) (2016-12-21)

## Summary

- Fix [83](https://github.com/davidsowerby/gitplus/issues/83) GitPlusFactory provides instance for non-Guice use


## Issues closed

### Enhancements
- [83](https://github.com/davidsowerby/gitplus/issues/83) Provide a factory for non-Guice users
 


## Detail

Fix [83](https://github.com/davidsowerby/gitplus/issues/83) GitPlusFactory provides instance for non-Guice use


---
---

# [0.17.0.61](https://github.com/davidsowerby/gitplus/tree/0.17.0.61) (2016-12-04)

## Summary

- Fix [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation added to mkdocs.yml


## Issues closed

### Documentation
- [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation not visible
 


## Detail

Fix [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation added to mkdocs.yml


---
---

# [0.17.0.60](https://github.com/davidsowerby/gitplus/tree/0.17.0.60) (2016-11-30)

## Summary

- Fix [98](https://github.com/davidsowerby/gitplus/issues/98) Created proper README
- Fix [93](https://github.com/davidsowerby/gitplus/issues/93) GitLocal.extractCommits() order specified
- Fix [95](https://github.com/davidsowerby/gitplus/issues/95) Licence corrected
- Fix [96](https://github.com/davidsowerby/gitplus/issues/96) Fixed typo
- Fix [97](https://github.com/davidsowerby/gitplus/issues/97) Detailed Configuration page visible on ReadTheDocs


## Issues closed

### Documentation
- [93](https://github.com/davidsowerby/gitplus/issues/93) Extract commits (GitLocal) should state order
- [95](https://github.com/davidsowerby/gitplus/issues/95) Licence.md refers to Krail
- [96](https://github.com/davidsowerby/gitplus/issues/96) Typo on Using GitPlus page
- [97](https://github.com/davidsowerby/gitplus/issues/97) detailed configuration page not showing in ReadTheDocs
- [98](https://github.com/davidsowerby/gitplus/issues/98) Proper README with reference to ReadTheDocs
 


## Detail

Fix [98](https://github.com/davidsowerby/gitplus/issues/98) Created proper README

Removed redundant index.rst


---

Fix [93](https://github.com/davidsowerby/gitplus/issues/93) GitLocal.extractCommits() order specified

Commits are returned list with the most recent commit at index 0
{{javadoc}}


---

Fix [95](https://github.com/davidsowerby/gitplus/issues/95) Licence corrected


---

Fix [96](https://github.com/davidsowerby/gitplus/issues/96) Fixed typo


---

Fix [97](https://github.com/davidsowerby/gitplus/issues/97) Detailed Configuration page visible on ReadTheDocs

Also removed 'markdown.vm', left behind from separation of `ChangeLog`


---
---

# [0.17.0.59](https://github.com/davidsowerby/gitplus/tree/0.17.0.59) (2016-11-18)

## Summary

- Fix [92](https://github.com/davidsowerby/gitplus/issues/92) extractCommitsFor(GitBranch) made public


## Issues closed

### Enhancements
- [92](https://github.com/davidsowerby/gitplus/issues/92) GitLocal extractCommits has wrong visibility
 


## Detail

Fix [92](https://github.com/davidsowerby/gitplus/issues/92) extractCommitsFor(GitBranch) made public

extractCommitsForBranch(String) renamed to extractCommitsFor(String)
Gradle updated to 1.0.5-2


---
---

# [0.16.2.58](https://github.com/davidsowerby/gitplus/tree/0.16.2.58) (2016-11-17)

## Summary

- Fix [91](https://github.com/davidsowerby/gitplus/issues/91) Default GitRemote defined by GitRemoteProvider


## Issues closed

### Enhancements
- [91](https://github.com/davidsowerby/gitplus/issues/91) Move default remote to GitRemoteProvider
 


## Detail

Fix [91](https://github.com/davidsowerby/gitplus/issues/91) Default GitRemote defined by GitRemoteProvider


---
---

# [0.16.1.57](https://github.com/davidsowerby/gitplus/tree/0.16.1.57) (2016-11-14)

## Summary

- Fix [89](https://github.com/davidsowerby/gitplus/issues/89) GitCommit secondary constructor


## Issues closed

### Quality
- [89](https://github.com/davidsowerby/gitplus/issues/89) GitCommit should be an interface
 


## Detail

Fix [89](https://github.com/davidsowerby/gitplus/issues/89) GitCommit secondary constructor

Enable construction of test instances without the challenge of using RevCommit


---
---

# [0.16.0.56](https://github.com/davidsowerby/gitplus/tree/0.16.0.56) (2016-11-11)

## Summary

- Fix [85](https://github.com/davidsowerby/gitplus/issues/85) ProjectCreator callback reinstated


## Issues closed

### Tasks
- [85](https://github.com/davidsowerby/gitplus/issues/85) reinstate callback for project creation
 


## Detail

Fix [85](https://github.com/davidsowerby/gitplus/issues/85) ProjectCreator callback reinstated

As part of the GitLocal.init() process, once Git init has been performed, ProjectCreator is invoked, and the project directory added to Git


---
---

# [0.15.3.55](https://github.com/davidsowerby/gitplus/tree/0.15.3.55) (2016-11-10)

## Summary

- Fix [87](https://github.com/davidsowerby/gitplus/issues/87) DefaultFileDeleteApprover added


## Issues closed

### Enhancements
- [87](https://github.com/davidsowerby/gitplus/issues/87) FileDeleteApprover default
 


## Detail

Fix [87](https://github.com/davidsowerby/gitplus/issues/87) DefaultFileDeleteApprover added

By default, file delete is refused


---
---

# [0.15.2.54](https://github.com/davidsowerby/gitplus/tree/0.15.2.54) (2016-11-09)

## Summary

- Fix [86](https://github.com/davidsowerby/gitplus/issues/86) Update JGit


## Issues closed

### Tasks
- [86](https://github.com/davidsowerby/gitplus/issues/86) Update JGit
 


## Detail

Fix [86](https://github.com/davidsowerby/gitplus/issues/86) Update JGit

Deprecated calls replaced


---
---

# [0.15.1.53](https://github.com/davidsowerby/gitplus/tree/0.15.1.53) (2016-11-09)

## Summary

- Fix [82](https://github.com/davidsowerby/gitplus/issues/82) Build dependencies cleaned up


## Issues closed

### Quality
- [82](https://github.com/davidsowerby/gitplus/issues/82) Check build dependencies
 


## Detail

Fix [82](https://github.com/davidsowerby/gitplus/issues/82) Build dependencies cleaned up

Removed unused entries left behind from separating GitPlus, project creation and changelog


---
---

# [0.15.1.52](https://github.com/davidsowerby/gitplus/tree/0.15.1.52) (2016-11-09)

## Summary

- Fix [81](https://github.com/davidsowerby/gitplus/issues/81) Upgrade to kotlin 1.0.5


## Issues closed

### Tasks
- [81](https://github.com/davidsowerby/gitplus/issues/81) kotlin 1.0.5
 


## Detail

Fix [81](https://github.com/davidsowerby/gitplus/issues/81) Upgrade to kotlin 1.0.5


---
---

# [0.15.0.51](https://github.com/davidsowerby/gitplus/tree/0.15.0.51) (2016-11-09)

## Summary

- Fix [58](https://github.com/davidsowerby/gitplus/issues/58) ReadTheDocs documentation fixed
- See [58](https://github.com/davidsowerby/gitplus/issues/58) ReadTheDocs


## Issues closed

### Fixes
- [58](https://github.com/davidsowerby/gitplus/issues/58) Documentation not appearing on ReadTheDocs
 

### Documentation
- [58](https://github.com/davidsowerby/gitplus/issues/58) Documentation not appearing on ReadTheDocs
 


## Detail

Fix [58](https://github.com/davidsowerby/gitplus/issues/58) ReadTheDocs documentation fixed

Suspect that failure caused by refactoring also changing the **site_name:** property in  mkdoc.yml from `GitPlus` to `DefaultGitPlus`
Updated the documentation.

{{documentation}}


---

See [58](https://github.com/davidsowerby/gitplus/issues/58) ReadTheDocs

Trying an rst index file to see if that resolves the issue


---
---

# [0.15.0.49](https://github.com/davidsowerby/gitplus/tree/0.15.0.49) (2016-11-07)

## Summary

- Fix [80](https://github.com/davidsowerby/gitplus/issues/80) Configuration assumptions


## Issues closed

### Enhancements
- [80](https://github.com/davidsowerby/gitplus/issues/80) Prepare methods to make sensible assumptions
 


## Detail

Fix [80](https://github.com/davidsowerby/gitplus/issues/80) Configuration assumptions

If either local.projectName or remote.repoName is not specified, the other is used for both properties
Validation throws exception if, after the above, local.projectName, remote.repoUser or remote.repoName as not specified


---
---

# [0.15.0.48](https://github.com/davidsowerby/gitplus/tree/0.15.0.48) (2016-11-07)

## Summary

- Fix [77](https://github.com/davidsowerby/gitplus/issues/77) API redesigned and implemented in Kotlin
- Fix [64](https://github.com/davidsowerby/gitplus/issues/64) Publishing added
- Fix [69](https://github.com/davidsowerby/gitplus/issues/69) Plugins.plugin() added
- Reverted Kotlin version to 1.0.4
- Updated Kotlin version to 1.1-M01
- Fix [67](https://github.com/davidsowerby/gitplus/issues/67) Logic for retrieving buildScript instance corrected
- Fix [70](https://github.com/davidsowerby/gitplus/issues/70) Blank line not added if buffer empty
- Fix [68](https://github.com/davidsowerby/gitplus/issues/68) task syntax corrected


## Issues closed

### Fixes
- [64](https://github.com/davidsowerby/gitplus/issues/64) GradleFile.publishing() does not do anything
- [67](https://github.com/davidsowerby/gitplus/issues/67) Buildscript instance not held
- [68](https://github.com/davidsowerby/gitplus/issues/68) GradleFileContent task syntax is incorrect
- [70](https://github.com/davidsowerby/gitplus/issues/70) GradleFileTest fails because of auto formatting
- [71](https://github.com/davidsowerby/gitplus/issues/71) GitHubRemoteIntegrationTest fails from Gradle
 

### Enhancements
- [61](https://github.com/davidsowerby/gitplus/issues/61) Use a validate() method in configuration
- [63](https://github.com/davidsowerby/gitplus/issues/63) Add test sets to Gradle file creator
- [76](https://github.com/davidsowerby/gitplus/issues/76) Enable delegation for GitPlusConfiguration
- [77](https://github.com/davidsowerby/gitplus/issues/77) Improve API
- [79](https://github.com/davidsowerby/gitplus/issues/79) Fluency lost through separate WikiLocalConfiguration
 

### Tasks
- [69](https://github.com/davidsowerby/gitplus/issues/69) Plugins entry sometimes needs an explicit version 
- [74](https://github.com/davidsowerby/gitplus/issues/74) Project creator should now call GitPlus
 

### Documentation
- [75](https://github.com/davidsowerby/gitplus/issues/75) Javadoc scrambled in GitRemote.mergeLabels()
 


## Detail

Fix [77](https://github.com/davidsowerby/gitplus/issues/77) API redesigned and implemented in Kotlin

GitPlus does not have a separate configuration object.  Local and Remote configuration accessed through GitPlis.local and GitPlus.remote
Remote or local can be ignored by setting `active` to false

Fix [79](https://github.com/davidsowerby/gitplus/issues/79) WikiLocalConfiguration no longer required.  The only property it had was `active`

Fix [76](https://github.com/davidsowerby/gitplus/issues/76) No longer required, there is no separate GitPlusConfiguration

Fix [74](https://github.com/davidsowerby/gitplus/issues/74) `ProjectCreator` code removed

Fix [76](https://github.com/davidsowerby/gitplus/issues/76) Guice has been introduced

Fix [61](https://github.com/davidsowerby/gitplus/issues/61) Validate added to `GitLocalConfiguration` and `GitRemoteConfiguration`

Fix [75](https://github.com/davidsowerby/gitplus/issues/75) Javadoc corrected

Fix [71](https://github.com/davidsowerby/gitplus/issues/71) Integration tests now green, fixed by redesign


---

Fix [64](https://github.com/davidsowerby/gitplus/issues/64) Publishing added

Also fix [63](https://github.com/davidsowerby/gitplus/issues/63), test sets added
Completely re-written in Kotlin using the Kotlin "type safe builders" approach
https://kotlinlang.org/docs/reference/type-safe-builders.html


---

Fix [69](https://github.com/davidsowerby/gitplus/issues/69) Plugins.plugin() added

Allows adding plugins with specific versions, for example:  id 'org.unbroken-dome.test-sets' version '1.2.0'


---

Reverted Kotlin version to 1.0.4

The kotlin gradle plugin has not been updated for the early release kotlin (1.1-M01)
If that becomes a problem will need to find a way of altering the plugin's depedendencies


---

Updated Kotlin version to 1.1-M01


---

Fix [67](https://github.com/davidsowerby/gitplus/issues/67) Logic for retrieving buildScript instance corrected

Was actually trying to return a Plugins instance


---

Fix [70](https://github.com/davidsowerby/gitplus/issues/70) Blank line not added if buffer empty

Prevents test failures becuase of auto-formatting removing blank lines from start of .gradle files


---

Fix [68](https://github.com/davidsowerby/gitplus/issues/68) task syntax corrected


---
---

# [0.14.1.42](https://github.com/davidsowerby/gitplus/tree/0.14.1.42) (2016-09-25)

## Summary

- Fix [62](https://github.com/davidsowerby/gitplus/issues/62) GradleFile updated


## Issues closed

### Tasks
- [62](https://github.com/davidsowerby/gitplus/issues/62) Provide Gradle file builder to use with tests
 


## Detail

Fix [62](https://github.com/davidsowerby/gitplus/issues/62) GradleFile updated

Uses Kotlin (the first attempt at Kotlin, so may not be the most effective use of the language)
Use ElementFactory to create an instance of GradleFile


---
---

# [0.13.22](https://github.com/davidsowerby/gitplus/tree/0.13.22) (2016-08-02)

## Summary

- Fix [60](https://github.com/davidsowerby/gitplus/issues/60) Checkout specific hash


## Issues closed

### Enhancements
- [60](https://github.com/davidsowerby/gitplus/issues/60) Checkout a specific hash
 


## Detail

Fix [60](https://github.com/davidsowerby/gitplus/issues/60) Checkout specific hash

Functionality added to GitLocal


---
---

# [0.12.21](https://github.com/davidsowerby/gitplus/tree/0.12.21) (2016-05-18)

## Summary

- Fix [55](https://github.com/davidsowerby/gitplus/issues/55) JavaSpockProjectCreator improved


## Issues closed

### Fixes
- [55](https://github.com/davidsowerby/gitplus/issues/55) JavaSpockProjectCreator incomplete
 


## Detail

Fix [55](https://github.com/davidsowerby/gitplus/issues/55) JavaSpockProjectCreator improved

 Gradle file is now correct.  Dummy files created to prevent Git removing empty directories


---
---

# [0.12.20](https://github.com/davidsowerby/gitplus/tree/0.12.20) (2016-04-24)

## Summary

- Correct version in build.gradle
- Fix [50](https://github.com/davidsowerby/gitplus/issues/50) GitPlus latestRemoteDevelopCommit added


## Issues closed

### Enhancements
- [50](https://github.com/davidsowerby/gitplus/issues/50) Latest remote develop branch commit
 


## Detail

Correct version in build.gradle


---

Fix [50](https://github.com/davidsowerby/gitplus/issues/50) GitPlus latestRemoteDevelopCommit added


---
---

# [0.11.19](https://github.com/davidsowerby/gitplus/tree/0.11.19) (2016-04-24)

## Summary

- Corrected version in build.gradle


## Issues closed
   None

## Detail

Corrected version in build.gradle


---
---

# [0.11.18](https://github.com/davidsowerby/gitplus/tree/0.11.18) (2016-04-24)

## Summary

- Fix [44](https://github.com/davidsowerby/gitplus/issues/44) JavaSpockProjectCreator added


## Issues closed

### Enhancements
- [44](https://github.com/davidsowerby/gitplus/issues/44) Provide ProjectCreator for Java / Spock
 


## Detail

Fix [44](https://github.com/davidsowerby/gitplus/issues/44) JavaSpockProjectCreator added

ProjectCreator implementation for Java code and Spock testing


---
---

# [0.10.17](https://github.com/davidsowerby/gitplus/tree/0.10.17) (2016-04-21)

## Summary

- Fix [48](https://github.com/davidsowerby/gitplus/issues/48) ChangeLog construction and execution simplified
- See [47](https://github.com/davidsowerby/gitplus/issues/47) Documentation copied


## Issues closed

### Quality
- [48](https://github.com/davidsowerby/gitplus/issues/48) ChangeLog construction clumsy
 


## Detail

Fix [48](https://github.com/davidsowerby/gitplus/issues/48) ChangeLog construction and execution simplified

ChangeLog is now an inherent part of GitPlus, with a set of `generateChangeLog()` methods to invoke it.  Configuration can be provided through `GitPlusConfiguration` or via some of the  `generateChangeLog()` methods


---

See [47](https://github.com/davidsowerby/gitplus/issues/47) Documentation copied

Markdown files copied in to docs folder from the wiki, 'readthedocs' set up
Wiki docs will need to be deleted manually


---
---

# [0.9.16](https://github.com/davidsowerby/gitplus/tree/0.9.16) (2016-04-19)

## Summary

- Fix [46](https://github.com/davidsowerby/gitplus/issues/46) GitPlus parameterless constructor
- Fix [45](https://github.com/davidsowerby/gitplus/issues/45) Updated to groovy 2.4.4
- Fix [43](https://github.com/davidsowerby/gitplus/issues/43) Refactored and build updated


## Issues closed

### Tasks
- [43](https://github.com/davidsowerby/gitplus/issues/43) Refactor to uk.q3c.build
- [45](https://github.com/davidsowerby/gitplus/issues/45) Update to groovy 2.4.4
- [46](https://github.com/davidsowerby/gitplus/issues/46) Provide parameterless constructor
 


## Detail

Fix [46](https://github.com/davidsowerby/gitplus/issues/46) GitPlus parameterless constructor

Fixed a problem in .gitignore which makes 0.9.14 and 0.9.15 invalid - 'build' in .gitignore was excluding the entire 'build' package, as it was missing the leading '/' - This causes a lot of files to be added, as they had previously been deleted by refactoring but not replaced.

GitPlus construction changed, now has only parameterless constructor, with GitLocalProvider passed in as part of configuration (DefaultGitLocalProvider as default).
GitPlusConfiguration is created when getConfiguration() is called.
Validate method in GitPlusConfiguration has been removed, and its functionality spread across the various getters so checks are carried out only when that part of the configuration is used.


---

Fix [45](https://github.com/davidsowerby/gitplus/issues/45) Updated to groovy 2.4.4


---

Fix [43](https://github.com/davidsowerby/gitplus/issues/43) Refactored and build updated

Refactored to uk.q3c.build
 Cleaned up gradle.build to remove unused dependencies, and set up publishing


---
---

# [0.9.13](https://github.com/davidsowerby/gitplus/tree/0.9.13) (2016-04-10)

## Summary

- Fix [40](https://github.com/davidsowerby/gitplus/issues/40) Push change log to remote wiki


## Issues closed

### Enhancements
- [40](https://github.com/davidsowerby/gitplus/issues/40) Automatically push changelog to wiki
 


## Detail

Fix [40](https://github.com/davidsowerby/gitplus/issues/40) Push change log to remote wiki

If change log is output to wiki, it is automatically pushed to remote.  This does mean that any other local changes will be committed and pushed as well


---
---

# [0.9.12](https://github.com/davidsowerby/gitplus/tree/0.9.12) (2016-04-10)

## Summary

- Fix [39](https://github.com/davidsowerby/gitplus/issues/39) toVersion not set
- Fix [37](https://github.com/davidsowerby/gitplus/issues/37) useTypoMap changed name
- Fix [38](https://github.com/davidsowerby/gitplus/issues/38) Version tag limitation noted
- Fix [36](https://github.com/davidsowerby/gitplus/issues/36) README updated
- Fix [35](https://github.com/davidsowerby/gitplus/issues/35) DEFAULT_TEMPLATE moved


## Issues closed

### Fixes
- [39](https://github.com/davidsowerby/gitplus/issues/39) NPE when ChangeLogConfiguration.toVersion not set
 

### Quality
- [35](https://github.com/davidsowerby/gitplus/issues/35) ChangeLog.DEFAULT_TEMPLATE
- [37](https://github.com/davidsowerby/gitplus/issues/37) UseTypoMap
 

### Documentation
- [36](https://github.com/davidsowerby/gitplus/issues/36) Update README
- [38](https://github.com/davidsowerby/gitplus/issues/38) Note VersionTag limitation
 


## Detail

Fix [39](https://github.com/davidsowerby/gitplus/issues/39) toVersion not set

isToVersion(version) modified to not fail when toVersion not set, and also to check for null parameter
Same done for isFromVersion(version)


---

Fix [37](https://github.com/davidsowerby/gitplus/issues/37) useTypoMap changed name

Now correctTypos


---

Fix [38](https://github.com/davidsowerby/gitplus/issues/38) Version tag limitation noted


---

Fix [36](https://github.com/davidsowerby/gitplus/issues/36) README updated


---

Fix [35](https://github.com/davidsowerby/gitplus/issues/35) DEFAULT_TEMPLATE moved

From ChangeLog to ChangeLogConfiguration


---
---

# [0.9.11](https://github.com/davidsowerby/gitplus/tree/0.9.11) (2016-04-09)

## Summary

- Fix [32](https://github.com/davidsowerby/gitplus/issues/32) Clone options added


## Issues closed

### Enhancements
- [32](https://github.com/davidsowerby/gitplus/issues/32) Clone or pull
 


## Detail

Fix [32](https://github.com/davidsowerby/gitplus/issues/32) Clone options added

CloneExistsResponse determines whether an existing clone should be deleted, a Git Pull executed, or an exception thrown - in GitPlusConfiguration
A FileDeleteApprover is added to reduce risk of accidental forced delete of something that shouldn't be deleted - in GitPlusConfiguration


---
---

# [0.8.10](https://github.com/davidsowerby/gitplus/tree/0.8.10) (2016-04-09)

## Summary

- Fix [31](https://github.com/davidsowerby/gitplus/issues/31) GitRemote mergeLabels added
- Fix [30](https://github.com/davidsowerby/gitplus/issues/30) Switched GitHub implementation to jcabi


## Issues closed

### Enhancements
- [30](https://github.com/davidsowerby/gitplus/issues/30) Switch to jcabi GitHub 
 

### Tasks
- [31](https://github.com/davidsowerby/gitplus/issues/31) Labels defined as part of the createRepo process
 


## Detail

Fix [31](https://github.com/davidsowerby/gitplus/issues/31) GitRemote mergeLabels added

GitPlusConfiguration includes definition of a set of required labels, and an option whether or not to merge them into existing labels as part of createRepo


---

Fix [30](https://github.com/davidsowerby/gitplus/issues/30) Switched GitHub implementation to jcabi


---
---

# [0.8.9](https://github.com/davidsowerby/gitplus/tree/0.8.9) (2016-04-05)

## Summary

- Fix [13](https://github.com/davidsowerby/gitplus/issues/13) Tagger details from properties loader


## Issues closed

### Tasks
- [13](https://github.com/davidsowerby/gitplus/issues/13) remove hard coded person ident from GitLocal.tag()
 


## Detail

Fix [13](https://github.com/davidsowerby/gitplus/issues/13) Tagger details from properties loader

Unless specified directly, tagger name and email are loaded via BuildPropertiesLoader


---
---

# [0.7.8](https://github.com/davidsowerby/gitplus/tree/0.7.8) (2016-04-05)

## Summary

- Fix [26](https://github.com/davidsowerby/gitplus/issues/26) Issue can have multiple labels


## Issues closed

### Enhancements
- [26](https://github.com/davidsowerby/gitplus/issues/26) Create issue should allow multiple labels
 


## Detail

Fix [26](https://github.com/davidsowerby/gitplus/issues/26) Issue can have multiple labels

Varargs 'labels' param in createIssue


---
---
