# Step 1: Select delivery method
`Web`

# Step 2: Create distribution

## Origin Settings

**Origin Domain Name** | `static.rime.s3.amazonaws.com` [[S3]]
:--- | :---
**Origin Path** | `Default`
**Origin ID** | `Default`
**Origin Custom Headers** | `Default`

## Default Cache Behavior Settings

**Path Pattern** | Default (*)
:--- | :---
**Viewer Protocol Policy** | HTTPS Only
**Allowed HTTP Methods** | Allowed HTTP Methods `Default`
**Cached HTTP Methods** | GET, HEAD (Cached by default) `Default`
**Forward Headers** | Whitelist `Access-Control-Request-Headers`, `Access-Control-Response-Headers`
**Object Caching** | Customize
**Minimum TTL** | 600
**Maximum TTL** | 31536000 `Default`
**Default TTL** | 86400 `Default`
**Forward Cookies** | None (Improves Caching) `Default`
**Forward Query Strings** | No (Improves Caching) `Default`
**Smooth Streaming** | Yes
**Restrict Viewer Access** | No `Default`
**Compress Objects Automatically** | Yes

## Distribution Settings

**Price Class** | Use All Edge Locations (Best Performance) `Default`
:--- | :---
**AWS WAF Web ACL** | None `Default`
**Alternate Domain Names** | `static.rime.co`
**SSL Certificate** | Custom SSL Certificate (example.com): `rime.co`
**Custom SSL Client Support** | Only Clients that Support Server Name Indication (SNI) `Default`
**Default Root Object** | `Default`
**Logging** | Off `Default`
**Bucket for Logs** | `Default`
**Log Prefix** | `Default`
**Cookie Logging** | Off `Default`
**Comment** | `Default`
**Distribution State** | Enabled `Default`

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
- [x] http://s3.amazonaws.com/static.rime/favicon.png
- [x] https://s3.amazonaws.com/static.rime/favicon.png

- [x] ~~http://d1xk7omnmhphih.cloudfront.net/favicon.png~~
- [x] https://d1xk7omnmhphih.cloudfront.net/favicon.png

- [x] ~~http://static.rime.co/favicon.png~~
- [x] https://static.rime.co/favicon.png