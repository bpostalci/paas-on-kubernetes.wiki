
### Dependencies

Before starting you need to install 'crc', 'oc' and 'kubectl' tools to your operating system.

### Starting OpenShift cluster

    crc start --memory 16384

### Enable crc environment

    eval $(crc oc-env)

### Login

    oc login -u developer https://api.crc.testing:6443

### Create a new project (Kubernetes namespace)

    oc new-project swe599-demo

### Start OpenShift console (Web UI)

    crc console

### Login console 

    username: developer
    password: developer

<img width="1876" alt="Screen Shot 2023-01-07 at 18 57 47" src="https://user-images.githubusercontent.com/13809967/211159560-1837d7b0-969a-4a25-bfd7-c4cb63141480.png">

### Import YAML

Select "+Add" from the left panel and click "Import YAML"

<img width="1876" alt="Screen Shot 2023-01-07 at 19 01 45" src="https://user-images.githubusercontent.com/13809967/211159668-1f7a3db6-2413-42cc-9501-48a40ea287ba.png">

### Import html-operations-configmap.yaml

File: https://github.com/bpostalci/paas-on-kubernetes/blob/master/html-operations-configmap.yaml

Import  html-operations-configmap.yaml file and click "create" button

<img width="1876" alt="Screen Shot 2023-01-07 at 19 03 38" src="https://user-images.githubusercontent.com/13809967/211159739-4302db6c-f256-4e86-908d-3f0fea0e8068.png">

### Import html-operations-secret.yaml

File: https://github.com/bpostalci/paas-on-kubernetes/blob/master/html-operations-secret.yaml

Again Select "+Add" from the left panel and click "Import YAML"
Import  html-operations-secret.yaml file and click "create" button

<img width="1876" alt="Screen Shot 2023-01-07 at 19 05 36" src="https://user-images.githubusercontent.com/13809967/211159805-96b95bf7-505f-4bf8-b643-c3c6d9791c5c.png">

### Import html-beautifier.yaml

File: https://github.com/bpostalci/paas-on-kubernetes/blob/master/openshift-deployments/html-beautifier.yaml

Again Select "+Add" from the left panel and click "Import YAML"
Import  html-beautifier.yaml file and click "create" button

<img width="1876" alt="Screen Shot 2023-01-07 at 19 07 40" src="https://user-images.githubusercontent.com/13809967/211159894-738192af-4432-48c2-842b-999018ba1b4c.png">

### Import html-syntax-checker.yaml

File: https://github.com/bpostalci/paas-on-kubernetes/blob/master/openshift-deployments/html-syntax-checker.yaml

Again Select "+Add" from the left panel and click "Import YAML"
Import  html-syntax-checker.yaml file and click "create" button

<img width="1876" alt="Screen Shot 2023-01-07 at 19 11 07" src="https://user-images.githubusercontent.com/13809967/211160035-2e594bbe-57d2-493d-961e-606f49cfcb2a.png">

### Import html-operations.yaml

File: https://github.com/bpostalci/paas-on-kubernetes/blob/master/openshift-deployments/html-operations.yaml

Again Select "+Add" from the left panel and click "Import YAML"
Import  html-operations.yaml file and click "create" button

<img width="1876" alt="Screen Shot 2023-01-07 at 19 12 16" src="https://user-images.githubusercontent.com/13809967/211160065-66f90128-1101-489c-a5a8-1e173f3aa3ac.png">

### Create a route

Select "Project" from the left panel
Scroll and find "Inventory" section and click on "Routes"

<img width="1876" alt="Screen Shot 2023-01-07 at 19 17 13" src="https://user-images.githubusercontent.com/13809967/211160297-752aacae-af2c-4041-89f3-0cff99a3a7bd.png">

After selecting "Routes", click on the "Create Route" button on the right corner

<img width="1910" alt="Screen Shot 2023-01-07 at 19 17 55" src="https://user-images.githubusercontent.com/13809967/211160318-1c5be5a3-ce30-4679-8437-426bfe448a48.png">

Give name "html-operations" to route
Select "html-operations-service" from the "Service" dropdown
Select "8080 -> 8080 (TCP)" from the "Target port" dropdown
And click "Create" button

<img width="1910" alt="Screen Shot 2023-01-07 at 19 20 33" src="https://user-images.githubusercontent.com/13809967/211160431-aac42488-d693-4d9d-98f7-26c0902845c4.png">

You can use "Location" created for the application for sending requests to endpoints

<img width="1910" alt="Screen Shot 2023-01-07 at 19 21 35" src="https://user-images.githubusercontent.com/13809967/211160472-b3b54af7-4773-4d9d-8a36-9e05d24f342e.png">

### Inspect topology

Select "Topology" from the left panel
You can see the topology with 3 deployments.

<img width="1876" alt="Screen Shot 2023-01-07 at 19 13 00" src="https://user-images.githubusercontent.com/13809967/211160096-dfa816cd-abca-4e8a-892b-af9506723181.png">

### Inspect a pod's logs

Select "Topology" from the left panel
Click on a deployment
Select "Resources" section
Click "View logs" of a pod

<img width="1910" alt="Screen Shot 2023-01-07 at 19 24 51" src="https://user-images.githubusercontent.com/13809967/211160603-27fca5ae-e4b9-4d7f-a6b5-9c1934963245.png">

Logs of the selected pod

<img width="1910" alt="Screen Shot 2023-01-07 at 19 25 43" src="https://user-images.githubusercontent.com/13809967/211160642-b4e5de53-eded-408a-a1e5-ee6096d09a17.png">



