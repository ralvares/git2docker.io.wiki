Welcome to the git2docker.io wiki!
 
This Version just deploy a simple application to GiantSwarm.io.

For Testing:

Create a File swarm.json:

> {
    "app_name": "helloworld",
    "services": [
        {
            "service_name": "helloworld-service",
            "components": [
                {
                    "component_name": "helloworld-component",
                    "image": "python:3",
                    "args": ["sh", "-c", "echo \"Hello from Giant Swarm. \\o/\" > index.html && python -u -m http.server"],
                    "ports": [8000],
                    "domains": {"helloworld-git2docker.gigantic.io": 8000}
                }
            ]
        }
    ]
}


{
    "app_name": "helloworld",
    "services": [
        {
            "service_name": "helloworld-service",
            "components": [
                {
                    "component_name": "helloworld-component",
                    "image": "python:3",
                    "args": ["sh", "-c", "echo \"Hello from Giant Swarm. \\o/\" > index.html && python -u -m http.server"],
                    "ports": [8000],
                    "domains": {"helloworld-git2docker.gigantic.io": 8000}
                }
            ]
        }
    ]
}

Create a File swarm.conf With:

login=user
password=xxxxx
mail=user@mail.com
state=build
ports=8080
name=helloworld

And Run git2docker.io 

This is a simple binary to integrate with a Git Server.