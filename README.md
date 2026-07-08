# cloud-native-sample-app

A minimal Spring Boot "greeting" microservice that serves as the **workload payload** for the GitOps demo track — the thing that actually gets built, containerized, and deployed to OpenShift so the delivery mechanics are the star, not the business logic.

> Part of the **IBM Client Engineering Cloud Pak for Integration production-deployment demo**: this is the sample application that rides the GitOps rails from source to cluster.

## What this is

A single-endpoint Java 8 / Spring Boot 2.1.7 REST service. `GET /greeting?name=Carlos` returns JSON like `{ "id": 1, "content": "Welcome to Cloudnative bootcamp !!! Hello, Carlos :)" }`, plus Spring Boot Actuator health/info endpoints and a Swagger UI. It is intentionally trivial: the point of the repo is to demonstrate a **secure, auditable, GitOps-based path to production**, using an app small enough that every moving part of that path stays visible.

Run it locally with `mvn install` then `java -jar ./target/cloudnativesampleapp-1.0-SNAPSHOT.jar` (defaults to port 8080). Adapted from the `ibm-cloud-architecture` cloud-native reference sample and extended for the Platform Engineering track (OpenShift resources, Tekton pipelines, Apple Silicon support).

## What's inside

- **`src/`** — the Spring Boot app: `SBApplication` (entrypoint), `rest/GreetingController` (the `/greeting` endpoint), `model/Greeting`, `SwaggerConfig`, and JUnit tests for the endpoints and health checks.
- **`Dockerfile`** — multistage build (Maven builder → `openjdk:8-jdk-alpine`) that runs as a **non-root arbitrary user (UID 1001, group 0)** so the image satisfies OpenShift's restricted SCC out of the box. `Dockerfile-tools` / `Dockerfile.multistage` are variants.
- **`k8s/`** — the **Kustomize base** the pipeline delivers: `deployment.yaml`, `service.yaml` (ClusterIP :8080), `route.yaml` (OpenShift edge-TLS Route), and `kustomization.yaml`.
- **`pipelines/`** — the **Tekton `app-build` pipeline** (`base/pipeline.yaml`) and a runnable `pipelinerun.yaml`, plus the reusable tasks: `buildah-build`, `kustomize` (image + label patch), `gitops-create-new-branch`, and `gh-open-pr`.
- **`chart/cloudnativesampleapp/`** — an alternative Helm chart (deployment, service, HPA, Istio, base-deployment templates) for Helm-based installs.
- **`scripts/`** — helpers: `api_tests.sh`, `health_check.sh`, `install_minikube_and_helm.sh`, and a legacy CI `push.sh`.
- Build/tooling: `pom.xml`, Maven wrapper, `Jenkinsfile`, Cloud Foundry `manifest.yml`.

## Why it's built this way

The value is in the **pipeline's shape**, not the app:

- **Build and deploy are separated.** The Tekton pipeline builds the image and renders manifests, but it **never `kubectl apply`s to the cluster**. Instead its final steps commit the rendered manifests to a **separate GitOps repository on a feature branch and open a Pull Request**. Deployment becomes a reviewed merge — clean separation of duties between what CI produces and what actually ships.
- **Promotion-as-a-PR.** Every release is a Git commit and a PR: fully **auditable, reviewable, and revertable**. Rolling back is `git revert`, not a frantic redeploy.
- **Immutable, traceable images.** The image is tagged with the **source git commit SHA** (`buildah-build`), so the artifact running in the cluster traces back to an exact line of source.
- **Environment-agnostic base + patch overlay.** The `k8s/` Kustomize base carries no environment specifics; the `kustomize` task patches only the image and app labels at build time, keeping the base reusable across apps and environments.
- **Secure-by-default container.** Non-root UID, group-0 permissions, and an edge-TLS Route mean the app lands on OpenShift respecting platform security constraints without extra privileges.

## How it fits the bigger picture

This repo is the **application half** of the GitOps demo. The Tekton pipeline here delivers rendered manifests into a companion **GitOps deploy repository** (parameterized as `gitops-repo`, e.g. `<owner>/pe-bootcamp-gitops`), which the demo's **GitOps controller (OpenShift GitOps / Argo CD)** continuously reconciles onto the cluster. That "factory renders into a watched overlay repo" pattern is the same one the Cloud Pak for Integration factories (e.g. `mq-infra` / `ace-infra`) use to deliver into their `-apps` overlays — this sample is the simplest, most legible instance of it, so you can teach the rails before layering on integration middleware.

Maintained by IBM Client Engineering.
