## Pre-Requirements

* configure your nginx webserver for syslog using a custom log format (see below)
* setup a mongodb instance
* download a geoip2 database if you want to translate source ip addresses to geo location

## Requirements

* Java 1.8+ runtime
* nginx webserver
* mongo database
* (optional) geoip2 database

## Installation

* download and unzip the installation package [nginxlive-1.0.0.zip](https://github.com/zyclonite/nginxlive/releases/download/v1.0.0/nginxlive-1.0.0.zip)
* edit the config.json file to your needs
* start the application with `./run.sh`
* or via docker with `docker run -d --name nginxlive -p 5140:5140/udp -p 5141:5141 -v /<path>/config.json:/opt/config.json zyclonite/nginxlive`
* if you run your mongodb instance in a container as well, you may link it to nginxlive with `--link mongo:mongo`

## Configuration

### http

_host_ - bind ip for the webservice listener (default: 0.0.0.0)

_port_ - port to listen on (default: 5141)

### syslog

_host_ - bind ip for the syslog listener (default: 0.0.0.0)

_port_ - port to listen on (default: 5140)

### mongo

_connection_string_ - mongodb connection string (default: mongodb://localhost:27017)

_db_name_ - mongodb database name (default: nginxlive)

_address_ - internal eventbus address used to communicate with the mongo client

### mmdb

_enabled_ - enabled geoip2 lookup (default: false)

_database_ - path to the geoip2 database (default: ./GeoIP2-City.mmdb)

## nginx logging configuration
### nginx log config
    http {
        log_format  json  '{"remoteAddr":"$remote_addr","remoteUser":"$remote_user",'
                          '"time":"$time_iso8601","requestURI":"$request_uri",'
                          '"queryString":"$query_string","requestMethod":"$request_method",'
                          '"scheme":"$scheme","serverProtocol":"$server_protocol",'
                          '"contentType":"$sent_http_content_type","status":$status,'
                          '"bodyBytesSent":$body_bytes_sent,"httpReferer":"$http_referer",'
                          '"httpUserAgent":"$http_user_agent","httpXForwardedFor":"$http_x_forwarded_for",'
                          '"host":"$host","bytesSent":"$bytes_sent",'
                          '"requestTime":"$request_time","serverName":"$server_name",'
                          '"serverAddr":"$server_addr","serverPort":"$server_port",'
                          '"hostname":"$hostname","requestLength":"$request_length",'
                          '"proxyHost":"$proxy_host","proxyPort":"$proxy_port",'
                          '"uri":"$uri","nginxVersion":"$nginx_version"}';

        access_log  syslog:server=127.0.0.1:5140,tag=nginxjson json;
    }

## Nginx proxy config

you can run your instance behind a webserver as well

### example configuration

    server {
        listen 80;
        server_name nginxlive.domain.tld;

        location /nginxlive/ {
                proxy_pass http://127.0.0.1:5141/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header Host $server_name:$server_port;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }
    }
