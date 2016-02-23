# Step 1: Select delivery method
`Web`

# Step 2: Create distribution

## Origin Settings

**Origin Domain Name** | `static.rime.s3.amazonaws.com` **[[S3]]**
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
**Forward Headers** | Whitelist<br> <pre>Access-Control-Request-Headers,<br>Origin</pre><br>
**Object Caching** | Customize
**Minimum TTL** | 600
**Maximum TTL** | 31536000 `Default`
**Default TTL** | 86400 `Default`
**Forward Cookies** | None (Improves Caching) `Default`
**Forward Query Strings** | No (Improves Caching) `Default`
**Smooth Streaming** | Yes
**Restrict Viewer Access** | No `Default`
**Compress Objects Automatically** | Yes

**[No 'Access-Control-Allow-Origin' #5](https://github.com/RimeOfficial/static/issues/5#issuecomment-187540794)**
![](https://cloud.githubusercontent.com/assets/5635088/13243098/a7b2241c-da21-11e5-8ae6-deb06e66be88.png)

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

# Endpoints
- [x] ~~http://d1xk7omnmhphih.cloudfront.net/favicon.png~~
- [x] https://d1xk7omnmhphih.cloudfront.net/favicon.png
