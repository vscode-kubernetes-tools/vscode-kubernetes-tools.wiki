We want to enable other extensions to build on top of the Kubernetes extension, to leverage its infrastructure and features to offer Kubernetes-related features or to add things to the base extension.  Examples include:

* Support new sources for Create Cluster and Add Existing Cluster (e.g. adding GKE or EKS).
* Add new nodes to the Kubernetes tree view (e.g. service catalog) - though core k8s resources should probably be added to the base extension via PR.
* Commands specific to particular CRDs.
* Access to additional development and deployment tools, e.g. Skaffold.
* What else?

For the authors of other extensions to do this safely, we need to provide a stable, supported and well-documented API into the Kubernetes extension.  We also need to do it in a way that doesn't impede our ability to push the base extension forward, or that allows us to get an initial API out reasonably quickly and then build on that as we and our users discover new use cases.

The easiest way to stability and support is probably versioning of the API.  That is, other extensions should be able to code against a particular version of the API, and have confidence that:

* Any given version of the API will remain in place for a reasonable amount of time.
* They can detect if the user's version of the k8s extension is too old to support what they need, and degrade gracefully.  (And advise the user to upgrade to the latest release of the k8s extension; VS Code doesn't provide a way to express a minimum version of an extension dependency, so this is on us.)
* They can detect if we have withdrawn the version of the API that they were using, and degrade gracefully.  (E.g. advise the user to upgrade to the latest version of the consuming extension, or raise an issue.)

For example:

```
const k8sExtension = vscode.extensions.getExtension("ms-kubernetes-tools.vscode-kubernetes-tools");
if (k8sextension) {
    k8sextension.activate().then(e => {
        const k8sExtensionAPI = <k8sapi.v3>e.api("3.0");
        if (k8sExtensionAPI) {
            // program to v3 of the API
        } else if (k8sExtensionAPI === null) {
            // the user has a version of the k8s extension so new that it no longer supports
            // v3 of the API: warn the user and degrade gracefully
        } else /* undefined */ {  // yeah this is a bit ugh - in reality use two fields
            // the user has a version of the k8s extension so old that it doesn't support
            // v3 of the API: warn the user and degrade gracefully
        }
    } else {
        // advise user to install it
    }
}
```

Stability also implies API versions are contractual: therefore they must not be implementation details of the base extension.  I made this mistake with the Create Cluster extensibility point; let's not repeat it.  So we need clear interface definitions for each version of the API, well set off from the implementation part of the code, and each version of the API needs to translate its interface into the implementation.  This is more work but it's the only way to be stable without impeding our ability to evolve the internals.  For example we can create a `src/api` folder and stuff under there is considered immutable once shipped.  E.g.:

```
src
  apimodel
    api.1.0.ts    // immutable
    api.2.0.ts    // immutable
    api.2.1.ts    // immutable
  apiadapter
    apiadapter.1.ts
    apiadapter.2.ts
```

A broad disadvantage of this scheme is that it requires us to rev the _whole_ API every time we want to change something.  We could try to get fancy and have multiple APIs (e.g. cluster provider API, tree API, etc.) and the entry point would dispense separate (and separately versioned) API objects for these.  E.g. consumer would call `e.api('cluster-provider', '2.0')` to get v2 of the cluster provider API.  This might bite us on the bum if one API needs to refer to an interface from a different API.

I don't think we need to overengineer versioning (e.g. semver-style compatibility matrices) as I don't think we'll have that many consumers, nor a very broad API surface nor a large number of versions.  We just need to make sure that if a consumer requests a particular API version then we don't break them.

acs-engine also has a `vlabs` API version which is for work in progress that isn't guaranteed to be stable yet.  When they want to release an API, they snapshot `vlabs` at a suitable version number.  That would probably work well for us (we did something similar on Azure Batch too), as it would provide a way to provide a preview API for an extension author who wanted to offer something not covered by the existing API (and to gain feedback from the extension author before we stabilised the API).

### Telemetry

**Question:** Should we have telemetry for consumers requesting API versions, so we can get a sense for what API versions are in use?  (Obviously we would disclose this and respect the standard opt-out mechanism.)

## Adding commands to the tree

An extension can declaratively add commands to existing tree items (via package.json) if it knows the appropriate view and viewItem IDs.  It would be good to document our IDs so that third party extensions can do this.  However, this inflicts backward compatibility requirements on our IDs, which we can't necessarily honour, because if we need to change an ID then there's no way to say 'also things that refer to this other name, hook them up too.'  Not sure what to do about this.