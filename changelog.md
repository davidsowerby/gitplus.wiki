
# Change Log for gitPlus


# [0.27.1.0.cbe99aa](https://github.com/davidsowerby/gitPlus/tree/0.27.1.0.cbe99aa) (2017-06-12)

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

# [0.26.3.88](https://github.com/davidsowerby/gitPlus/tree/0.26.3.88) (2017-05-25)

## Summary

- Expanded exception message for Git repo not initialised


## Issues closed
   None

## Detail

Expanded exception message for Git repo not initialised


---
---

# [0.26.2.87](https://github.com/davidsowerby/gitPlus/tree/0.26.2.87) (2017-05-24)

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

# [0.26.0.85](https://github.com/davidsowerby/gitPlus/tree/0.26.0.85) (2017-05-21)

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

# [0.25.0.84](https://github.com/davidsowerby/gitPlus/tree/0.25.0.84) (2017-05-19)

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

# [0.24.6.81](https://github.com/davidsowerby/gitPlus/tree/0.24.6.81) (2017-05-17)

## Summary

- Additional debug logging, including configuration at time of GitPlus.execute()


## Issues closed
   None

## Detail

Additional debug logging, including configuration at time of GitPlus.execute()


---
---

# [0.24.5.80](https://github.com/davidsowerby/gitPlus/tree/0.24.5.80) (2017-05-16)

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

# [0.24.0.75](https://github.com/davidsowerby/gitPlus/tree/0.24.0.75) (2017-05-08)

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

# [0.19.2.70](https://github.com/davidsowerby/gitPlus/tree/0.19.2.70) (2016-12-30)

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

# [0.19.1.69](https://github.com/davidsowerby/gitPlus/tree/0.19.1.69) (2016-12-30)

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

# [0.19.0.68](https://github.com/davidsowerby/gitPlus/tree/0.19.0.68) (2016-12-27)

## Summary

