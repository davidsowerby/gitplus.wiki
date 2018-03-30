
# Change Log for gitplus


# [0.35.0.1](https://github.com/davidsowerby/gitplus/tree/) (2018-03-30)

## Summary

- Updated kaytee plugin - was causing integration test failure, see [172](https://github.com/davidsowerby/gitplus/issues/172)
- Updated kaytee plugin
- Fix [171](https://github.com/davidsowerby/gitplus/issues/171) Check for GRADLE_USER_HOME, and if that's not found, user {user.home}/.gradle  (the Gradle default)
- Fix [170](https://github.com/davidsowerby/gitplus/issues/170) Property keys changed to lowercase with hyphen
- Update Gradle wrapper and Kotlin


## Issues closed

### Fixes
- [170](https://github.com/davidsowerby/gitplus/issues/170) Github tokens not being read from gradle.properties
 

### Quality
- [171](https://github.com/davidsowerby/gitplus/issues/171) Loading from Gradle inconsistent with Gradle defaults
 


## Detail

Updated kaytee plugin - was causing integration test failure, see [172](https://github.com/davidsowerby/gitplus/issues/172)


---

Updated kaytee plugin


---

Fix [171](https://github.com/davidsowerby/gitplus/issues/171) Check for GRADLE_USER_HOME, and if that's not found, user {user.home}/.gradle  (the Gradle default)


---

Fix [170](https://github.com/davidsowerby/gitplus/issues/170) Property keys changed to lowercase with hyphen


---

Update Gradle wrapper and Kotlin


---
---

# [0.33.1.0](https://github.com/davidsowerby/gitplus/tree/0.33.1.0) (2017-09-26)

## Summary

- Parameterless constructor for GPIssue, for use with Jackson


## Issues closed
   None

## Detail

Parameterless constructor for GPIssue, for use with Jackson


---
---

# [0.33.0.0](https://github.com/davidsowerby/gitplus/tree/0.33.0.0) (2017-09-23)

## Summary

- fun toUrl() added to Descriptor


## Issues closed
   None

## Detail

fun toUrl() added to Descriptor


---
---

# [0.32.1.2](https://github.com/davidsowerby/gitplus/tree/0.32.1.2) (2017-09-23)

## Summary

- Fix [163](https://github.com/davidsowerby/gitplus/issues/163) Adjusted coverage complexity threshold, to be improved under another issue, see [161](https://github.com/davidsowerby/gitplus/issues/161)
- Fix [160](https://github.com/davidsowerby/gitplus/issues/160) Corrected constructor in test
- UrlParser available through GitPlus interface


## Issues closed

### Fixes
- [160](https://github.com/davidsowerby/gitplus/issues/160) KayTee build: Unit Test failed
- [163](https://github.com/davidsowerby/gitplus/issues/163) KayTee build: Unit Test failed
 


## Detail

Fix [163](https://github.com/davidsowerby/gitplus/issues/163) Adjusted coverage complexity threshold, to be improved under another issue, see [161](https://github.com/davidsowerby/gitplus/issues/161)


---

Fix [160](https://github.com/davidsowerby/gitplus/issues/160) Corrected constructor in test

In integration test, reference to remote should have been gitPlusForSetup.remote.  Not clear how that could have passed previous test


---

UrlParser available through GitPlus interface


---
---

# [0.32.0.0](https://github.com/davidsowerby/gitplus/tree/0.32.0.0) (2017-09-22)

## Summary

- Fix [158](https://github.com/davidsowerby/gitplus/issues/158) and Fix [159](https://github.com/davidsowerby/gitplus/issues/159) Integration test intermittent failure
- Fix [156](https://github.com/davidsowerby/gitplus/issues/156) Simplified some code paths, adjusted Quality Gate thresholds
- Cleaned up redundant constructs
- UrlParser added


## Issues closed

### Fixes
- [156](https://github.com/davidsowerby/gitplus/issues/156) KayTee build: Unit Test failed
- [158](https://github.com/davidsowerby/gitplus/issues/158) KayTee build: Integration Test failed
- [159](https://github.com/davidsowerby/gitplus/issues/159) KayTee build: Integration Test failed
 


## Detail

Fix [158](https://github.com/davidsowerby/gitplus/issues/158) and Fix [159](https://github.com/davidsowerby/gitplus/issues/159) Integration test intermittent failure

Introduced wait for repo creation


---

Fix [156](https://github.com/davidsowerby/gitplus/issues/156) Simplified some code paths, adjusted Quality Gate thresholds


---

Cleaned up redundant constructs


---

UrlParser added


---
---

# [0.31.0.0](https://github.com/davidsowerby/gitplus/tree/0.31.0.0) (2017-09-10)

## Summary

- Fix [151](https://github.com/davidsowerby/gitplus/issues/151) Configuration message correct to oint at GitPlusConfiguration
- Configuration properties of non-primitive type marked with both @JsonIgnore and @Transient (the latter does not appear to influence Jackson)


## Issues closed

### Fixes
- [151](https://github.com/davidsowerby/gitplus/issues/151) Incorrect error message for missing tokens
 


## Detail

Fix [151](https://github.com/davidsowerby/gitplus/issues/151) Configuration message correct to oint at GitPlusConfiguration

Renamed APIProperty GitPlusProperty


---

Configuration properties of non-primitive type marked with both @JsonIgnore and @Transient (the latter does not appear to influence Jackson)


---
---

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
