### Step 1 - Bump the Terraform Provider Version

Edit Makefile:

```
export TERRAFORM_PROVIDER_VERSION ?= <new version>
export TERRAFORM_NATIVE_PROVIDER_BINARY ?= terraform-provider-ionoscloud_v<version_with_underscores>
```

Edit go.mod:

```
github.com/ionos-cloud/terraform-provider-ionoscloud/v6 <new version>
```

Then run `go mod tidy`

### Step 2 - Register the Resource's External Name

Open config/external_name.go:

```
"ionoscloud_your_new_resource": config.IdentifierFromProvider,
```

### Step 3 - Add a Resource Configurator

Find (or create) the relevant `config/cluster/<service>/config.go` file, and its mirror in `config/namespaced/<service>/config.go`

### Step 4 - Regenerate

```
make generate
```
### Step 5 - Set Up a Local Test Environment

```
kind create cluster --name crossplane-dev
helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace --wait
kubectl apply -f package/crds/          # your new CRDs
make run                                # runs the provider out-of-cluster
```
### Step 6 - Write a Hand-Crafted Example and validate End-to-End
Test the full lifecycle against the real API, not just that make generate succeeds:

- Create — apply the example, watch kubectl get <resource> --watch until SYNCED: True, READY: True
- Update — change a mutable field (check argumentDocs in config/provider-metadata.yaml for which fields say "Changing this forces a new resource" — avoid those), reapply, confirm the change lands both locally and in DCD/via the API
- Delete — via kubectl delete, confirm it's actually removed at the cloud provider, not just locally

### Step 7 - Create a PR and wait for approval and merge

Example: https://github.com/ionos-cloud/provider-upjet-ionoscloud/pull/65

### Step 8 - Release

After merge create a tag from the v2 branch

```
git pull
git tag vNEW_TAG
git push origin tag vNEW_TAG
```

- Wait for the github actions to complete in a successful manner. Example: https://github.com/ionos-cloud/provider-upjet-ionoscloud/actions/runs/29237883961
- Check the marketplace to see if the resource was added correctly. (https://marketplace.upbound.io/providers/ionos-cloud/provider-upjet-ionoscloud/latest)
- Go to releases on the main repo page and create a release. (https://github.com/ionos-cloud/provider-upjet-ionoscloud/releases)



