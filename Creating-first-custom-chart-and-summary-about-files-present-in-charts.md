assume you want to create your own custom chart rather than using existing charts on repository then we can make use of `helm` create command 

```
helm create my_chartname
```

when we execute above command it will create folder with name `my_chartname` and the folder my_chartname contains all standard files like template folder, NOTES.txt, values.yaml and many more. 

```
my_chartname/
  Chart.yaml          # A YAML file containing information about the chart
  LICENSE             # OPTIONAL: A plain text file containing the license for the chart
  README.md           # OPTIONAL: A human-readable README file
  values.yaml         # The default configuration values for this chart
  values.schema.json  # OPTIONAL: A JSON Schema for imposing a structure on the values.yaml file
  charts/             # A directory containing any charts upon which this chart depends.
  crds/               # Custom Resource Definitions
  templates/          # A directory of templates that, when combined with values,
                      # will generate valid Kubernetes manifest files.
  templates/NOTES.txt # OPTIONAL: A plain text file containing short usage notes

```