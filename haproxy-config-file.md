frontend http  
    bind *:80  
    mode http  
    default_backend http_back  
 
backend http_back  
    balance roundrobin  
    server web02-james 10.0.5.100:80 check  
    server web02-james 10.0.5.101:80 check  