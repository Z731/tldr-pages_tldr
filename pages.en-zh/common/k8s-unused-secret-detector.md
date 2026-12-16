# k8s-unused-secret-detector

## English

> Command-line interface tool for detecting unused Kubernetes secrets.
> More information: <https://github.com/dtan4/k8s-unused-secret-detector>.

- Detect unused secrets:

`k8s-unused-secret-detector`

- Detect unused secrets in a specific namespace:

`k8s-unused-secret-detector -n {{namespace}}`

- Delete unused secrets in a specific namespace:

`k8s-unused-secret-detector -n {{namespace}} | kubectl delete secret -n {{namespace}}`
