# Start elasticsearch:
./home/django/elasticsearch-2.4.3/bin/elasticsearch -Des.insecure.allow.root=true -d

# Stop elasticsearch:
jps | grep Elasticsearch  
outputs: `<pid> <unimportant stuff>  `   
kill -SIGTERM <pid>  