
## Questions

1. How to display the IOPS of an S3 user in the past 24 hours?
2. How to display the download traffic of a specified bucket?

## Solutions 


the log format of yig is:
```
{time_local} {request_uri} {request_id} {operation} {host_name} {bucket_name} {object_name} {object_size {requester_id} {project_id} {remote_addr} {http_x_real_ip} {request_length} {server_cost}
{request_time} {http_status} {error_code} {body_bytes_sent} "{http_referer}" "{http_user_agent}"
```
It looks like apache's combined format log, it has "{http_referfer}, {http_status}, {error_code} .. "which are the same with apache's log. Except the standard log element, Yig also print {bucket_name}, {requester_id}. The elements will help us to calculate how many bytes transfered in this bucket.

Answer to question 1:

Accumulate the counts for each {request_id} for the last 24 hours, we can get this answer.

Answer to question 2:

Accumulate the value {body_bytes_sent} for each bucket. we could know the download traffic.


### Big Data Solution

Just push the access log to [kafka](https://kafka.apache.org/) using [filebeat](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-input-log.html) or [fluent](https://github.com/fluent/fluent-plugin-kafka), and ask the big data team to do
the math above. 

### Prometheus + mtail solution

[Prometheus](https://prometheus.io/) is a well-known open-source monitor solution. it supports 3 metric types.

+ Counter
+ Gauge
+ Histogram

From Prometheus' doc, "A counter is a cumulative metric that represents a single monotonically increasing counter whose value can only increase or be reset to zero on restart. For example, you can use a counter to represent the number of requests served, tasks completed, or errors"

The iops and traffic bytes both are counter.  We could first convert the access log to "prometheus instrumentation" and exported it to Prometheus.


[mtail](https://github.com/google/mtail) is such a tool that transfers access log into prometheus.

Mtail firstly read each line of the access log, and parses into fields according to mtail script, then export all
the metrics to promethues.

A working mtail script of yig is in ```mtail/yig-combine.mtail```. The script is quite self-explained.

```

hidden text internal

#IOPS of each bucket
counter yig_http_request_total by bucket_name, bucket_owner, method, is_private_subnet as "nginx_http_response_count_total" 

#transfered bytes of each bucket
counter yig_http_request_total_bytes by bucket_name, bucket_owner, method, is_private_subnet as "nginx_http_response_size_bytes" 


/(?P<time_local>\[\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}\]) / +
/(?P<request_method>[A-Z]+) (?P<request_url>\S+) (?P<http_version>HTTP\/[0-9\.]+) / +
/(?P<request_id>\S+) / +
/(?P<operation>\S+) / +
/(?P<host_name>\S+) / +
/(?P<bucket_name>\S+) / +
/(?P<object_name>\S+) / +
/(?P<object_size>\S+) / +
/(?P<requester_id>\S+) / +
/(?P<project_id>\S+) / +
/(?P<remote_addr>[0-9A-Za-z\.\-:]+) / +
/(?P<http_x_real_ip>\S+) / +
/(?P<request_length>\d+) / +
/(?P<server_cost>\S+) / +
/(?P<request_time>\d+) / +
/(?P<http_status>\d{3}) / +
/(?P<error_code>\S+) / +
/(?P<body_bytes_sent>\d+) / +
/"(?P<http_referer>\S+)" / +
/"(?P<http_user_agent>[[:print:]]+)"/ {
  $host_name =~ /internal/ {
    internal = "y"
  } else {
    internal = "n"
  }
  yig_http_request_total[$bucket_name][$project_id][$request_method][internal]++
  yig_http_request_total_bytes[$bucket_name][$project_id][$request_method][internal]+=$body_bytes_sent + $request_length
}
```
The long regex pattern parses the yig's access log. Then the matching block below shows how to accumulate body_bytes_sent into a counter named ```yig_http_request_total_bytes```. Thanks to mtail's powerfull language,
the counter could have an alias "nginx_http_response_count_total"

#### mtail usage

mtail does not require no more than ```yig-combine.mtail```

The ```yig-combine.mtail``` must be in the current directory, and run:

```
./mtail --progs . --logs ../yig/access.log
```

Use any browser you like to ```http://localhost:3903/metrics```, and make some S3 put/get.

you would see some metrics below.

```
# HELP nginx_http_response_count_total defined at yig-combine.mtail:2:9-30
# TYPE nginx_http_response_count_total counter
nginx_http_response_count_total{bucket_name="test",bucket_owner="hehehehe",is_private_subnet="n",method="PUT",prog="yig-combine.mtail"} 1
# HELP nginx_http_response_size_bytes defined at yig-combine.mtail:3:9-36
# TYPE nginx_http_response_size_bytes counter
nginx_http_response_size_bytes{bucket_name="test",bucket_owner="hehehehe",is_private_subnet="n",method="PUT",prog="yig-combine.mtail"} 3592
```
and then configure promethues to scrape this mtail exporter.

#### promethesus querys


Suppose we want knowing the traffic of bucket "new" in the last 24 hours.

prometheus returns one value, query:
```
increase(nginx_http_response_size_bytes{bucket_name=”{bucket_name}”,method=”GET”}[24h])
```
but you should notice that the returned value is not an integer.  It's because the prometheus does not provide *accurate* data, it just calculates data that are good enough for display. you can not rely on the this data for billing


Suppose we want to draw a line about traffic changes of bucket "new"

```
rate(nginx_http_response_size_bytes{bucket_name=”{bucket_name}”,method=”GET”}[5m])
```
prometheus returns a vector of (timestamp, value), you could use any tools to plot that.










