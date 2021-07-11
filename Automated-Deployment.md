# Automated Deployment
The last step in the process of updating the content of our website is the automated deployment. Our CI/CD pipeline is Github actions and so, we have written a github action workflow that can be manually triggered either directly from github website or by using a POST request to the appropriate endpoint.

## Understanding the script:
 - The script starts with, 
```yaml
name: Build and Deploy
on:
  workflow_dispatch

permissions:
  actions: write

jobs:
  Build-Deploy:
    runs-on: ubuntu-latest
    steps:
```
"Build and Deploy" is the name of this workflow and it is triggered via a workflow_dispatch. This means that the workflow only runs if manually triggered. Github actions also provides many automatic triggers like on push or on branch created etc. The permissions section instructs that only a user with the write access can trigger this workflow. Each workflow can have multiple jobs that can be run and each job can be configured to run on a certain OS using the runs-on parameter. The commands to be executed in a given job are specified in the steps section. We will examine the various steps involved in this job below.

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v1
  with:
    node-version: '16'

- name: Install dependencies
  run: npm ci

- name: Gatsby Cli installation
  run: npm install -g gatsby-cli
```
These steps deal with the setup of the environment to run our build process. So we install a NodeJS runtime, install Gatsby and import all the dependencies of our project.

```yaml
- name: Clear existing build and cache
  run: gatsby clean
      
- name: Gatsby Build
  run: gatsby build

- name: Zipping the build folder
  run: |
    cd public
    zip -r public.zip *
    mv public.zip ../
```
After installing all the required dependencies, we run Gatsby build, which queries the cloud firestore, gets the latest page data and builds the static pages, JS bundles and the CSS assets. Finally we zip the output files so that they are easily transferable.

```yaml
- name: VPN setup
  run: |
    sudo apt-get update
    sudo apt install wireguard resolvconf

- name: Key setup
  run: |
    sudo mkdir -p /etc/wireguard/keys
    sudo touch publickey privatekey wg0.conf trial.txt
    echo ${{ secrets.VPN_KEY_PUB }} | sudo tee publickey
    echo ${{ secrets.VPN_KEY_PRI }} | sudo tee privatekey
    echo -e ${{ secrets.VPN_CONF }} | sudo tee wg0.conf

- name: Move configs
  run: |
    sudo mv publickey /etc/wireguard/keys/
    sudo mv privatekey /etc/wireguard/keys/
    sudo mv wg0.conf /etc/wireguard/
      
- name: Start VPN
  run: sudo wg-quick up wg0
```
Once the pages are built and zipped, we need to deploy them to the IITH servers. But in order to access the IITH server via SSH, one needs to be in the intranet. For this purpose, we use a VPN connection to connect to the server. The above steps describe the VPN setup process.

```yaml
- name: Secure transfer of build files to server
  uses: appleboy/scp-action@master
    with:
      host: ${{ secrets.REMOTE_IP }}
      username: ${{ secrets.REMOTE_USER }}
      password: ${{ secrets.REMOTE_PSWD }}
      port: ${{ secrets.REMOTE_PORT }}
      source: "public.zip"
      target: "deployment"

- name: Unzip and deploy changes on server
  uses: appleboy/ssh-action@master
    with:
      host: ${{ secrets.REMOTE_IP }}
      username: ${{ secrets.REMOTE_USER }}
      password: ${{ secrets.REMOTE_PSWD }}
      port: ${{ secrets.REMOTE_PORT }}
      script: | 
        cd deployment
        mv public.zip ../
        cd ..
        rm -r deployment
        shopt -s extglob
        rm -r -v !("oldsite"|"liar"|"public.zip"|"images"|"pdfs")
        unzip -o public.zip
```
Finally once we are connected to the server, we can securely transfer the new files to server, remove the existing files and extract the new files to the server. With this, the deployment is done and changes should successfully reflect in the website!