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
11. An available load balancer (Akkeris can either create a load balancer through AWS NLBs, or can be setup in a nodeport mode where a TCP load balancer can manually be setup to forward traffic).
12. An instance of InfluxDB to host custom metrics for long term retention periods.
13. A build EC2, this is an EC2 instance dedicated to building images with dockerd installed and available via a TCP port for builds.
14. An email address to register with certificate requests with letsencrypt.
15. An instance of Vault for secret management and a vault token (an existing vault can be used, read only access).



