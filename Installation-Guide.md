This document serves as a preliminary guide to installing Akkeris.  

## Installation Checklist

Akkeris requires the following for installation;

1. An AWS account with a Route53 domain name that can be used with Akkeris.  The domain can have other records outside of the ones Akkeris will create.
2. A Kubernetes 1.18 cluster with three m5.xlarge instances, we recommend not installing Akkeris on existing clusters with workloads as Akkeris assumes it has a dedicated cluster available to it. RBAC must be enabled.
3. A Github account OR LDAP account to use for authentication/identity.
4. A Github account to use for listening for code changes.
5. Postgres 12 database (a dedicated database server is necessary as each Akkeris component uses a separate database on the same instance to isolate each resource).
6. ElasticSearch Instance
7. Kafka (Zookeeper is not necessary, one node ephemeral instance can be used if log delivery does not need to be highly available).
8. S3 bucket with read and write permissions (Minio instance works as well).
9. Redis Instance
10. Docker registry (v2, with read and write to a private org/account for gold master images produced from the build process). 
11. Four load balancers, two external, two internal (Akkeris can either create a load balancer through AWS NLBs, or can be setup in a nodeport mode where a TCP load balancer can manually be setup to forward traffic).
12. An instance of InfluxDB to host custom metrics for long term retention periods.
13. A build EC2, this is an EC2 instance dedicated to building images with dockerd installed and available via a TCP port for builds.
14. An email address to register with certificate requests with letsencrypt.
15. An instance of Vault for secret management and a vault token (an existing vault can be used, read only access).

### Recommended Optional Installation Dependencies

1. A dedicated Postgres database (12 or higher) for shared tenant postgres addons
2. An IAM role (with programmatic access) with permission to create IAM roles and S3 buckets for S3 addons
3. An IAM role (with programmatic access) with permission to create RDS instances for the database broker and dedicated postgres addons
4. An IAM role (with programmatic access) with permission to create ElasticSearch instances for the elasticsearch broker
5. An IAM role (with programmatic access) with permission to create Memcached/Redis ElastiCache persistent addons


## Installation

### Step 1. Create akkeris-system and roles

Be sure to switch the context to the new cluster and run

```
kubectl create namespace akkeris-system
kubectl label namespace akkeris-system istio-injection=disabled
kubectl apply -n akkeris-system -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: akkeris
EOF
kubectl create clusterrolebinding akkeris-service-account --clusterrole=cluster-admin --serviceaccount=akkeris-system:akkeris
```

A new service account should be created in akkeris-system that will give access to the kubernetes cluster to akkeris.

### Step 2. Install cert-manager

Create an AWS Secret Key Id and Access Key that allows modifications to the domain(s) that akkeris is allowed to use, this secret will be used by cert manager to validate certificate requests, this MUST have access to the public domain, not just the private hosted zone. 

```
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install --name cert-manager --namespace cert-manager --version v0.15.0 --set=extraArgs={"--dns01-recursive-nameservers=8.8.8.8:53\,1.1.1.1:53"\,"--dns01-recursive-nameservers-only"} --wait --timeout 600 jetstack/cert-manager
kubectl apply --validate=false -f https://github.com/jetstack/cert-manager/releases/download/v0.15.0/cert-manager.yaml
export AWS_ACCESS_KEY_ID_B64=`echo -n $AWS_ACCESS_KEY_ID | base64`
export AWS_SECRET_ACCESS_KEY_B64=`echo -n $AWS_SECRET_ACCESS_KEY | base64`

kubectl apply -f - <<EOF
apiVersion: v1
data:
  secret-access-key: $AWS_SECRET_ACCESS_KEY_B64
kind: Secret
metadata:
  name: route53-svc-acct-secret
  namespace: cert-manager
type: Opaque
EOF

kubectl apply -f - <<EOF
apiVersion: v1
data:
  AWS_ACCESS_KEY_ID: ${AWS_ACCESS_KEY_ID_B64}
  AWS_SECRET_ACCESS_KEY: ${AWS_SECRET_ACCESS_KEY_B64}
kind: Secret
metadata:
  name: akkeris-system-iam
  namespace: akkeris-system
type: Opaque
EOF

kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1alpha2
kind: ClusterIssuer
metadata:
  name: letsencrypt
spec:
  acme:
    email: $EMAIL
    privateKeySecretRef:
      name: letsencrypt-prod-private-key
    server: https://acme-v02.api.letsencrypt.org/directory
    solvers:
    - dns01:
        route53:
          accessKeyID: $AWS_ACCESS_KEY_ID
          region: $AWS_REGION
          secretAccessKeySecretRef:
            key: secret-access-key
            name: route53-svc-acct-secret
EOF

unset AWS_ACCESS_KEY_ID
unset AWS_SECRET_ACCESS_KEY
```


### Step 3. Install Istio

First decide if you plan on using a node port with your own load balancer or using an AWS NLB, you'll need to select the appropriate profile depending on your choice later.

