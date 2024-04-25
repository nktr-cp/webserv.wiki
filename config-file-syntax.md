# Syntax diagram

Visit [here](https://rr.red-dove.com/ui) to generate diagram

```
configfile ::= (server)+

server ::= '{' ((errorpage | maxbody | host | portnumber | servername)';')+ '}'

location ::= 'PATH' '{' ((methods | rootdir | autoindex | index | extensions | uploadpath | redirect)';')+ '}'

errorpage ::= 'errorpage' 'ERRORNUM' 'ERRORPAGE'

maxbody ::= 'maxbody' 'MAXBODYSIZE'

host ::= host 'IPADDRESS'

portnumber ::= 'listen' 'PORTNUMBER'

servername ::= 'servername' 'NAME'

methods ::= 'methods' '{GET, POST, DELETE}'

rootdir ::= 'root' 'DIRNAME'

autoindex ::= 'autoindex' ('on' | 'off')

index ::= 'index' 'FILENAME'

extensions ::= 'extension' ('EXTENSION')+

uploadpath ::= 'uploadpath' 'PATH'

redirect ::= 'redirect' 'PATH'
```