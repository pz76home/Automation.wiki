Get AWX token

`awx login --conf.host http://127.0.0.1 --conf.username admin --conf.password <password>`


Change AWX proxy settings using a token

`
awx --conf.host http://127.0.0.1 --conf.token <token> modify AWX_TASK_ENV '{
"HOME": "/var/lib/awx",
"http_proxy": "http://192.168.0.1:3128/",
"https_proxy": "http://192.168.0.1:3128/",
"no_proxy": "127.0.0.1,localhost,192.168.0.0/24,.example.com"
}'
`
