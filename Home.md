# Helper Commands and Scripts

Get a bash session:
``` bash
$ docker exec -it <CONTAINER ID> bash
```

Create ten users:
```bash
for i in $(seq -f "user%02g" 1 10); 
    do htpasswd -b /etc/svn/svn-auth $i $i; 
    echo -n >> /etc/svn/svn-acl.conf; 
    echo "$i = rw" >> /etc/svn/svn-acl.conf;
done
```
