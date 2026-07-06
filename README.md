# Cloud Native Sample App

A minimal Spring Boot "greeting" microservice used as a cloud-native reference app, with Helm chart, Kubernetes/OpenShift manifests, and a Tekton build/GitOps pipeline.

> Maintained by **IBM Client Engineering**. Adapted from the `ibm-cloud-architecture` cloud-native reference sample and extended for the Platform Engineering bootcamp (OpenShift resources, Tekton pipelines, Apple Silicon support).

### Requirements
* [Maven](https://maven.apache.org/install.html)
* Java 8: Any compliant JVM should work.
  * [Java 8 JDK from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  * [Java 8 JDK from IBM (AIX, Linux, z/OS, IBM i)](http://www.ibm.com/developerworks/java/jdk/)

### Run

To build and run the application:
1. `mvn install`
2. `java -jar ./target/cloudnativesampleapp-1.0-SNAPSHOT.jar`
3. Try the App endpoint http://localhost:9080/greeting?name=Carlos
