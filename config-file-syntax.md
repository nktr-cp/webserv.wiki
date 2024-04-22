# Syntax diagram

Visit [here](https://rr.red-dove.com/ui) to generate diagram

```
configfile ::= (server)+

server ::= '{' (location | port | host | servername | error | maxbody)+ '}'

location ::= 'URI' '{' (root | autoindex | methods | index | return | alias | maxbody)+ '}'

location ::= 'URI' '{' (methods | return | root | dirlst | index | extension)+ '}'

listen ::= 'listen' 'PORTNUMBER'

root ::= 'root' 'DIRNAME'

host ::= 'host' 'ADDRRESS'

servername ::= 'servername' 'NAME'

error ::= 'error' 'ERRORNUM' 'ERRORPAGE'

maxbody ::= 'maxbody' 'MAXBODYSIZE'

index ::= 'index' 'INDEXHTML'

dirlst ::= 'dirlst' ('on' | 'off')

methods ::= 'methods' '{GET, POST, DELETE}'

extension ::= 'extension' 'EXTENSION'

return ::= 'return' 'STATUSCODE' 'URL'
```