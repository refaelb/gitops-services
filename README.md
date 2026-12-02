# gitops-services

Services repo of the GitOps demo (example content).

```
services/<platform>/<system>/<service>/
  base/app.yaml            chart, environments, namespace
  base/values.yaml         default values
  environments/<env>/      values per environment (developers edit only this)
```

`global-nonprod.yaml` and `global-prod.yaml` sit at the system level.
Namespaces, charts and the ApplicationSets live in the `gitops-infra` repo.
