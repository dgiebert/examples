# Example Deployment of SUSE Security 6

## Python/Flask application using a Redis database
Thanks you https://github.com/docker/awesome-compose for providing the example application!

Conversion from Docker Compose to Kubernetes Manifests is done using [kompose](https://github.com/kubernetes/kompose)
All available labels can be found [here](https://kompose.io/user-guide/#labels)

```sh
$ cd app
$ kompose convert -o k8s
```

Deployment can then be done directly via `kubectl apply -f k8s -n example` or fleet (check `fleet/example.yaml` for more details)
to use kubectl download and export the Kubeconfig [docs](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/manage-clusters/access-clusters/use-kubectl-and-kubeconfig)

## Components
All components are taken from: https://apps.rancher.io/
1. Cert-Manager & Cert-Manager CSI Driver
1. Cloudnative PG
1. SUSE Security Admission Controller: https://documentation.suse.com/cloudnative/admission-controller/latest/en/introduction.html
1. SUSE Security Vulnerabilty Scanner: https://documentation.suse.com/cloudnative/vulnerability-scanner/latest/en/introduction.html
1. SUSE Security Runtime Enforcer: https://documentation.suse.com/cloudnative/runtime-enforcer/latest/en/introduction.html
