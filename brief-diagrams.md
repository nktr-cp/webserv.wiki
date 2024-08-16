classDiagram

```mermaid
classDiagram
    class Webserv {
        -vector<Server> servers
        +run()
        +parseConfig(string)
    }
    class Server {
        -int port
        -vector<string> server_names
        -map locations
        ...
        +parseConfig(string)
    }
    class Location {
        -string directory
        -int method
        ...
    }
    class Request {
        -string method
        -string host
        ...
        +parseHeader()
    }

    Webserv *-- Server : contains
    Server *-- Location : contains
    Webserv ..> Request : creates
```

sequenceDiagram
```mermaid
sequenceDiagram
    participant Main
    participant Webserv
    participant Server
    participant Request
    participant Client

    Main->>Webserv: create(configFile)
    Webserv->>Server: parseConfig()
    Server-->>Webserv: configured servers
    Webserv->>Webserv: run()
    
    loop Event Loop
        Client->>Webserv: HTTP Request
        Webserv->>Request: create()
        Request->>Request: parseHeader()
        Webserv->>Server: handleRequest(Request)
        Server->>Server: processRequest()
        Server-->>Webserv: Response
        Webserv-->>Client: HTTP Response
    end
```