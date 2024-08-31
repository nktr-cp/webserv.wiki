classDiagram

```mermaid
classDiagram

class Config {
  -vector~ServerConfig~ serverConfigs_
  +Config(string filename)
  +vector~ServerConfig~ getServerConfigs() const
  -void parse()
}

class ServerConfig {
  -vector~Location~ locations_
  -string host_
  -string port_
  +void setHost(const string &)
  +void setPort(const string &)
  +const vector~Location~ &getLocations() const
  +const string &getHost() const
  +const string &getPort() const
}

class Location {
  -string name_
  -string root_
  -bool autoindex_
  +void setName(const string&)
  +void setRoot(const string&)
  +void setAutoindex(bool)
  +const string& getName() const
  +const string& getRoot() const
  +bool isAutoIndex() const
}

class HttpRequest {
  -HttpMethod method_
  -string uri_
  -dict headers_
  +HttpRequest(const char* raw_request)
  +HttpMethod getMethod() const
  +const string& getUri() const
  +const dict& getHeader() const
}

class HttpResponse {
  -HttpStatus status_
  -dict headers_
  +HttpResponse()
  +void setStatus(HttpStatus status)
  +void setHeader(const string &key, const string &value)
  +string encode() const
}

class RequestHandler {
  -HttpRequest* request_
  -HttpResponse* response_
  -const Location* location_
  +RequestHandler(HttpRequest &request, HttpResponse &response, ServerConfig &config)
  +void process()
  -void handleStaticGet()
  -void handleStaticPost()
  -void handleStaticDelete()
}

class Server {
  -vector~ServerConfig~ config_
  -SessionManager sessionManager_
  -int server_fd_
  +Server(vector~ServerConfig~ config)
  +void createSocket()
  +void handleRequest(HttpRequest& request, HttpResponse& response)
}

class Webserv {
  -vector~Server~ servers_
  +Webserv(const string &configFile)
  +void run()
}

class SessionManager {
  -map~string, Session~ sessions_
  +SessionManager()
  +Session* createSession()
  +Session* getSession(const string& sessionId)
  +void removeSession(const string& sessionId)
  +void setSessionInfo(HttpRequest& request, HttpResponse& response)
}

class Session {
  -string id
  -unsigned int numAccesses
  -time_t lastAccessed
  +Session(const string& sessionId)
}

Config --> ServerConfig
ServerConfig --> Location
RequestHandler --> HttpRequest
RequestHandler --> HttpResponse
RequestHandler --> Location
Webserv --> Server
Server --> ServerConfig
Server --> SessionManager
SessionManager --> Session

```

sequenceDiagram
```mermaid
sequenceDiagram
    participant Client
    participant Webserv
    participant Server
    participant SessionManager
    participant RequestHandler
    participant HttpRequest
    participant HttpResponse

    Webserv ->> Server: Create Server Sockets
    Server ->> Server: createSocket()
    
    loop Wait for Client Request
        Client ->> Server: Send HTTP Request
        Server ->> SessionManager: Check/Create Session
        Server ->> RequestHandler: Handle Request

        RequestHandler ->> HttpRequest: Parse Request
        HttpRequest ->> RequestHandler: Return Parsed Data

        RequestHandler ->> HttpResponse: Generate Response
        HttpResponse ->> RequestHandler: Return Response

        RequestHandler ->> Server: Send Response
        Server ->> Client: Return HTTP Response
    end

```