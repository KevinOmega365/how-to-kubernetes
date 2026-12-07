# Clean out kubectl config

Get rid of stale contexts|clusters

## View

``` bash
# List all contexts (shows context name, cluster, and authinfo/user)
kubectl config get-contexts

# List all clusters
kubectl config get-clusters

# View the full config structure (including user names)
kubectl config view
```

## Delete

``` bash
# 1. Delete the context
kubectl config delete-context <context-name>

# 2. Delete the cluster
kubectl config delete-cluster <cluster-name>

# 3. Delete the user credentials
kubectl config delete-user <user-name>
```

## Optional: Clean up in bulk

* Back up first. Before doing a major cleanup, copy your config file: cp ~/.kube/config ~/.kube/config.bak
* Edit manually. Because ~/.kube/config is a standard YAML file, you can open it in a text editor and delete the obsolete blocks under clusters:, contexts:, and users: directly.
