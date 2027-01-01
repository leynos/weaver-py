# weaver

Example package generated from this Copier template.

## YAML and workflow linting

`make lint` runs `make yamllint`, which lints every tracked YAML file strictly,
and `make actionlint`. `.yamllint.yml` extends the estate base in
`.yamllint-estate.yml`. CI installs both tools with the shared
`install-yaml-lint` action.
