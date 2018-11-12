**General**
* [Home](https://github.com/netdata/netdata/tree/master/README.md)
* [Why netdata](https://github.com/netdata/netdata/tree/master/doc/Why-Netdata.md#why-netdata)
* **[Installation](https://github.com/netdata/netdata/tree/master/installer#installation)**
* [Installation with docker](https://github.com/netdata/netdata/tree/master/docker#install-netdata-with-docker)
* [Command Line Options](https://github.com/netdata/netdata/tree/master/daemon#command-line-options)
* [Configuration](https://github.com/netdata/netdata/tree/master/daemon/config#configuration-guide)
* [Log Files](https://github.com/netdata/netdata/tree/master/daemon#log-files)
* [Tracing Options](https://github.com/netdata/netdata/tree/master/daemon#debugging)

---

**Running Netdata**
* [Performance](https://github.com/netdata/netdata/blob/master/doc/Performance.md#netdata-performance)
* [Memory Requirements](https://github.com/netdata/netdata/tree/master/database#netdata-database)
* [netdata Security](https://github.com/netdata/netdata/blob/master/doc/netdata-security.md#netdata-security)
* [netdata OOMScore](https://github.com/netdata/netdata/tree/master/daemon#oom-score)
* [netdata process priority](https://github.com/netdata/netdata/tree/master/daemon#netdata-process-scheduling-policy)

Special Uses
* [netdata for IoT](https://github.com/netdata/netdata/blob/master/doc/netdata-for-IoT.md#netdata-for-iot)<br/>lower netdata resource utilization
* [high performance netdata](https://github.com/netdata/netdata/blob/master/doc/high-performance-netdata.md#high-performance-netdata)<br/>netdata public on the internet

Notes on memory management
* [Memory deduplication](https://github.com/netdata/netdata/tree/master/database#ksm)<br/>half netdata memory requirements
* [netdata virtual memory size](https://github.com/netdata/netdata/tree/master/daemon#virtual-memory)

---

**Metrics Streaming, Database Replication and Mirroring**

* [Replication Overview](https://github.com/netdata/netdata/tree/master/streaming#metrics-streaming)
* [monitoring ephemeral nodes](https://github.com/netdata/netdata/tree/master/streaming#monitoring-ephemeral-nodes)<br/>Use netdata to monitor auto-scaled cloud servers.
* [netdata proxies](https://github.com/netdata/netdata/tree/master/streaming#proxies)<br/>Streaming netdata metrics between netdata servers.

---

**Backends**
<br/>archiving netdata collected metrics to a time-series database

* [netdata-backends](https://github.com/netdata/netdata/tree/master/backends)<br/>`graphite`, `opentsdb`, `kairosdb`, `influxdb`, `elasticsearch`, `blueflood`
* [netdata with prometheus](https://github.com/netdata/netdata/tree/master/backends/prometheus)
* Walk Through: [netdata with prometheus and grafana](https://github.com/netdata/netdata/blob/master/backends/WALKTHROUGH.md#netdata-prometheus-grafana-stack)

---

**Health monitoring - Alarms**
<br/>alarms and alarm notifications in netdata

* [Overview](https://github.com/netdata/netdata/tree/master/health#health-monitoring)
* [Reference](https://github.com/netdata/netdata/tree/master/health#health-configuration-reference)<br/>reference for writing alarms
* [Examples](https://github.com/netdata/netdata/tree/master/health#examples)<br/>simple how-to for writing alarms
* [Notifications Configuration](https://github.com/netdata/netdata/tree/master/health/notifications#netdata-alarm-notifications)<br/>
  - [web notifications](https://github.com/netdata/netdata/tree/master/health/notifications/web)
  - [alerta.io](https://github.com/netdata/netdata/tree/master/health/notifications/alerta)
  - [Amazon SNS](https://github.com/netdata/netdata/tree/master/health/notifications/awssns)
  - [discordapp.com](https://github.com/netdata/netdata/tree/master/health/notifications/discord)
  - [emails](https://github.com/netdata/netdata/tree/master/health/notifications/email)
  - [flock.com](https://github.com/netdata/netdata/tree/master/health/notifications/flock)
  - [irc](https://github.com/netdata/netdata/tree/master/health/notifications/irc)
  - [kavenegar.com](https://github.com/netdata/netdata/tree/master/health/notifications/kavenegar)
  - [messagebird.com](https://github.com/netdata/netdata/tree/master/health/notifications/messagebird)
  - [pagerduty.com](https://github.com/netdata/netdata/tree/master/health/notifications/pagerduty)
  - [pushbullet.com](https://github.com/netdata/netdata/tree/master/health/notifications/pushbullet)
  - [pushover.net](https://github.com/netdata/netdata/tree/master/health/notifications/pushover)
  - [rocketchat](https://github.com/netdata/netdata/tree/master/health/notifications/rocketchat)
  - [slack.com](https://github.com/netdata/netdata/tree/master/health/notifications/slack)
  - [syslog](https://github.com/netdata/netdata/tree/master/health/notifications/syslog)
  - [telegram.org](https://github.com/netdata/netdata/tree/master/health/notifications/telegram)
  - [twilio.com](https://github.com/netdata/netdata/tree/master/health/notifications/twilio)
* [health API calls](https://github.com/netdata/netdata/tree/master/web/api/health#health-api-calls)
* [troubleshooting alarms](https://github.com/netdata/netdata/tree/master/health#troubleshooting)

---

**Netdata Registry**
* [mynetdata Menu Item](https://github.com/netdata/netdata/tree/master/registry#netdata-registry)

---

**Monitoring Info**
* [Monitoring web servers](https://github.com/netdata/netdata/blob/master/collectors/python.d.plugin/web_log/README.md#web_log)
<br/>The spectacles of a web server log file
* [monitoring ephemeral containers](https://github.com/netdata/netdata/tree/master/collectors/cgroups.plugin#monitoring-ephemeral-containers)<br/>Use netdata to monitor **auto-scaled containers**.
* [monitoring systemd services](https://github.com/netdata/netdata/tree/master/collectors/cgroups.plugin#monitoring-systemd-services)
* [monitoring cgroups](https://github.com/netdata/netdata/tree/master/collectors/cgroups.plugin)<br/>Use netdata to monitor **containers** and **virtual machines**.
* [monitoring IPMI](https://github.com/netdata/netdata/tree/master/collectors/freeipmi.plugin)<br/>Use netdata to monitor **enterprise server hardware**
* [Monitoring disks](https://github.com/netdata/netdata/tree/master/collectors/proc.plugin#monitoring-disks)
* [Monitoring Go Applications](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/go_expvar)

---

**Netdata Badges**
* [Generating Badges](https://github.com/netdata/netdata/tree/master/web/api/badges#netdata-badges)

---

**Data Collection**
* **[Add more charts to netdata](https://github.com/netdata/netdata/blob/master/doc/Add-more-charts-to-netdata.md#add-more-charts-to-netdata)**
* [Internal Plugins](https://github.com/netdata/netdata/tree/master/collectors)
* [External Plugins](https://github.com/netdata/netdata/tree/master/collectors/plugins.d)
* [statsd](https://github.com/netdata/netdata/tree/master/collectors/statsd.plugin)<br/>netdata is a fully featured statsd server
* [Third Party Plugins](https://github.com/netdata/netdata/blob/master/doc/Third-Party-Plugins.md#third-party-plugins)<br/>netdata plugins distributed by third parties

**Binary Modules**
* [apps.plugin](https://github.com/netdata/netdata/tree/master/collectors/apps.plugin)
* [fping.plugin](https://github.com/netdata/netdata/tree/master/collectors/fping.plugin)
* [freeipmi.plugin](https://github.com/netdata/netdata/tree/master/collectors/freeipmi.plugin)

**Python Modules**
* [How to write new module](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin)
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
* [proxysql](https://github.com/netdata/netdata/tree/master/collectors/python.d.plugin/proxysql#proxysql)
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
* [General Info - node.d](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin)
* [named](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/named#named)
* [sma_webbox](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/sma_webbox#sma_webbox)
* [fronius](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/fronius#fronius)
* [stiebeleltron](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/stiebeleltron#stiebeleltron)
* [snmp](https://github.com/netdata/netdata/tree/master/collectors/node.d.plugin/snmp#snmp)

**BASH Modules**
* [General Info - charts.d](https://github.com/netdata/netdata/tree/master/collectors/charts.d.plugin#chartsdplugin)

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
* [REST API v1](https://github.com/netdata/netdata/tree/master/web/api#netdata-rest-api)
* [Receiving netdata metrics from shell scripts](https://github.com/netdata/netdata/tree/master/web/api#using-the-api-from-shell-scripts)

---

**Web Dashboards**
* [Overview](https://github.com/netdata/netdata/tree/master/web#web-dashboards-overview)
* [Custom Dashboards](https://github.com/netdata/netdata/tree/master/web/gui/custom#custom-dashboards)
* [Custom Dashboard with Confluence](https://github.com/netdata/netdata/tree/master/web/gui/confluence#atlassian-confluence-dashboards)
* [Chart Libraries](https://github.com/netdata/netdata/tree/master/web/gui/#netdata-agent-web-gui)

  Learn how to create dashboards with charts from one or more netdata servers!

---

**Running behind another web server**
* [Running behind nginx](https://github.com/netdata/netdata/blob/master/doc/Running-behind-nginx.md#netdata-via-nginx)
* [Running behind apache](https://github.com/netdata/netdata/blob/master/doc/Running-behind-apache.md#netdata-via-apaches-mod_proxy)
* [Running behind lighttpd](https://github.com/netdata/netdata/blob/master/doc/Running-behind-lighttpd.md#lighttpd-v14x)
* [Running behind caddy](https://github.com/netdata/netdata/blob/master/doc/Running-behind-caddy.md#netdata-via-caddy)

---

**Package Maintainers**
 * [Netdata Package Maintainers](https://github.com/netdata/netdata/tree/master/packaging/maintainers#package-maintainers)

---

**Donations**
 * [Donations netdata has received](https://github.com/netdata/netdata/blob/master/doc/Donations-netdata-has-received.md#donations-received)

---

**Blog**
* December, 2016

  **[Linux console tools, fail to report per process CPU usage properly](https://github.com/netdata/netdata/tree/master/collectors/apps.plugin#comparison-with-console-tools)**

* April, 2016

  **[[netdata v1.1.0 released]]**

  **[You should install QoS on all your servers](https://github.com/netdata/netdata/tree/master/collectors/tc.plugin#tcplugin)**
  (Linux QoS for humans)

  **[Monitor application bandwidth with Linux QoS](https://github.com/netdata/netdata/tree/master/collectors/tc.plugin#tcplugin)**
  (Good to do it, anyway)

  **[Monitoring SYNPROXY](https://github.com/netdata/netdata/blob/master/collectors/proc.plugin/README.md#linux-anti-ddos)**
  (Linux TCP Anti-DDoS)


* March, 2016

  **[Article: Introducing netdata](https://github.com/netdata/netdata/tree/master/README.md)**
  (the design principles of netdata)

