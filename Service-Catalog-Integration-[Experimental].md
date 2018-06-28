### Prerequisites: 
* A Kubernetes 1.9 (or above) cluster with the Kubernetes Service Catalog [installed](https://svc-cat.io/docs/install/).
* The Open Service Broker for Azure installed and configured on your Kubernetes cluster. See [osba.sh](https://osba.sh) or the [github repository](https://github.com/Azure/open-service-broker-azure) for more details.
* The [Service Catalog command line tool](https://svc-cat.io/docs/install/#installing-the-service-catalog-cli) installed and accessible on your path

### Instructions:

1. Download the experimental extension package: https://www.dropbox.com/s/8cg2zknzv5pyxuy/vscode-kubernetes-tools-6.6.6.vsix?dl=0

2. Side load the extension from the downloaded VSIX:
* From the terminal: Run `code –install-extension /path/to/vs-code-kubernetes-tools-6.6.6.vsix`
* From the Visual Studio Code command palette (Ctrl/Command - Shift - P) : `Extensions: Install from VSIX...`, and select the `vsix package`. 
 
3. Make sure to have the custom draft pack-repo added to draft. This can be added by running `draft pack-repo add https://github.com/bnookala/draft`
 
4. You can use the node examples in the draft repository to test out service catalog integration:

```
git clone github.com/Azure/draft
cd ./draft/examples/example-nodejs
draft create --pack github.com/bnookala/draft/packs/javascript-svcat
```

6. Open the example-nodejs directory in Visual Studio Code, right click the `charts` directory to begin interacting with the Kubernetes extension with Service Catalog integration.