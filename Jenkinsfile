// Catalogue (Go) — builds & pushes the catalogue app image AND the catalogue-db image using
// ROOTLESS BUILDKIT on an ephemeral Kubernetes agent: no Docker daemon, no privileged pod.
// The Go build happens INSIDE the Dockerfiles, so the agent needs no Go/language toolchain — just
// BuildKit. The agent pod is defined inline here (this repo owns its build), not in mogambo-platform.
pipeline {
  agent {
    kubernetes {
      // One buildkit container (the proven rootless config). The Jenkins k8s plugin adds the
      // jnlp container automatically; the workspace (checked-out code) is shared between them.
      yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: buildkit
      image: moby/buildkit:v0.18.2-rootless
      command: ["sleep"]
      args: ["infinity"]
      env:
        - name: BUILDKITD_FLAGS
          value: --oci-worker-no-process-sandbox
      securityContext:
        seccompProfile:
          type: Unconfined
        appArmorProfile:
          type: Unconfined
        runAsUser: 1000
        runAsGroup: 1000
'''
    }
  }

  triggers { pollSCM('H/2 * * * *') }

  environment {
    DOCKERHUB_CRED = 'bb835d88-f2f7-402f-a964-a492f5cd7cbf'
    IMAGE_APP      = 'docker.io/andriohanania/catalogue'
    IMAGE_DB       = 'docker.io/andriohanania/catalogue-db'
  }

  stages {
    stage('build') {
      // Build only from version branches: 1.0, 2.2, ... (never master)
      when { branch pattern: '\\d+\\.\\d+', comparator: 'REGEXP' }
      stages {

        stage('Prepare') {
          steps {
            script {
              // version from the VERSION file; tag = <version>-<build#> (immutable)
              env.TAG = readFile('VERSION').trim() + "-${env.BUILD_NUMBER}"
            }
            echo "Building ${env.IMAGE_APP}:${env.TAG} and ${env.IMAGE_DB}:${env.TAG}"
            // Write a docker auth config for BuildKit from the Jenkins credential (never in git).
            container('buildkit') {
              withCredentials([usernamePassword(credentialsId: "${DOCKERHUB_CRED}", usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                sh '''
                  mkdir -p /tmp/.docker
                  AUTH=$(printf '%s:%s' "$DH_USER" "$DH_PASS" | base64 | tr -d '\\n')
                  printf '{"auths":{"https://index.docker.io/v1/":{"auth":"%s"}}}' "$AUTH" > /tmp/.docker/config.json
                '''
              }
            }
          }
        }

        stage('App image') {
          steps {
            container('buildkit') {
              sh '''
                export DOCKER_CONFIG=/tmp/.docker
                buildctl-daemonless.sh build \
                  --frontend dockerfile.v0 \
                  --local context=. \
                  --local dockerfile=docker/catalogue \
                  --import-cache type=registry,ref=$IMAGE_APP:buildcache \
                  --export-cache type=registry,ref=$IMAGE_APP:buildcache,mode=max \
                  --output type=image,name=$IMAGE_APP:$TAG,push=true
              '''
            }
          }
        }

        stage('DB image') {
          steps {
            container('buildkit') {
              sh '''
                export DOCKER_CONFIG=/tmp/.docker
                buildctl-daemonless.sh build \
                  --frontend dockerfile.v0 \
                  --local context=. \
                  --local dockerfile=docker/catalogue-db \
                  --import-cache type=registry,ref=$IMAGE_DB:buildcache \
                  --export-cache type=registry,ref=$IMAGE_DB:buildcache,mode=max \
                  --output type=image,name=$IMAGE_DB:$TAG,push=true
              '''
            }
          }
        }
      }
    }
  }

  post {
    success { echo "Pushed ${env.IMAGE_APP}:${env.TAG} and ${env.IMAGE_DB}:${env.TAG}" }
    failure { echo 'Catalogue build failed - check the stage log.' }
  }
}
