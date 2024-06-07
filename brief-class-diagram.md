```mermaid
classDiagram
    class Server {
        -config: Config
        -clients: list[Client]
        -router: Router
        +start()
        +stop()
        +acceptClient()
        +handleClient(client: Client)
    }
    Server o-- Config : uses
    Server o-- Client : manages
    Server o-- Router : uses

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
        -cgi_handler: CGIHandler
        +getPath() : str
        +getRoot() : str
        +getDefaultFile() : str
        +getCGIHandler() : CGIHandler
    }
    Location o-- CGIHandler : uses

    class CGIHandler {
        -script_path: str
        -path_translated: str
        -location: str
        +execute(request: Request) : Response
    }

    class Logger {
        -log_file: str
        +log(message: str)
    }
