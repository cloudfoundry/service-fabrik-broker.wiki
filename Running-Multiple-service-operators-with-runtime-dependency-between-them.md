# Multiple service operators with runtime dependency

## Abstract
With the new design of service-fabrik, it has become very easy and convenient to plug-in multiple service operators without changing the existing codebase. While having multiple service operators running we sometimes may have requirements like one operator depends on the state of other operator to act on its resources. This document describes how this interdependency can be achieved among operators.

## Usecase
For simplicity and understanding the concepts better, we will take an example scenario where 2 service operators are plugged into service-fabrik with following dependency.
1. HaaS Operator
  * Creates a Database which will be used by Bosh Operator to create ABAP deployment
2. Bosh Operator
  * Creates ABAP deployment given the database is created

In above use case, we see that Bosh Operator is dependent on Haas Operator to create the database instance.
Let's look at one of the possible solutions which will allow us to enforce this dependency. Before we get into the proposed solution we would briefly go through the current architecture of service-fabrik.

## Brief summary of service-fabrik architecture

Service-Fabrik architecture is described in detail in [this document](https://github.com/cloudfoundry-incubator/service-fabrik-broker/blob/gh-pages/inter-operator/architecture/basic.md). It is recommended to go through this document to get better understanding of the broker.

Service-Fabrik is comprised of 2 major components- (i) Broker, (ii) Interoperator.
Broker component accepts OSB requests from the platform and generates [`SFServiceinstance`](https://github.com/cloudfoundry-incubator/service-fabrik-broker/blob/gh-pages/inter-operator/architecture/basic.md#sfserviceinstance) CR for the provision instance request.

Function of the interoperator is following-
1. Act on the SFServiceinstance CR
2. Provision/Update service operator resources which are mentioned in the Plan for that particular service which is part of the catalog

This dynamic discovery of plans allows interoperator to be agnostic of resources of service operator. Service Owners can define these templates as they desire. (More info on templates [here](https://github.com/cloudfoundry-incubator/service-fabrik-broker/blob/gh-pages/inter-operator/architecture/basic.md#templates))

With this background, in the next section we will discuss how we can achieve interdependency b/w service operator by modifying these plan templates.

## Proposed solution

For simplicity, We will have HaaS operator use only one Custom Resource.

Example of one such CR is-
```yaml
apiVersion: haas.abap.io/v1alpha1
kind: Provisioner
metadata:
  labels:
    controller-tools.k8s.io: "1.0"
  name: 3af155bc-b49c-4e4e-b38d-ecbbf8d198e1
spec:
  # Add fields here
  instanceId: 3af155bc-b49c-4e4e-b38d-ecbbf8d198e1
status:
  dbUrl: mydb.com
  state: succeeded
```

Bosh Operator is provided by service-fabrik out of the box ([Source Code](https://github.com/cloudfoundry-incubator/service-fabrik-broker/tree/rel-2019.T10a/operators/bosh-operator)). It uses CR of kind `Director`.

Example of one such CR is-
```yaml
apiVersion: deployment.servicefabrik.io/v1alpha1
kind: Director
metadata:
  creationTimestamp: 2019-10-10T05:58:28Z
  generation: 1
  labels:
    state: succeeded
  name: 3af155bc-b49c-4e4e-b38d-ecbbf8d198e1
  namespace: default
  ownerReferences:
  - apiVersion: osb.servicefabrik.io/v1alpha1
    blockOwnerDeletion: true
    controller: true
    kind: SFServiceInstance
    name: 3af155bc-b49c-4e4e-b38d-ecbbf8d198e1
    uid: d38fcc89-ba9f-485d-a150-6afead569a37
  resourceVersion: "14462156"
  selfLink: /apis/deployment.servicefabrik.io/v1alpha1/namespaces/default/directors/3af155bc-b49c-4e4e-b38d-ecbbf8d198e1
  uid: 0c8c1be1-da99-4bab-b51f-cff924fd1746
spec:
  options: '{ "service_id": "24731fb8-7b84-5f57-914f-d3d55d793dd4", "plan_id": "29d7d4c8-6fe2-4c2a-a5ca-b826937d5a89",
    "organization_guid": "1bd08d08-b8af-455f-b65f-32c3868319ad", "space_guid": "82fb8828-0785-4fa9-89fb-76ba2dd57a81",
    "context": {"organization_guid":"1bd08d08-b8af-455f-b65f-32c3868319ad","platform":"cloudfoundry","space_guid":"82fb8828-0785-4fa9-89fb-76ba2dd57a81"},
    "parameters": {} }'
status:
  state: succeeded
```
For creation of director type instance, the plan templates can be found [here](https://github.com/cloudfoundry-incubator/service-fabrik-broker/blob/rel-2019.T10a/broker/config/settings.yml#L744-L756).

In the current scenario, director type plan uses only one CR which is provisioned with `in_queue` state ([ref](https://github.com/cloudfoundry-incubator/service-fabrik-broker/blob/rel-2019.T10a/broker/config/samples/templates/gotemplates/director/provision.yaml)). Further BoshOperator acts on the Director CR for provisioning only when the state is `in_queue`.

For our use case, we would like the interoperator to provision `HaaS` CR as well as `Director` CR, further we want that BoshOperator should act only after HaaS operator is done provisioning database instance. To achieve this result, we can change provision template such that `Director` CR is created with some state other than `in_queue` (Let's say `pre_in_queue`), in such case, BoshOperator will not act on the newly created CR. And when HaaS operator is done creating DB instance, it can change the state of `Director` CR to `in_queue`.

### Modified templates

#### Sources
```yaml
  - action: sources
    type: gotemplate
    content: |
      {{- $name := "" }}
      {{- $binding := "" }}
      {{- with .instance.metadata.name }} {{ $name = . }} {{ end }}
      {{- with .binding.metadata.name }} {{ $binding = . }} {{ end }}
      {{- $namespace := "default" }}
      provisioner:
        apiVersion: "haas.abap.io/v1alpha1"
        kind: Provisioner
        name: {{ $name }}
        namespace: {{ $namespace }}
      director:
        apiVersion: "deployment.servicefabrik.io/v1alpha1"
        kind: Director
        name: {{ $name }}
        namespace: {{ $namespace }}
      directorbind:
        apiVersion: "bind.servicefabrik.io/v1alpha1"
        kind: DirectorBind
        name: {{ $binding }}
        namespace: {{ $namespace }}
```

#### Provision
```yaml
  - action: provision
    type: gotemplate
    content: |
      {{- $name := "" }}
      {{- with .instance.metadata.name }} {{ $name = . }} {{ end }}
      apiVersion: haas.abap.io/v1alpha1
      kind: Provisioner
      metadata:
        name: {{ $name }}
      spec:
        instanceId: {{ $name }}
      status:
        state: in_queue
      ---
      {{ $name := "" }}
      {{- with .instance.metadata.name }} {{ $name = . }} {{ end }}
      {{- $state := "pre_in_queue" }}
      {{- with .instance.status.state }}
        {{- if eq . "update" }}
          {{- $state = "pre_update" }}
        {{- end }}
      {{- end }}
      {{- $serviceId := "" }}
      {{- $planId := "" }}
      {{- $organizationGuid := "" }}
      {{- $spaceGuid := "" }}
      {{- $context := "{}" }}
      {{- $params := "{}" }}
      {{- $previousValues := "{}" }}
      {{- with .instance.spec }}
        {{- with .serviceId }}
          {{- $serviceId = . }}
        {{- end }}
        {{- with .planId }}
          {{- $planId = . }}
        {{- end }}
        {{- with .organizationGuid }}
          {{- $organizationGuid = . }}
        {{- end }}
        {{- with .spaceGuid }}
          {{- $spaceGuid = . }}
        {{- end }}
        {{- with .context }}
          {{- $context = (marshalJSON .) }}
        {{- end }}
        {{- with .parameters }}
          {{- $params = (marshalJSON .) }}
        {{- end }}
        {{- with .previousValues }}
          {{- $previousValues = (marshalJSON .) }}
        {{- end }}
      {{- end }}
      {{- $options := (printf "{ \"service_id\": \"%s\", \"plan_id\": \"%s\", \"organization_guid\": \"%s\", \"space_guid\": \"%s\", \"context\": %s, \"parameters\": %s }" $serviceId $planId $organizationGuid $spaceGuid $context $params ) | quote }}
      {{- with .instance.spec.previousValues }}
        {{- $options = (printf "{ \"service_id\": \"%s\", \"plan_id\": \"%s\", \"organization_guid\": \"%s\", \"space_guid\": \"%s\", \"context\": %s, \"parameters\": %s, \"previous_values\": %s }" $serviceId $planId $organizationGuid $spaceGuid $context $params $previousValues ) | quote  }}
      {{- end }}
      apiVersion: deployment.servicefabrik.io/v1alpha1
      kind: Director
      metadata:
        labels:
          state: {{ $state }}
        name: {{ $name }}
      spec:
        options: {{ $options }}
      status:
        state: {{ $state }}
```
#### Status
```yaml
  - action: status
    type: gotemplate
    content: |
      {{ $name := "" }}
      {{- with .provisioner.metadata.name }}
        {{- $name = . }}
      {{- end }}
      {{- $error := "" }}
      {{ $stateString := "in progress" }}
      {{ $provisionerState := "in_queue" }}
      {{ $directorState := "in_queue" }}
      {{- $response := (printf "Service Instance %s provision failed" $name) }}
      {{- with .provisioner.status.state }}
        {{- $provisionerState = . }}
      {{- end }}
      {{- with .director.status.state }}
        {{- $directorState = . }}
      {{- end }}
      {{- if eq $provisionerState "succeeded" }}
        {{- if eq $directorState "succeeded" }}
          {{- $stateString = "succeeded" }}
          {{- $response = (printf "Service Instance %s provision successful" $name) }}
        {{- else }}
          {{- if eq $directorState "failed" }}
            {{- $stateString = "failed" }}
            {{- $response = (printf "Service Instance %s provision failed" $name) }}
          {{- end }}
        {{- end }}
      {{- else }}
        {{- if eq $provisionerState "failed" }}
          {{- $stateString = "failed" }}
          {{- $response = (printf "Service Instance %s provision failed" $name) }}
        {{- end }}
      {{- end }}
      provision:
        state: {{ printf "%s" $stateString }}
        response: {{ printf "%s" $response }}
      bind:
        state: {{ $stateString }}
      {{- if eq $stateString "failed" }}
        error: {{ $error | quote }}
      {{- end }}
        response: {{ (printf "'{ \"credentials\" : \"mycred\" }'") }}
      unbind:
        state: "succeeded"
      {{- if eq $stateString "failed" }}
        error: {{ $error | quote }}
      {{- end }}
        response: "myresp"
      {{- $stateString = "in progress" }}
      {{ $provisionerState := "in progress" }}
      {{ $directorState := "in progress" }}
      {{- with .provisioner }}
        {{- with .status }}
          {{- if eq .state "failed" }}
            {{- $stateString = "failed" }}
          {{- end }}
        {{- end }}
      {{- else }}
        {{- with .director }}
          {{- with .status }}
            {{- if eq .state "delete" }}
              {{- $stateString = "in progress" }}
            {{- else }}
              {{- if eq .state "failed" }}
                {{- $stateString = "failed" }}
                {{- $error =  .error }}
              {{- end }}
            {{- end }}
          {{- end }}
        {{- else }}
          {{- $stateString = "succeeded" }}
        {{- end }}
      {{- end }}
      deprovision:
        state: {{ $stateString }}
        error: ""
```

### Provision

Sequence of operations and action will be as follows for provision call-

1. Broker creates SFServiceinstance CR
2. Interoperator creates `HaaS Provisioner` CR with state `in_queue` and `Director` CR with state `pre_in_queue`
3. HaaS operator applies its finalizer and creates DB instance, set the state of `Provisioner` CR to `succeeded` and `Director` CR to `in_queue`
4. Bosh Operator acts on `Director` CR and creates bosh deployment

Further, state of `SFServiceinstance` CR, which is used for `last_operation` call from platform, is determined by status template. As defined in the plan, state in status template evaluates to `succeeded` only after both `HaaS Provisioner` and `Director` CR are in `succeeded` state. If the state of `Provisioner` CR is marked `failed`, `SFServiceinstance` also becomes `failed` (Note: In this case `HaaS Operator` will not change the state of `Director` CR to `in_queue`).


### Deprovision
1. Broker sets the state of SFServiceinstance CR to `delete`
2. Interoperator sets DeletionTimeStamp on `HaaS Provisioner` CR and sets state of `Director` to delete
3. Status is set to `succeeded` only when both `HaaS Provisioner` CR and `Director` CR have disappeared
