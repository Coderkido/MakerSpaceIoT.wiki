# NODE-RED 
_Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways._

We will be using Node-Red for many of our workshops, as it is a fantastic prototyping tool and can handle a large amount of data, making it also suitable for some production applications. If you have any issues installing Node-Red on your device, our details are in the Readme.md, [contact us!](https://github.com/Coderkido/MakerSpaceIoT)

## Windows Installation (With Build Tools):
 `https://nodered.org/docs/platforms/windows`

A windows install is generally not ideal. You should try Linux 😁 

Summary: 

1. Install Node.JS LTS, with default settings: `https://nodejs.org/en/` (USE LTS VERSION)
2. Confirm you have at least Node version 8: In CMD Prompt type `node -v` 
3. In Administrative Command Prompt, run `npm install -g --unsafe-perm node-red`
4. **(Do not do during Workshop, best to do later)** In Administrative Command Prompt, run `npm install --global --production --add-python-to-path windows-build-tools` (This may take some time to install due to Visual Studio Build Tools) 
5. Test Installation, In Administrative Command Prompt, run `node-red`, accept any Windows Firewall pop-ups, then in your favourite browser navigate to `localhost:1880`

## Linux/Mac Installation:
 `https://nodered.org/docs/getting-started/installation`

Summary: 

1. Install Node.JS LTS, `https://nodejs.org/en/download/package-manager/`  (USE LTS VERSION)
2. Confirm you have at least Node version 8 `node -v` 
3. Run, `sudo npm install -g --unsafe-perm node-red` 
4. Test Installation, run `node-red`, then in your favourite browser navigate to `localhost:1880`

## Additional Flows you need to install:

Read: `https://nodered.org/docs/getting-started/adding-nodes` 

