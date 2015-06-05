### How do I let my teammates know that I'm fixing a broken build?

By claiming it. Build Monitor supports [Jenkins Claim Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Claim+plugin), so once you have it installed, enable "Broken build claiming" in the "Post-build actions" of your Jenkins job. From now on you'll be able to claim any further broken builds and Build Monitor will pick it up.

You might also be interested in a [script](https://wiki.jenkins-ci.org/display/JENKINS/Allow+broken+build+claiming+on+every+jobs) that enables claiming on all your Jenkins jobs.

### How do I know what broke the build?

Wouldn't it be great to know _what_ made your build fail? Well of course it would. Build Monitor supports [Jenkins Build Failure Analyzer Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Build+Failure+Analyzer) so get it, [teach it](https://wiki.jenkins-ci.org/display/JENKINS/Build+Failure+Analyzer#BuildFailureAnalyzer-Knowledgebase) and Build Monitor will tell you what the Failure Analyzer found out.

### How do I know what tests failed the build?

Install [Jenkins Build Failure Analyzer Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Build+Failure+Analyzer) and enable JUnit parsing in its configuration. This way failed test cases will be shown on the Build Monitor [automatically](https://github.com/jan-molak/jenkins-build-monitor-plugin/issues/99).

### When should I mark a build as "unstable"?

Have a look at my article on "[Communicating build status better](http://smartcodeltd.co.uk/blog/2014/10/16/communicating-build-status-better-with-jenkins-and-the-build-monitor-plugin/)".

### I have too many jobs on one screen, what should I do?

You have several options here:

1. **review the granularity of your jobs**: If you have too many low-level jobs displayed on one screen, consider consolidating them using [Promoted Builds Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Promoted+Builds+Plugin) or [MultiJob Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Multijob+Plugin)
1. **use job filters**: Build Monitor supports Jenkins [View Job Filters Plugin](https://wiki.jenkins-ci.org/display/JENKINS/View+Job+Filters), if you have it installed
1. if you've tried both the above options and still have two many jobs displayed - vote on [#124](https://github.com/jan-molak/jenkins-build-monitor-plugin/issues/124). If there's interest in this feature - I'll get it implemented.

### Red and green colours are lovely, but I'm colour blind ...
There's a colour blind mode you can [enable in the Settings](https://github.com/jan-molak/jenkins-build-monitor-plugin/issues/30#issuecomment-35849019)

---

### How to fix Jenkins periodically returning a 502 Bad Gateway error?

If Jenkins runs behind a proxy, the problem is most likely in the proxy configuration.
To fix an Apache proxy add the following line to the httpd.conf:

```
SetEnv force-proxy-request-1.0 1
```

More details in a [comment on ticket #52](https://github.com/jan-molak/jenkins-build-monitor-plugin/issues/52#issuecomment-41083921) and on the [apache website](http://httpd.apache.org/docs/2.2/mod/mod_proxy.html#envsettings)