- Fix [109](https://github.com/davidsowerby/gitplus/issues/109) tag() sets both name and body


## Issues closed

### Fixes
- [109](https://github.com/davidsowerby/gitplus/issues/109) GitLocal.tag() should have second param for tag body
 


## Detail

Fix [109](https://github.com/davidsowerby/gitplus/issues/109) tag() sets both name and body


---
---

# [0.18.4.67](https://github.com/davidsowerby/gitPlus/tree/0.18.4.67) (2016-12-24)

## Summary

- Fix [107](https://github.com/davidsowerby/gitplus/issues/107) WikiLocal does not set remote.repoName


## Issues closed

### Fixes
- [107](https://github.com/davidsowerby/gitplus/issues/107) When wiki active, remote.repoName overwritten with wiki name
 


## Detail

Fix [107](https://github.com/davidsowerby/gitplus/issues/107) WikiLocal does not set remote.repoName


---
---

# [0.18.3.66](https://github.com/davidsowerby/gitPlus/tree/0.18.3.66) (2016-12-22)

## Summary

- Fix [106](https://github.com/davidsowerby/gitplus/issues/106) Allow GitLocal.close() even if not initialised


## Issues closed

### Fixes
- [106](https://github.com/davidsowerby/gitplus/issues/106) lateinit property git has not been initialized when GitPlus is closed
 


## Detail

Fix [106](https://github.com/davidsowerby/gitplus/issues/106) Allow GitLocal.close() even if not initialised


---
---

# [0.18.2.65](https://github.com/davidsowerby/gitPlus/tree/0.18.2.65) (2016-12-22)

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

# [0.18.1.64](https://github.com/davidsowerby/gitPlus/tree/0.18.1.64) (2016-12-22)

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

# [0.18.0.63](https://github.com/davidsowerby/gitPlus/tree/0.18.0.63) (2016-12-22)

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

# [0.18.0.62](https://github.com/davidsowerby/gitPlus/tree/0.18.0.62) (2016-12-21)

## Summary

- Fix [83](https://github.com/davidsowerby/gitplus/issues/83) GitPlusFactory provides instance for non-Guice use


## Issues closed

### Enhancements
- [83](https://github.com/davidsowerby/gitplus/issues/83) Provide a factory for non-Guice users
 


## Detail

Fix [83](https://github.com/davidsowerby/gitplus/issues/83) GitPlusFactory provides instance for non-Guice use


---
---

# [0.17.0.61](https://github.com/davidsowerby/gitPlus/tree/0.17.0.61) (2016-12-04)

## Summary

- Fix [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation added to mkdocs.yml


## Issues closed

### Documentation
- [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation not visible
 


## Detail

Fix [101](https://github.com/davidsowerby/gitplus/issues/101) Properties file documentation added to mkdocs.yml


---
---

# [0.17.0.60](https://github.com/davidsowerby/gitPlus/tree/0.17.0.60) (2016-11-30)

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

# [0.17.0.59](https://github.com/davidsowerby/gitPlus/tree/0.17.0.59) (2016-11-18)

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

# [0.16.2.58](https://github.com/davidsowerby/gitPlus/tree/0.16.2.58) (2016-11-17)

## Summary

- Fix [91](https://github.com/davidsowerby/gitplus/issues/91) Default GitRemote defined by GitRemoteProvider


## Issues closed

### Enhancements
- [91](https://github.com/davidsowerby/gitplus/issues/91) Move default remote to GitRemoteProvider
 


## Detail

Fix [91](https://github.com/davidsowerby/gitplus/issues/91) Default GitRemote defined by GitRemoteProvider


---
---

# [0.16.1.57](https://github.com/davidsowerby/gitPlus/tree/0.16.1.57) (2016-11-14)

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

# [0.16.0.56](https://github.com/davidsowerby/gitPlus/tree/0.16.0.56) (2016-11-11)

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

# [0.15.3.55](https://github.com/davidsowerby/gitPlus/tree/0.15.3.55) (2016-11-10)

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

# [0.15.2.54](https://github.com/davidsowerby/gitPlus/tree/0.15.2.54) (2016-11-09)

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

# [0.15.1.53](https://github.com/davidsowerby/gitPlus/tree/0.15.1.53) (2016-11-09)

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

# [0.15.1.52](https://github.com/davidsowerby/gitPlus/tree/0.15.1.52) (2016-11-09)

## Summary

- Fix [81](https://github.com/davidsowerby/gitplus/issues/81) Upgrade to kotlin 1.0.5


## Issues closed

### Tasks
- [81](https://github.com/davidsowerby/gitplus/issues/81) kotlin 1.0.5
 


## Detail

Fix [81](https://github.com/davidsowerby/gitplus/issues/81) Upgrade to kotlin 1.0.5


---
---

# [0.15.0.51](https://github.com/davidsowerby/gitPlus/tree/0.15.0.51) (2016-11-09)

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

# [0.15.0.49](https://github.com/davidsowerby/gitPlus/tree/0.15.0.49) (2016-11-07)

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

# [0.15.0.48](https://github.com/davidsowerby/gitPlus/tree/0.15.0.48) (2016-11-07)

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

# [0.14.1.42](https://github.com/davidsowerby/gitPlus/tree/0.14.1.42) (2016-09-25)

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

# [0.13.22](https://github.com/davidsowerby/gitPlus/tree/0.13.22) (2016-08-02)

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

# [0.12.21](https://github.com/davidsowerby/gitPlus/tree/0.12.21) (2016-05-18)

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

# [0.12.20](https://github.com/davidsowerby/gitPlus/tree/0.12.20) (2016-04-24)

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

# [0.11.19](https://github.com/davidsowerby/gitPlus/tree/0.11.19) (2016-04-24)

## Summary

- Corrected version in build.gradle


## Issues closed
   None

## Detail

Corrected version in build.gradle


---
---

# [0.11.18](https://github.com/davidsowerby/gitPlus/tree/0.11.18) (2016-04-24)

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

# [0.10.17](https://github.com/davidsowerby/gitPlus/tree/0.10.17) (2016-04-21)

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

# [0.9.16](https://github.com/davidsowerby/gitPlus/tree/0.9.16) (2016-04-19)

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

# [0.9.13](https://github.com/davidsowerby/gitPlus/tree/0.9.13) (2016-04-10)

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

# [0.9.12](https://github.com/davidsowerby/gitPlus/tree/0.9.12) (2016-04-10)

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

# [0.9.11](https://github.com/davidsowerby/gitPlus/tree/0.9.11) (2016-04-09)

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

# [0.8.10](https://github.com/davidsowerby/gitPlus/tree/0.8.10) (2016-04-09)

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

# [0.8.9](https://github.com/davidsowerby/gitPlus/tree/0.8.9) (2016-04-05)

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

# [0.7.8](https://github.com/davidsowerby/gitPlus/tree/0.7.8) (2016-04-05)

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

# [0.7.7](https://github.com/davidsowerby/gitPlus/tree/0.7.7) (2016-04-05)

## Summary

- Fix [12](https://github.com/davidsowerby/gitplus/issues/12) Encourage use of separate API tokens
- Fix [14](https://github.com/davidsowerby/gitplus/issues/14) CurrentBuildTag returns 'develop'


## Issues closed

### Fixes
- [14](https://github.com/davidsowerby/gitplus/issues/14) Current Build hyperlink is broken
 

### Tasks
- [12](https://github.com/davidsowerby/gitplus/issues/12) Encourage use of separate API token for delete repo
 


## Detail

Fix [12](https://github.com/davidsowerby/gitplus/issues/12) Encourage use of separate API tokens

API tokens are loaded via GitPlusConfiguration by a supplied or default BuildPropertiesLoader.  The token required is identified by TokenScope, which supports a restricted, a create repo and delete repo token.
Users who do not want this could circumvent by using a single API token (with all privileges) for each property.
 RemoteRepoDeleteApprover can be used to provide a further level of protection against accidental deletion


---

Fix [14](https://github.com/davidsowerby/gitplus/issues/14) CurrentBuildTag returns 'develop'

The url structure for reference to the current build tag resolves to tagUrl/develop


---
---

# [0.6.6](https://github.com/davidsowerby/gitPlus/tree/0.6.6) (2016-04-03)

## Summary

- Fix [6](https://github.com/davidsowerby/gitplus/issues/6) Specify version for ChangeLog
- Fix [27](https://github.com/davidsowerby/gitplus/issues/27) Push methods added to GitPlus
- Fix [28](https://github.com/davidsowerby/gitplus/issues/28) Try with resources for UserHomeBuildPropertiesLoader


## Issues closed

### Quality
- [28](https://github.com/davidsowerby/gitplus/issues/28) Method may fail to close stream in UserHomeBuildPropertiesLoader.load()
 

### Enhancements
- [27](https://github.com/davidsowerby/gitplus/issues/27) GitLocal.push() requires GitRemote as parameter
- [6](https://github.com/davidsowerby/gitplus/issues/6) Specify range of versions for changelog
 


## Detail

Fix [6](https://github.com/davidsowerby/gitplus/issues/6) Specify version for ChangeLog

ChangeLogConfiguration has fromVersion, toVersion and numberOfVersions added.  ChangeLog can be generated from latest commit, latest version or specified version.  It can be limited to a specific version, or a specific number of versions


---

Fix [27](https://github.com/davidsowerby/gitplus/issues/27) Push methods added to GitPlus

Push clearly involves both GitLocal and GitRemote, and it therefore makes more sense to push from GitPlus - ```push``` and ```pushWiki``` methods added.
Although this does not change the GitLocal API as reported in [27](https://github.com/davidsowerby/gitplus/issues/27), it provides a better way of accessing push.


---

Fix [28](https://github.com/davidsowerby/gitplus/issues/28) Try with resources for UserHomeBuildPropertiesLoader

Correctly manage FileInputStream


---
---

# [0.5.5](https://github.com/davidsowerby/gitPlus/tree/0.5.5) (2016-04-01)

## Summary

- Fix [29](https://github.com/davidsowerby/gitplus/issues/29) Simplified GitPlus constructor
- Fix [10](https://github.com/davidsowerby/gitplus/issues/10) Commit exclusion tags


## Issues closed

### Quality
- [29](https://github.com/davidsowerby/gitplus/issues/29) GitPlus constructor - parameters too complicated
 

### Enhancements
- [10](https://github.com/davidsowerby/gitplus/issues/10) Commit message conventions?
 


## Detail

Fix [29](https://github.com/davidsowerby/gitplus/issues/29) Simplified GitPlus constructor

GitLocalProvider provides instances of GitLocal


---

Fix [10](https://github.com/davidsowerby/gitplus/issues/10) Commit exclusion tags

Any commit contain an 'exclusion tag' is ignored by the ```ChangeLog```.  The default '{{' and '}}' tag markers can be redefined in ```ChangeLogConfiguration``` and the exclusion tags themselves can aslo be defined in configuration (the default is just 'javadoc', so the default configuration will ignore all commits which contain '{{javadoc}}'


---
---

# [0.5.4](https://github.com/davidsowerby/gitPlus/tree/0.5.4) (2016-03-31)

## Summary

- Fix [9](https://github.com/davidsowerby/gitplus/issues/9) Include wiki
- Fix [17](https://github.com/davidsowerby/gitplus/issues/17) Duplicate issues eliminated
- Fix [7](https://github.com/davidsowerby/gitplus/issues/7) Pull requests included
- Fix [21](https://github.com/davidsowerby/gitplus/issues/21) Issues in Change Log grouped in same order as configured


## Issues closed

### Enhancements
- [17](https://github.com/davidsowerby/gitplus/issues/17) Duplicate issues should be suppressed
 

### Tasks
- [21](https://github.com/davidsowerby/gitplus/issues/21) Group order
- [7](https://github.com/davidsowerby/gitplus/issues/7) group Pull requests for separate reporting
- [9](https://github.com/davidsowerby/gitplus/issues/9) Push changelog to wiki
 


## Detail

Fix [9](https://github.com/davidsowerby/gitplus/issues/9) Include wiki

A second GitLocal instance is used to control the wiki repository.  Unfortunately the GitHub API does not provide a way to create the first wiki page, which means that manual intervention is required until that first page is created.

ChangeLogConfiguration simplifies the selection of a target output directory with the  ```OutputTarget``` enum - which includes options such as PROJECT_ROOT, WIKI_ROOT and others


---

Fix [17](https://github.com/davidsowerby/gitplus/issues/17) Duplicate issues eliminated

Duplicated issues within a group are suppressed.  This was actually fixed by [15](https://github.com/davidsowerby/gitplus/issues/15), with the use of TreeSet<Issue> and appropriate Issue comparison.
This commit just adds a test


---

Fix [7](https://github.com/davidsowerby/gitplus/issues/7) Pull requests included

Pull requests are captured separately from GitHub issues, but merged back into the Issue groups so that their appearance can be controlled through configuration


---

Fix [21](https://github.com/davidsowerby/gitplus/issues/21) Issues in Change Log grouped in same order as configured


---
---

# [0.3.3](https://github.com/davidsowerby/gitPlus/tree/0.3.3) (2016-03-27)

## Summary

- Fix [24](https://github.com/davidsowerby/gitplus/issues/24) Default template renamed 'markdown.vm'
- Fix [23](https://github.com/davidsowerby/gitplus/issues/23) and Fix [22](https://github.com/davidsowerby/gitplus/issues/22) CreateFullSetup added to GitPlus


## Issues closed

### Quality
- [22](https://github.com/davidsowerby/gitplus/issues/22) Fix broken tests
 

### Enhancements
- [23](https://github.com/davidsowerby/gitplus/issues/23) CreateFullSetup
 

### Tasks
- [24](https://github.com/davidsowerby/gitplus/issues/24) change template name to reflect that it is Markdown output
 


## Detail

Fix [24](https://github.com/davidsowerby/gitplus/issues/24) Default template renamed 'markdown.vm'

Constant ChangeLog.DEFAULT_TEMPLATE added


---

Fix [23](https://github.com/davidsowerby/gitplus/issues/23) and Fix [22](https://github.com/davidsowerby/gitplus/issues/22) CreateFullSetup added to GitPlus

GitPlus.createFullSetup combines creation of local and remote repos, setting origin etc
 This simplified fixing the integration tests


---
---

# [0.2.2](https://github.com/davidsowerby/gitPlus/tree/0.2.2) (2016-03-26)

## Summary

- Fix [1](https://github.com/davidsowerby/gitplus/issues/1) README added
- Fix [19](https://github.com/davidsowerby/gitplus/issues/19) Unit test coverage 95%
- Fix [15](https://github.com/davidsowerby/gitplus/issues/15) Issues sorted by number
- Fix [16](https://github.com/davidsowerby/gitplus/issues/16) Removed 'Issues' heading
- Fix [20](https://github.com/davidsowerby/gitplus/issues/20) Corrected to include tagged commits


## Issues closed

### Fixes
- [20](https://github.com/davidsowerby/gitplus/issues/20) Tagged commits missed from output
 

### Quality
- [19](https://github.com/davidsowerby/gitplus/issues/19) Improve Unit testing
 

### Enhancements
- [15](https://github.com/davidsowerby/gitplus/issues/15) Sort by issue number
- [16](https://github.com/davidsowerby/gitplus/issues/16) Suppress "Issues" heading when there are no issues
 

### Documentation
- [1](https://github.com/davidsowerby/gitplus/issues/1) Add ReadMe
 


## Detail

Fix [1](https://github.com/davidsowerby/gitplus/issues/1) README added


---

Fix [19](https://github.com/davidsowerby/gitplus/issues/19) Unit test coverage 95%

Added FileUtils to compare output file with reference


---

Fix [15](https://github.com/davidsowerby/gitplus/issues/15) Issues sorted by number

Within each group, issues sorted in ascending number order, using TreeSet and implementing Comparable on Issue


---

Fix [16](https://github.com/davidsowerby/gitplus/issues/16) Removed 'Issues' heading

Looks better without it


---

Fix [20](https://github.com/davidsowerby/gitplus/issues/20) Corrected to include tagged commits


---
---
