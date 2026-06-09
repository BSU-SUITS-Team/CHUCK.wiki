# The minimum to get started

## Git

### What is version control

[Version control](https://en.wikipedia.org/wiki/Version_control) on wikipedia has a much larger and thorough description. For our uses it is a way that we can make sure we have known good states to go back to if we need to find the latest working build. It also means we can use github to track issues and bugs. Lastly, we can make it so that people don't push changes to the main branch and instead the only happens once another person checks that it will be a working build. 

## How to get started 

* [Installation guide](https://github.com/git-guides/install-git)
* [Getting started guide](https://docs.github.com/en/get-started/quickstart)
I would strongly recommend doing the "Hello world" to "Github Flow" on a repo (repository) you create for youself to get some practice. The section on "Contributing to projects" is what we will be doing for this project
* Fork our Repo
* Clone your fork of our repo

## Unity

* [Installation guide](https://unity.com/download)
* Use Unity hub to find our unity project and install `Unity 2022.3.9f1 LTS`.

## Docker

* [Installation guide for docker engine](https://docs.docker.com/engine/install/)
* [Installation guide for docker compose plugin](https://docs.docker.com/compose/install/linux/)

We have a the beginnings of the telemetry server that is a dockerized set of services. You can use docker compose to run them. [Using docker compose](https://docs.docker.com/get-started/08_using_compose/)

## Code Editor

Any code editor should work, including visual studio that unity installs. If you want a different editor, [VSCode](https://code.visualstudio.com/docs/?dv=win64user) is relatively easy to use and integrate with unity.

## NodeJS

For frontend development, install [NodeJS 20.9.0](https://nodejs.org/en/)

## Putting it all together

* Start Docker Services
    * Navigate to `ARSIS-Telemetry-GroundControl` folder in a terminal
    * run `docker compose up` or `docker-compose up` depending on if you installed the docker compose plugin or stand alone script
*  Start Unity Project 
    * Use unity hub to find project folder 
    * Launch project
    * Click play button
* Check that the docker services have output showing that the api is being polled

## Build to the HoloLens 2 in Unity

You can check the guide [here](https://github.com/BSU-SUITS-Team/CHUCK/wiki/Building-to-the-HoloLens-2-In-Unity) for more information on building to the HoloLens 2 from within Unity.

# Resources (work-in-progress)
_Feel free to add anything useful_

## Unity:
- Docs: https://docs.unity3d.com/2023.3/Documentation/Manual/index.html
- Some tutorials:
  - Unity Resources: https://learn.unity.com/ 
  - Youtube Channels: 
    - https://www.youtube.com/@Brackeys 
    - https://www.youtube.com/@SebastianLague 

## SvelteKit:
- Docs: https://kit.svelte.dev/docs/introduction
- Tutorial: https://learn.svelte.dev/tutorial/welcome-to-svelte 

## Python:
- Python Docs: https://docs.python.org/3/
- FastApi Docs: https://fastapi.tiangolo.com/learn/ 