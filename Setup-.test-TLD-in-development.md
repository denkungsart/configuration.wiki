Use dnsmasq to set up .test domain for development.

# Ubuntu

After installing dnsmasq, add the following entry to `/etc/dnsmasq.d/test`

```
address=/test/127.0.0.1
```


# Mac OS

See "Install Dnsmasq" Section here http://asciithoughts.com/posts/2014/02/23/setting-up-a-wildcard-dns-domain-on-mac-os-x/ (make sure to replace .dev w/ .test)
