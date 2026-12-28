# SSOSolution-Keycloak

Single sign-on with Keycloak and Google Workspace. The repo has Kubernetes manifests for running Keycloak, and an example of a Flask and Dash app that uses Keycloak for login.

## What's here

- `keycloak-k8s/`: manifests rendered from the Bitnami Keycloak Helm chart (14.2.0)
- `keycloak-k8s/extras/`: a cert-manager certificate and example secrets
- `flask-dash-integration/`: the login code for a Flask and Dash app

## Before you start

You need:

- a Kubernetes cluster and `kubectl`
- a running PostgreSQL database (an external one is more reliable)
- a TLS certificate, either your own or one from [cert-manager](https://github.com/cert-manager/cert-manager)

This repo has no real passwords. Create your own in the steps below, and don't commit them.

## Deploy Keycloak

1. Create the namespace:

   ```bash
   kubectl create namespace keycloak
   ```

2. Create the two secrets. The database password must match the one PostgreSQL uses for the `keycloak` user:

   ```bash
   kubectl create secret generic keycloak -n keycloak --from-literal=admin-password="$KEYCLOAK_ADMIN_PASSWORD"
   kubectl create secret generic keycloak-postgresql -n keycloak --from-literal=password="$KEYCLOAK_DB_PASSWORD"
   ```

   If you prefer manifests, copy the `*.example.yaml` files in `keycloak-k8s/extras/`.

3. Add a TLS secret named `keycloak-prod-secret`. With cert-manager, set your domain and issuer in `keycloak-k8s/extras/certificate.yaml` and apply it.

4. Set your database host in `configmap-env-vars.yaml` and your domain in `service.yaml`.

5. Apply the manifests. `servicemonitor.yaml` needs the Prometheus Operator, so remove it if you don't use that:

   ```bash
   kubectl apply -f keycloak-k8s/
   ```

## Connect the Flask app

The example expects your app package to be named `app` and to have a `layout.py` that defines `app_layout`.

1. In Keycloak, create a confidential client named `flask-app` and copy its client secret.
2. Copy `client.example.json` to `client.json` and set your domain, realm and client secret.
3. Set your server address and realm in `dashboard.py`.
4. Set these variables before you start the app:

   ```bash
   export FLASK_SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
   export KEYCLOAK_CLIENT_SECRET="your client secret"
   ```
