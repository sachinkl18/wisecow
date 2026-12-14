# Cow wisdom web server

## Prerequisites

```
sudo apt install fortune-mod cowsay -y
```

## How to use?

1. Run `./wisecow.sh`
2. Point the browser to server port (default 4499)

## What to expect?
![wisecow](https://github.com/nyrahul/wisecow/assets/9133227/8d6bfde3-4a5a-480e-8d55-3fef60300d98)

# Problem Statement
Deploy the wisecow application as a k8s app

## Requirement
1. Create Dockerfile for the image and corresponding k8s manifest to deploy in k8s env. The wisecow service should be exposed as k8s service.
2. Github action for creating new image when changes are made to this repo
3. [Challenge goal]: Enable secure TLS communication for the wisecow app.

## Expected Artifacts
1. Github repo containing the app with corresponding dockerfile, k8s manifest, any other artifacts needed.
2. Github repo with corresponding github action.
3. The GitHub repository is public for assessment review.

## Deployment (my solution)
- `Dockerfile`: non-root container image
- `k8s/`: Deployment (2 replicas), Service and TLS Ingress
- `.github/workflows/ci-cd.yml`: build and push to GHCR, then deploy to minikube on a self-hosted runner

## One-time setup
    minikube addons enable ingress
    openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /tmp/tls.key -out /tmp/tls.crt -subj "/CN=wisecow.local" -addext "subjectAltName=DNS:wisecow.local"
    kubectl create secret tls wisecow-tls --cert=/tmp/tls.crt --key=/tmp/tls.key

### Test HTTPS
    kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
    curl -k --resolve wisecow.local:8443:127.0.0.1 https://wisecow.local:8443

## HTTPS Testing on WSL

Start Ingress port forwarding:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
```

In another terminal:

```bash
curl -k --resolve wisecow.local:8443:127.0.0.1 https://wisecow.local:8443
```

HTTPS was successfully tested using port forwarding.
Certificate verification was bypassed for local testing.
