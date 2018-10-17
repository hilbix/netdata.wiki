**General**
* [[Home]]
* [[Why netdata]]
* **[[Installation]]**
* [Installation with docker](https://github.com/netdata/netdata/wiki/Install-netdata-with-Docker)
* [[Command Line Options]]
* [[Configuration]]
* [[Log Files]]
* [[Tracing Options]]

---

**Running Netdata**
* [[Performance]]
* [[Memory Requirements]]
* [[netdata Security]]
* [[netdata OOMScore]]
* [[netdata process priority]]

Special Uses
* [[netdata for IoT]]<br/>lower netdata resource utilization
* [[high performance netdata]]<br/>netdata public on the internet

Notes on memory management
* [Memory deduplication](https://github.com/netdata/netdata/wiki/Memory-Deduplication---Kernel-Same-Page-Merging---KSM)<br/>half netdata memory requirements
* [[netdata virtual memory size]]

---

**Database Replication and Mirroring**

* [[Replication Overview]]
* [[monitoring ephemeral nodes]]<br/>Use netdata to monitor auto-scaled cloud servers.
* [[netdata proxies]]<br/>Streaming netdata metrics between netdata servers.

---

**Backends**
<br/>archiving netdata collected metrics to a time-series database

* [[netdata-backends]]<br/>`graphite`, `opentsdb`, `kairosdb`, `influxdb`, `elasticsearch`, `blueflood`
* [netdata with prometheus](https://github.com/netdata/netdata/wiki/Using-Netdata-with-Prometheus)
* Walk Through: [netdata with prometheus and grafana](https://github.com/netdata/netdata/wiki/Netdata,-Prometheus,-and-Grafana-Stack)

---

**Health monitoring - Alarms**
<br/>alarms and alarm notifications in netdata

* [Overview](https://github.com/netdata/netdata/wiki/health-monitoring)
* [Reference](https://github.com/netdata/netdata/wiki/health-configuration-reference)<br/>reference for writing alarms
* [Examples](https://github.com/netdata/netdata/wiki/health-configuration-examples)<br/>simple how-to for writing alarms
* [Notifications Configuration](https://github.com/netdata/netdata/wiki/alarm-notifications)<br/>
  - [web notifications](https://github.com/netdata/netdata/wiki/web-browser-notifications)
  - [alerta.io](https://github.com/netdata/netdata/wiki/Alerta-monitoring-system)
  - [discordapp.com](https://github.com/netdata/netdata/wiki/discord-notifications)
  - [emails](https://github.com/netdata/netdata/wiki/email-notifications)
  - [flock.com](https://github.com/netdata/netdata/wiki/flock-notifications)
  - [irc](https://github.com/netdata/netdata/wiki/IRC-notifications)
  - [kavenegar.com](https://github.com/netdata/netdata/wiki/kavenegar-notifications)
  - [messagebird.com](https://github.com/netdata/netdata/wiki/messagebird-notifications)
  - [pagerduty.com](https://github.com/netdata/netdata/wiki/pagerduty-notifications)
  - [pushbullet.com](https://github.com/netdata/netdata/wiki/pushbullet-notifications)
  - [pushover.net](https://github.com/netdata/netdata/wiki/pushover-notifications)
  - [rocketchat](https://github.com/netdata/netdata/wiki/RocketChat-notifications)
  - [slack.com](https://github.com/netdata/netdata/wiki/slack-notifications)
  - [system log](https://github.com/netdata/netdata/wiki/Syslog-Notifications)
  - [telegram.org](https://github.com/netdata/netdata/wiki/telegram-notifications)
  - [twilio.com](https://github.com/netdata/netdata/wiki/twilio-notifications)
  - [Amazon SNS](https://github.com/netdata/netdata/wiki/Amazon-SNS-Notifications)
* [[health API calls]]
* [[troubleshooting alarms]]

---

**Netdata Registry**
* [[mynetdata Menu Item]]

---

**Monitoring Info**
* [Monitoring web servers](https://github.com/netdata/netdata/wiki/The-spectacles-of-a-web-server-log-file)
<br/>The spectacles of a web server log file
* [[monitoring ephemeral containers]]<br/>Use netdata to monitor **auto-scaled containers**.
* [[monitoring systemd services]]
* [[monitoring cgroups]]<br/>Use netdata to monitor **containers** and **virtual machines**.
* [monitoring IPMI]((https://github.com/netdata/netdata/tree/master/collectors/freeipmi.plugin)<br/>Use netdata to monitor **enterprise server hardware**
* [[Monitoring disks]]
* [[Monitoring Go Applications]]

---

**Netdata Badges**
* [[Generating Badges]]

---

**Data Collection**
* **[Add more charts to netdata](https://github.com/netdata/netdata/wiki/Add-more-charts-to-netdata)**
* [[Internal Plugins]]
* [External Plugins](https://github.com/netdata/netdata/tree/master/collectors/plugins.d)
* [statsd](https://github.com/netdata/netdata/tree/master/collectors/statsd.plugin)<br/>netdata is a fully featured statsd server
* [[Third Party Plugins]]<br/>netdata plugins distributed by third parties

**Binary Modules**
* [apps.plugin](https://github.com/netdata/netdata/tree/master/collectors/apps.plugin)
* [fping.plugin](https://github.com/netdata/netdata/tree/master/collectors/fping.plugin)
* [freeipmi.plugin](https://github.com/netdata/netdata/tree/master/collectors/freeipmi.plugin)

**Python Modules**
* [[How to write new module]]
* [apache](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/apache#apache)
* [beanstalk](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/beanstalk#beanstalk)
* [bind_rndc](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/bind_rndc#bind_rndc)
* [ceph](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/ceph#ceph)
* [couchdb](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/couchdb#couchdb)
* [cpuidle](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/cpuidle#cpuidle)
* [cpufreq](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/cpufreq#cpufreq)
* [dns_query_time](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/dns_query_time#dns_query_time)
* [dovecot](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/dovecot#dovecot)
* [elasticsearch](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/elasticsearch#elasticsearch)
* [exim](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/exim#exim)
* [fail2ban](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/fail2ban#fail2ban)
* [freeradius](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/freeradius#freeradius)
* [go_expvar](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/go_expvar#go_expvar)
* [haproxy](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/haproxy#haproxy)
* [hddtemp](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/hddtemp#hddtemp)
* [httpcheck](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/httpcheck#httpcheck)
* [icecast](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/icecast#icecast)
* [ipfs](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/ipfs#ipfs)
* [isc_dhcpd](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/isc_dhcpd#isc_dhcpd)
* [litespeed](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/litespeed#litespeed)
* [mdstat](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/mdstat#mdstat)
* [megacli](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/megacli#megacli)
* [memcached](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/memcached#memcached)
* [mongodb](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/mongodb#mongodb)
* [mysql](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/mysql#mysql)
* [nginx](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/nginx#nginx)
* [nginx_plus](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/nginx_plus#nginx_plus)
* [nsd](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/nsd#nsd)
* [ntpd](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/ntpd#ntpd)
* [ovpn_status_log](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/ovpn_status_log#ovpn_status_log)
* [phpfpm](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/phpfpm#phpfpm)
* [portcheck](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/portcheck#portcheck)
* [postfix](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/postfix#postfix)
* [postgres](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/postgres#postgres)
* [powerdns](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/powerdns#powerdns)
* [puppet](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/puppet#puppet)
* [rabbitmq](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/rabbitmq#rabbitmq)
* [redis](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/redis#redis)
* [rethinkdbs](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/rethinkdbs#rethinkdbs)
* [retroshare](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/retroshare#retroshare)
* [sensors](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/sensors#sensors)
* [spigotmc](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/spigotmc#spigotmc)
* [springboot](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/springboot#springboot)
* [squid](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/squid#squid)
* [smartd_log](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/smartd_log#smartd_log)
* [tomcat](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/tomcat#tomcat)
* [traefik](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/traefik#traefik)
* [unbound](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/unbound#unbound)
* [varnish](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/varnish#varnish)
* [w1sensor](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/w1sensor#w1sensor)
* [web_log](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/web_log#web_log)

**Node.js Modules**
* [[General Info - node.d]]
* [named](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/named#named)
* [sma_webbox](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/sma_webbox#sma_webbox)
* [fronius](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/fronius#fronius)
* [stiebeleltron](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/stiebeleltron#stiebeleltron)
* [snmp](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/snmp#snmp)

**BASH Modules**
* [[General Info - charts.d]]

**Active BASH Modules**
* [ap - hostapd access points](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/ap#access-point-plugin-ap)
* [apcupsd](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/apcupsd)
* [example](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/example)
* [libreswan](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/libreswan#libreswan)
* [nut](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/nut#nut)<br/>
* [opensips](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/opensips)

**Obsolete BASH Modules**
* [apache](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/apache)
* [cpufreq](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/cpufreq)
* [cpu_apps](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/cpu_apps)
* [exim](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/exim)
* [hddtemp](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/hddtemp)
* [load_average](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/load_average)
* [mem_apps](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/mem_apps)
* [mysql](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/mysql)
* [nginx](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/nginx)
* [phpfpm](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/phpfpm)
* [postfix](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/postfix)
* [sensors](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/sensors)
* [squid](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/squid)
* [tomcat](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin/tomcat)

---

**API Documentation**
* [[REST API v1]]
* [[Obsolete REST API pre-v1]]
* [[Receiving netdata metrics from shell scripts]]

---

**Web Dashboards**
* [[Overview]]
* [[Custom Dashboards]]
* [[Custom Dashboard with Confluence]]
* [[Chart Libraries]]
    - [[Dygraph]]
    - [[EasyPieChart]]
    - [[Gauge.js]]
    - [[jQuery Sparkline]]
    - [[Peity]]

  Learn how to create dashboards with charts from one or more netdata servers!

---

**Running behind another web server**
* [[Running behind nginx]]
* [[Running behind apache]]
* [[Running behind lighttpd]]
* [[Running behind caddy]]

---

**Package Maintainers**
 * [[Netdata Package Maintainers]]

---

**Donations**
 * [[Donations netdata has received]]

---

**Blog**
* December, 2016

  **[[Linux console tools, fail to report per process CPU usage properly]]**

* April, 2016

  **[[netdata v1.1.0 released]]**

  **[[You should install QoS on all your servers]]**
  (Linux QoS for humans)

  **[[Monitor application bandwidth with Linux QoS]]**
  (Good to do it, anyway)

  **[[Monitoring SYNPROXY]]**
  (Linux TCP Anti-DDoS)


* March, 2016

  **[[Article: Introducing netdata]]**
  (the design principles of netdata)

---

  **[[Other monitoring tools]]**
