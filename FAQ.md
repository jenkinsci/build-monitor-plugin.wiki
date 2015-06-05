### How to fix Jenkins periodically returning a 502 Bad Gateway error?

If Jenkins runs behind a proxy, the problem is most likely in the proxy configuration.
To fix an Apache proxy add the following line to the httpd.conf:

```
SetEnv force-proxy-request-1.0 1
```

**Sources**: 
- [comment on ticket #52](https://github.com/jan-molak/jenkins-build-monitor-plugin/issues/52#issuecomment-41083921)
- http://httpd.apache.org/docs/2.2/mod/mod_proxy.html#envsettings