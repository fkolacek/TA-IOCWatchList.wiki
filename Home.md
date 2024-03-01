This application provides an IOC watchlist which allows your analysts to manage list of monitored IOCs in self-service manner. This watchlist can be used to:
1) Enrich other lookups
2) Be used as source for your hunting correlation searches
3) Enrich your notables in Splunk ES

Some examples of correlation searches using the KV store lookup ioc_watchlist:

### IP monitoring
`
| tstats summariesonly=t values(All_Traffic.src_ip) AS All_Traffic.src_ip FROM datamodel=Network_Traffic WHERE All_Traffic.src_ip="10.0.0.0/8" AND All_Traffic.dest_ip!="10.0.0.0/8" BY _time span=30m, All_Traffic.dest_ip
| rename "All_Traffic.*" as * 
| lookup ioc_watchlist indicator as dest_ip OUTPUT created AS ioc_created, creator AS ioc_creator, created AS ioc_start, expire AS ioc_end, reference AS ioc_reference, reason AS ioc_reason, risk AS ioc_risk
| where isnotnull(ioc_reference)
`

### Domain monitoring

`
| tstats summariesonly=t values(DNS.src) AS DNS.src FROM datamodel=Network_Resolution BY _time span=30m, DNS.query 
| rename "DNS.*" as * 
| lookup ioc_watchlist indicator as query OUTPUT created AS ioc_created, creator AS ioc_creator, created AS ioc_start, expire AS ioc_end, reference AS ioc_reference, reason AS ioc_reason, risk AS ioc_risk
| where isnotnull(ioc_reference)
`