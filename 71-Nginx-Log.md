有时候为了找出某些响应时间较长的请求，可以添加 $upstream_response_time - $request_time 这两个参数。

$request_time和$upstream_response_time之间差别：
$request_time包含了用户数据接收时间，而真正程序的响应时间应该用$upstream_response_time
所以如果用户网络较差，或者传递数据较大时，$request_time会比$upstream_response_time大很多

log_format duration '$remote_addr - $remote_user [$time_local] '
    '$upstream_response_time - $request_time "$request" '
    '$status $body_bytes_sent "$http_referer" '
    '"$http_user_agent" "$http_x_forwarded_for"';
