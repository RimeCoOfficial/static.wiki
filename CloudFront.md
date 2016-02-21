# Step 1: Select delivery method
`Web`

# Step 2: Create distribution

## Origin Settings

**Origin Domain Name** | `static.rime.s3.amazonaws.com` [#](https://github.com/RimeOfficial/static/blob/gh-pages/README.md#s3-bucket-staticrime)
:--- | :---
**Origin Path** | `default`
**Origin ID** | `default`
**Origin Custom Headers** | `default`

## Default Cache Behavior Settings

**Path Pattern** | Default (*)
:--- | :---
**Viewer Protocol Policy** | HTTPS Only
**Allowed HTTP Methods** | Allowed HTTP Methods `default`
**Cached HTTP Methods** | GET, HEAD (Cached by default) `default`
**Forward Headers** | None (Improves Caching) `default`
**Object Caching** | Customize
**Minimum TTL** | 31536000
**Maximum TTL** | 31536000 `default`
**Default TTL** | 31536000
**Forward Cookies** | None (Improves Caching) `default`
**Forward Query Strings** | No (Improves Caching) `default`
**Smooth Streaming** | Yes
**Restrict Viewer Access** | No `default`
**Compress Objects Automatically** | Yes

## Distribution Settings

**Price Class** | Use All Edge Locations (Best Performance) `default`
:--- | :---
**AWS WAF Web ACL** | None `default`
**Alternate Domain Names** | `static.rime.co`
**SSL Certificate** | Custom SSL Certificate (example.com): `rime.co`
**Custom SSL Client Support** | Only Clients that Support Server Name Indication (SNI) `default`
**Default Root Object** | `default`
**Logging** | Off `default`
**Bucket for Logs** | `default`
**Log Prefix** | `default`
**Cookie Logging** | Off `default`
**Comment** | `default`
**Distribution State** | Enabled `default`

# Route 53
Name: | rime.co.  
:--- | :---
Type: | A  - IPv4 address
Alias: |Yes
Alias Target: | -- *CloudFront Distributions* -- static.rime.co (XXXXXXXXXX.cloudfront.net)

Name | Type | Value
---- | ---- | -----
rime.co | A | ALIAS XXXXXXXXXX.cloudfront.net.

# Endpoint
```
[✔︎] http://rime.s3.amazonaws.com/user-place/default.jpeg
[✔︎] https://rime.s3.amazonaws.com/user-place/default.jpeg

[✔︎] http://s3.amazonaws.com/rime/user-place/default.jpeg
[✔︎] https://s3.amazonaws.com/rime/user-place/default.jpeg

[𐄂] http://dk2gmarlqzx31.cloudfront.net/user-place/default.jpeg
[✔︎] https://dk2gmarlqzx31.cloudfront.net/user-place/default.jpeg

[𐄂] http://static.rime.co/user-place/default.jpeg
[✔︎] https://static.rime.co/user-place/default.jpeg
```

```
[ ] http://s3.amazonaws.com/static.rime/favicon.png
[ ] https://s3.amazonaws.com/static.rime/favicon.png

[ ] http://dk2gmarlqzx31.cloudfront.net/favicon.png
[ ] https://dk2gmarlqzx31.cloudfront.net/favicon.png

[ ] http://static.rime.co/favicon.png
[ ] https://static.rime.co/favicon.png
```