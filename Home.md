% kubectl -n airflow exec deploy/sleep -- curl -sv http://httpbin:8000/get
* Host httpbin:8000 was resolved.
* IPv6: (none)
* IPv4: <1>
*   Trying <1>:8000...
* Established connection to httpbin (<1> port 8000) from <2> port 43444
* using HTTP/1.x
> GET /get HTTP/1.1
> Host: httpbin:8000
> User-Agent: curl/8.16.0
> Accept: */*
>
* Request completely sent off
* Recv failure: Connection reset by peer
* closing connection #0
command terminated with exit code 56