1. Download Istioctl 1.6.13 https://github.com/istio/istio/releases/tag/1.6.13
2. Download the appropriate profile [AWS NLB](https://github.com/akkeris/akkeris/blob/install-tests/istioctl/istio-1.6.13-profile-awsnlb.yml) or [Node Port](https://github.com/akkeris/akkeris/blob/install-tests/istioctl/istio-1.6.13-profile-nodeport.yml)
3. Run `istioctl install -f ./istio-1.6.13-profile-awsnlb.yml` (if using the AWS NLB) or `istioctl install -f ./istio-1.6.13-profile-nodeport.yml` (if using the NodePort profile).
4. If using node port profiles, Run `kubectl get services -o wide -n istio-system` and take note of the 443 and port 80 for the apps-public, apps-private, sites-public and sites-private.  The node ports for these will need to be manually mapped to your TCP load balancer, be sure to note the IP addresses for each of the four ingresses.


### Step 4. Setup Istio and Cert-Manager for Akkeris

KAFKA_HOST_AND_PORT=kafkalogs-zookeeper.akkeris-system:2181
DOMAIN=akkeris.io
CLUSTER=maru
SOME_SECRET=MySecureSharedSecretToUse

```
export KAFKA_HOST_AND_PORT=... 
export DOMAIN=...
export CLUSTER=...
export SOME_SECRET=...

export KUBE_TOKEN_NAME=`kubectl get secrets -n akkeris-system -o custom-columns=name:{.metadata.name} | grep akkeris | grep token`
export KUBE_TOKEN=`kubectl get secrets/$KUBE_TOKEN -o jsonpath={.data.token} -n akkeris-system`
export KUBE_TOKEN=`echo $KUBE_TOKEN | base64 -D`
kubectl create namespace sites-system
kubectl label namespace akkeris-system istio-injection=disabled
git clone https://github.com/akkeris/akkeris
cd akkeris
helm install ./helm/akkeris-ingress-chart/ --name akkeris-ingress --namespace istio-system \
    --set=logging.zookeeper=$KAFKA_HOST_AND_PORT \
    --set=domain=$DOMAIN \
    --set=clusterissuer=letsencrypt \
    --set=name=$CLUSTER \
    --set=kubernetesapiurl=https://kubernetes.default \
    --set=kubernetestoken=$KUBE_TOKEN \
    --set=regionapiurl=http://region-api.akkeris-system.svc.cluster.local \
    --set=regionapipassword=$SOME_SECRET
```

### Step 5. Install fluentd to push app logs to Kafka

An example manifest can be found here: https://github.com/akkeris/akkeris/blob/install-tests/logshuttle-fluentd/manifest.yml#L73, be sure to replace your kafka host with the one listed.

### Step 6. Install the Akkeris Region API

KAFKA_BROKERS=kafkalogs-0.kafkalogs-headless.akkeris-system.svc.cluster.local:9092,kafkalogs-1.kafkalogs-headless.akkeris-system.svc.cluster.local:9092,kafkalogs-2.kafkalogs-headless.akkeris-system.svc.cluster.local:9092
VAULT_PATHS=...

Modify `SERVICES` in the first region-api manifest below to include or exclude addons you'd like to use

For example if you installed all the brokers, set `SERVICES` to `http://database-broker-api.akkeris-system,http://elasticache-broker-api.akkeris-system,http://s3-broker-api.akkeris-system,http://elasticsearch-broker-api.akkeris-system,http://cloudfront-broker-api.akkeris-system,http://mongodb-broker-api.akkeris-system,http://rabbitmq-broker-api.akkeris-system`

Create a region-api database on the akkeris database instance

```
createdb region-api
```

```
export SOME_SECRET=...
export DOMAIN=...
export CLUSTER=...
export APPS_PRIVATE_INGRESS=...
export APPS_PUBLIC_INGRESS=...
export APPS_PUBLIC_INGRESS_INTERNAL=...
export IMAGE_PULL_SECRET=...
export INFLUX=...
export KAFKA_BROKERS=...
export VAULT_PATHS=...
export SITES_PRIVATE_INGRESS=...
export SITES_PUBLIC_INGRESS=...
export SITES_PUBLIC_INGRESS_INTERNAL=...
export VAULT_PREFIX="VAULT"

kubectl apply -f - <<EOF
apiVersion: v1
data:
  ALAMO_API_AUTH_PASSWORD: "${SOME_SECRET}"
  ALAMO_API_AUTH_USERNAME: ""
  ALAMO_INTERNAL_URL_TEMPLATE: https://{name}-{space}.${CLUSTER}i.${DOMAIN}/
  ALAMO_URL_TEMPLATE: https://{name}-{space}.${CLUSTER}.${DOMAIN}/
  APPS_PRIVATE_INTERNAL: istio://${APPS_PRIVATE_INGRESS}/istio-system/apps-private-ingressgateway
  APPS_PUBLIC_EXTERNAL: istio://${APPS_PUBLIC_INGRESS}/istio-system/apps-public-ingressgateway
  APPS_PUBLIC_INTERNAL: istio://${APPS_PUBLIC_INGRESS_INTERNAL}/istio-system/apps-public-ingressgateway
  DOMAIN_NAME: ${DOMAIN}
  ENABLE_AUTH: "false"
  EXTERNAL_DOMAIN: ${CLUSTER}.${DOMAIN}
  IMAGE_PULL_SECRET: ${IMAGE_PULL_SECRET}
  INFLUXDB_BROKER_URL: service-mock.akkeris-system.svc.cluster.local
  INFLUXDB_URL: http://${INFLUX}:8086
  INGRESS_DEBUG: "true"
  INTERNAL_DOMAIN: ${CLUSTER}i.${DOMAIN}
  KAFKA_BROKER_URL: http://service-mock.akkeris-system.svc.cluster.local
  KAFKA_BROKERS: ${KAFKA_BROKERS}
  MARTINI_ENV: production
  NAGIOS_ADDRESS: ${NAGIOS_ADDRESS}
  PITDB: ${DATABASE_URL}/region-api
  PORT: "3600"
  PROMETHEUS_URL: http://prometheus-server.prometheus
  RABBITMQ_BROKER_URL: service-mock.akkeris-system.svc.cluster.local
  REVISION_HISTORY_LIMIT: "10"
  SECRETS: ${VAULT_PATHS}
  SERVICES: http://database-broker-api.akkeris-system,http://elasticache-broker-api.akkeris-system,http://s3-broker-api.akkeris-system,http://elasticsearch-broker-api.akkeris-system,http://cloudfront-broker-api.akkeris-system,http://mongodb-broker-api.akkeris-system,http://rabbitmq-broker-api.akkeris-system
  SITES_PRIVATE_INTERNAL: istio://${SITES_PRIVATE_INGRESS}/istio-system/sites-private-ingressgateway
  SITES_PUBLIC_EXTERNAL: istio://${SITES_PUBLIC_INGRESS}/istio-system/sites-public-ingressgateway
  SITES_PUBLIC_INTERNAL: istio://${SITES_PUBLIC_INGRESS_INTERNAL}/istio-system/sites-public-ingressgateway
  VAULT_PREFIX: ${VAULT_PREFIX}
kind: ConfigMap
metadata:
  name: region-api
  namespace: akkeris-system
EOF
```

[[TBD Add region-api manifest, this can be pulled from https://github.com/akkeris/region-api releases or look on dockerhub.]]


### Step 7.  Setup Controller API

**7.a Create the controller api.**

```
createdb controller-api
```

**7.b. Create A JWT Token 

```
openssl genrsa -out jwt-rs256-private-key.pem
openssl rsa -pubout -in jwt-rs256-private-key.pem -out jwt-rs256-public-certificate.pem
export JWT_RS256_PRIVATE_KEY=`cat jwt-rs256-private-key.pem`
export JWT_RS256_PUBLIC_CERT=`cat jwt-rs256-public-certificate.pem`
```

**7.c. Create the configmap for the controller-api**

```
export ENCRYPT_KEY="123456789012345678901234" # must be 24 characters
export AKKERIS_UI_URL="https://ui.domain.io" # The domain that the akkeris ui will exist at.
export DEFAULT_GITHUB_USERNAME="" # User name of service account holder on github
export DEFAULT_GITHUB_TOKEN="" # Personal access token generated for the service account on github must have repo_admin/repo_read scopes
export AUTH_KEY= "SomeSecureSecret" # A shared secret used to authenticate other akkeris services
```

This assumes you're using an in-cluster docker registry to start gold master images, this registry does not have any authentication, if you're using a different registry set `DOCKER_REGISTRY_HOST` to the hostname of the registry (no https:// in front of it), and `DOCKER_REGISTRY_ORG` to be the organization that will hold the gold master images.  Finally, set `DOCKER_REGISTRY_AUTH` to the authorization JSON for docker (see https://docs.docker.com/engine/api/v1.39/#section/Authentication for authentication formats, this should be a JSON object).
 
```
kubectl apply -f - <<EOF
apiVersion: v1
data:
  DATABASE_URL: "${DATABASE_URL}/controller-api"
  ENCRYPT_KEY: "${ENCRYPT_KEY}"
  JWT_RS256_PRIVATE_KEY: "${JWT_RS256_PRIVATE_KEY}"
  JWT_RS256_PUBLIC_CERT: "${JWT_RS256_PUBLIC_CERT}"
  DS1_STACK_API: "http://region-api.akkeris-system"
  US_SEATTLE_REGION_API: "http://region-api.akkeris-system"
  DOCKER_REGISTRY_HOST: "http://registry.akkeris-system"
  DOCKER_REGISTRY_ORG: "akkeris"
  AUTH_KEY: "${AUTH_KEY}"
kind: ConfigMap
metadata:
  name: controller-api
  namespace: akkeris-system
EOF
```

**7.c. Deploy the controller-api manifest
