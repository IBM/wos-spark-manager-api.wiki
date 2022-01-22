This page outlines the steps that are required to host the Spark Manager Application as a deployment in an existing IBM Cloud Pak for Data (CPD) cluster. The following are some of the top level items to be done to accomplish this:

1. Customise and build the Spark Manager Application docker image
2. Push the docker image to a docker registry
3. Create a deployment 
4. Expose the deployment as a service using NodePort

### Step 1 : Customise and build the Spark Manager Application docker image

Follow the pre-requisite steps mentioned in this wiki page
* https://github.com/IBM/wos-spark-manager-api/wiki/Preparing-the-Spark-Manager-Application

### Step 2 : Push the docker image to a docker registry

Once you have the docker image built, you need to push it a docker registry

```
docker login docker.io. 
docker push <repo>/<image>:<tag>
```

**Example**:
```
docker login docker.io
docker push $namespace/wos-spark-manager-api:1.0.0
```


### Step 3 : Create a deployment

Once the image is pushed to the docker registry, the next step is to create a deployment for the Spark Manager Application in a CPD cluster. Please follow the steps as outline below. The following steps assume you have the necessary OpenShift `admin` privilege on the CPD cluster

1. Switch to a project where you want to create the deployment. If you want to create a separate project, you can do so by using the `oc new-project <project-name> --display-name 'Project Name'` command and use that project to create the deployment.

```
oc project <project-name>
```

2. Create a file with the following contents and name it `wos-sm-deployment.yaml`

```
kind: Deployment
apiVersion: apps/v1
metadata:
  name: wos-spark-manager-api
  namespace: wos-spark-manager
  labels:
    app: wos-spark-manager-api
    app.kubernetes.io/name: wos-spark-manager-api
    serviceSelector: wos-spark-manager-api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wos-spark-manager-api
      serviceSelector: wos-spark-manager-api
  template:
    metadata:
      labels:
        app: wos-spark-manager-api
        serviceSelector: wos-spark-manager-api
        app.kubernetes.io/name: wos-spark-manager-api
    spec:
      containers:
        - name: wos-spark-manager-api-container
          image: 'docker.io/$namespace/wos-spark-manager-api:1.0.0'
          imagePullPolicy: Always
          ports:
            - containerPort: 9443
              protocol: TCP
          env:
            - name: WEB_HDFS_URL
              value: '<VALUE_FOR_WEB_HDFS_URL>'
            - name: HDFS_FILE_BASE_URL
              value: '<VALUE_FOR_HDFS_FILE_BASE_URL>'
            - name: SPARK_LIVY_URL
              value: '<VALUE_FOR_SPARK_LIVY_URL>'
            - name: BASE_HDFS_LOCATION
              value: 'sw/openscale'
            - name: WOS_ENV_ARCHIVE_LOCATION
              value: '<VALUE_FOR_WOS_ENV_SITE_PACKAGES_PATH>'
            - name: WOS_ENV_SITE_PACKAGES_PATH
              value: '<VALUE_FOR_WOS_ENV_SITE_PACKAGES_PATH>'
```

In the above deployment.yaml, shown below are some example values for the env variables

```
WOS_ENV_ARCHIVE_LOCATION = hdfs://somehostname.com:9000/py_packages/wos_env.zip#wos_env
WOS_ENV_SITE_PACKAGES_PATH = ./wos_env/wos_env/lib/python3.7/site-packages:
```


3. Run the following commands to create the deployment

```
oc apply -f wos-sm-deployment.yaml
```

4. Check the status of the deployment and the pod that it would bring along

```
oc get deployment wos-spark-manager-api
oc get pods | grep wos-spark-manager-api
```

### Step 4 : Expose the deployment as a service using NodePort

1. Switch to the same project where you have created the deployment

```
oc project <project-name>
```

2. Create a file with the following content and name it `wos-sm-service.yaml`

```
kind: Service
apiVersion: v1
metadata:
  name: wos-spark-manager-api-service
  namespace: wos-spark-manager
spec:
  ports:
    - name: wos-spark-manager-api-https
      protocol: TCP
      port: 443
      targetPort: 9443
  type: NodePort
  selector:
    serviceSelector: wos-spark-manager-api
```

3. Run the following command to create a service for the app deployed

```
oc apply -f wos-sm-service.yaml
```

4. Grab the nodePort and nodeIP. This will be need to compose the URL for the integrated system connection that we create in OpenScale in **the form `https://<nodeIP>:<nodePort>`**

Note : The URL that we composed above is accessible only from within the cluster

```
oc describe service wos-spark-manager-api-service | grep NodePort:
```

**Example:**
In this example below, the value for nodePort is `32146`
```
oc describe service wos-spark-manager-api-service | grep NodePort:
NodePort:                 wos-spark-manager-api-https  32146/TCP
```

```
oc describe pod $(oc get pods | grep wos-spark-manager-api | awk {'print $1'}) | grep Node:
```

**Example:**
In this example below, the value for nodeIP is `10.22.108.170`
```
oc describe pod $(oc get pods | grep wos-spark-manager-api | awk {'print $1'}) | grep Node:
Node:         worker3.wosdev46nfs999.cp.nnn.ibm.com/10.22.999.999
```
