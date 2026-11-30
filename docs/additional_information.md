# Additional information

## Print current configuration

To print runtime configuration / statistics, you can send `SIGUSR1` signal to running process.

!!! summary

    Example output:

    ```
    INFO server: current configuration:
    INFO server: -> resolver: 'ClientNamesResolver'
    INFO server:      singleNameOrder = "[2 1]"
    INFO server:      externalResolver = "upstream 'tcp+udp:192.168.178.1:53'"
    INFO server:      cache item count = 7
    INFO server: -> resolver: 'QueryLoggingResolver'
    INFO server:      type = sqlite
    INFO server:      target= "querylog.db"
    INFO server: -> resolver: 'ConditionalUpstreamResolver'
    INFO server:      fritz.box = "parallel upstreams 'upstream 'tcp+udp:192.168.178.1:53''"
    INFO server: -> resolver: 'CustomDNSResolver'
    INFO server: runtime information:
    ...
    INFO server: MEM Alloc =                 9 MB
    INFO server: MEM HeapAlloc =             9 MB
    INFO server: MEM Sys =                  88 MB
    INFO server: MEM NumGC =              1533
    INFO server: RUN NumCPU =                4
    INFO server: RUN NumGoroutine =         18
    ```

!!! hint

    To send a signal to a process you can use `kill -s USR1 <PID>` or `docker kill -s SIGUSR1 brolly` for docker setup

## Debug / Profiling

[pprof](https://golang.org/pkg/net/http/pprof/) is disabled by default. Enable
`debug.pprof: true` to serve `/debug/pprof/` on the HTTPS management listener
(`ports.admin`). It is never served on public HTTP, HTTPS or HTTP/3 DoH.
When authentication is enabled, profiling requests accept a CLI Bearer token
or a browser session Cookie. Cookie-authenticated writes also require
`X-Brolly-CSRF: 1`; the CLI Bearer example remains unchanged.

```sh
curl https://<brolly-host>:<admin-port>/debug/pprof/ \
  -H "Authorization: Bearer $BROLLY_API_TOKEN"
```

## List sources

Some links/ideas for lists:

### Denylists

* [https://github.com/StevenBlack/hosts](https://github.com/StevenBlack/hosts)
* [https://github.com/nickspaargaren/no-google](https://github.com/nickspaargaren/no-google)
* [https://github.com/hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists)
* [https://github.com/Perflyst/PiHoleBlocklist](https://github.com/Perflyst/PiHoleBlocklist)
* [https://github.com/kboghdady/youTube_ads_4_pi-hole](https://github.com/kboghdady/youTube_ads_4_pi-hole)
* [https://github.com/chadmayfield/my-pihole-blocklists](https://github.com/chadmayfield/my-pihole-blocklists)

!!! warning

    Use only denylists from the sources you trust!

### Allowlists

* [https://github.com/anudeepND/whitelist](https://github.com/anudeepND/whitelist)

## List of public DNS servers

!!! warning

    DNS server provider has access to all your DNS queries (all visited domain names). Some DNS providers can use (tracking, analyzing, profiling etc.). It is recommended to use different DNS upstream servers in brolly to distribute your DNS queries over multiple providers.

    Please read the description before using the DNS server as upstream. Some of them provide already an ad-blocker, some
    filters other content. If you use external DNS server with included ad-blocker, you can't choose which domains should be
    blocked, and you can't use allowlisting.

This is only a small excerpt of all free available DNS servers and should only be understood as an idee.

!!! info

    I will **NOT** rate the DNS providers in the list. This list is sorted alphabetically.

* [AdGuard](https://adguard.com/en/adguard-dns/setup.html)
* [CloudFlare](https://1.1.1.1/)
* [Comodo](https://www.comodo.com/secure-dns/)
* [DigitalCourage](https://digitalcourage.de/support/zensurfreier-dns-server)
* [DigitaleGesellschaft](https://www.digitale-gesellschaft.ch/dns/)
* [Dismail](https://dismail.de/info.html#dns)
* [dnsforge](https://dnsforge.de/)
* [Google](https://developers.google.com/speed/public-dns)
* [OpenDNS](https://www.opendns.com/setupguide/#familyshield)
* [Quad9](https://www.quad9.net/)
* [UncensoredDNS](https://blog.uncensoreddns.org/dns-servers/)

## Project links

### Code repository

[:material-github:GitHub](https://github.com/mia0x75/brolly)

### Container Registry

[:material-github:GitHub Container Registry](https://ghcr.io/mia0x75/brolly)

## Developer Information

### Docker Images

To enable Docker image creation on a GitHub fork create a secret with the name `DEVELOPMENT_DOCKER` and the value `true`.
This will trigger a workflow on every push of a branch starting with `fb-` and create an image with the branch name.

Container images carry `org.opencontainers.image.source` to identify the source repository.
For an existing package, complete these steps before rerunning the workflow:

1. On the package page, use **Connect repository** to select the repository running the workflow.
2. In **Package settings → Manage Actions access**, grant that repository **Write** access if it is not already inherited.
3. In **Package settings → Danger Zone → Change visibility**, select **Public** to allow unauthenticated pulls.

GHCR packages start as **Private**, even for public repositories. Visibility is not inherited from the repository,
and changing a package to **Public** cannot be reversed.
