# Develop and Deploy a FastAPI Application in Okteto

This is an example of a [FastAPI](https://github.com/tiangolo/fastapi) application packaged as a [Helm chart](https://helm.sh) and deployed with [Okteto](https://www.okteto.com).

Follow along in the tutorial: [Developing and Deploying a Helm Chart Application in Okteto](https://www.okteto.com/docs/tutorials/developing-a-helm-chart-app-in-okteto/).

## Quick start

```console
okteto deploy
```

This builds the application image, pushes it to the Okteto Registry, and installs the Helm chart in your namespace.

To develop on the deployed application:

```console
okteto up recipe-app
```

Then, inside the development container, start the application:

```console
python3 main.py
```

> The `default` branch of this repository contains the tutorial's starting point (application code and Dockerfile only); `main` contains the finished state with the Helm chart and Okteto Manifest.
