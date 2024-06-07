ClassDiagram
```mermaid
classDiagram
    class Server {
        -config: Config
        -clients: list[Client]
        -router: Router
        -cache: Cache
        -io_manager: IOManager
        +start()
        +stop()
        +acceptClient()
        +handleClient(client: Client)
    }
    Server o-- Config : uses
    Server o-- Client : manages
    Server o-- Router : uses
    Server o-- Cache : uses
    Server o-- IOManager : uses

    class Client {
        -socket: int
        -request: Request
        -response: Response
        +readRequest()
        +sendResponse()
        +close()
    }
    Client o-- Request : uses
    Client o-- Response : uses

    class Request {
        -method: str
        -path: str
        -headers: dict
        -body: str
        +parse(raw_request: str)
    }

    class Response {
        -status_code: int
        -headers: dict
        -body: str
        +construct()
    }

    class Config {
        -settings: dict
        +load(file_path: str)
        +get(setting_name: str)
    }

    class Router {
        -routes: list[Route]
        +findRoute(path: str) : Route
    }
    Router o-- Route : manages

    class Route {
        -path: str
        -methods: list[str]
        -handler: function
        -location: Location
        +handle(request: Request) : Response
    }
    Route o-- Location : contains

    class Location {
        -path: str
        -root: str
        -default_file: str
        +getPath() : str
        +getRoot() : str
        +getDefaultFile() : str
    }

    class CGIHandler {
        -script_path: str
        -path_translated: str
        -location: Location
        +execute(request: Request) : Response
    }
    CGIHandler o-- Location : uses

    class Cache {
        -cache_data: dict
        +get(key: str) : Response
        +set(key: str, response: Response)
    }

    class Logger {
        -log_file: str
        +log(message: str)
    }

    class IOManager {
        -file_descriptors: list[int]
        +monitor()
        +addDescriptor(fd: int)
        +removeDescriptor(fd: int)
    }


```

SequenceDiagram
```mermaid
sequenceDiagram
    Client->>+Server: sendRequest()
    Server->>+Router: findRoute(request.path)
    Router->>Router: locate Route object
    Router-->>-Server: return Route
    Server->>+Route: handle(request)
    Route->>+CGIHandler: execute(request)
    CGIHandler->>+Location: getPath(), getRoot(), getDefaultFile()
    Location-->>-CGIHandler: return path, root, defaultFile
    CGIHandler-->>-Route: return Response
    Route-->>-Server: return Response
    Server-->>-Client: sendResponse(response)
```