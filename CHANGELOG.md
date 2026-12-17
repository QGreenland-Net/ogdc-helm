## NEXT_VERSION

## v0.6.0 (2026-12-17)

- Add `RELEASE_NAME` envvar to deployed configmap.
- Add configurable `podSecurityContext` for the ogdc-service pod (default
  `runAsUser: 1001`, `runAsGroup: 1004`, `fsGroup: 1004`) so the non-root
  ogdc-runner image can read the mounted OIDC client secret.

## v0.5.0

- **BREAKING:** Replace the bundled MinIO subchart with an external S3-compatible
  store configured via `global.s3` (endpoint, region, bucket, forcePathStyle,
  credentialsSecret). The `minio` values and `ogdc_s3_endpoint` were removed;
  rendering fails with a migration message while they are set.
- Credentials now come from the `<release>-s3-credentials` Secret (keys
  `accessKeyId`, `secretAccessKey`, `storageLinkSigningKey`). The old
  `<release>-secrets` Secret and `admin/cephfs-releasename-minio-pvc.yaml` were
  removed. Data in the old MinIO PVC is not migrated automatically.
- Add an optional single-pod SeaweedFS S3 backend for local development
  (`localS3.enabled`) with an idempotent bucket-creation Job.
- Serve signed `/storage` links from ogdc-service (ingress targets
  `<release>-service:8000`; the `ogdc-rewrite` middleware strips only `/api`).

## v0.4.4 (2026-08-19)

- Move ingress back to Traefik

## v0.4.3 (2026-07-22)

- Update path config for ingress. 

## v0.4.2 (2026-07-22)

- Revert back to using NGINX Ingress.

## v0.4.1 (2026-07-20)

- Mount OIDC client configuration from an existing Kubernetes Secret.

## v0.4.0 (2026-07-14)

- Add parallel visualization workflow configuration and input PVC allowlisting.
- Add Keycloak authentication, client scopes, and configurable access modes.
- Replace NGINX ingress with configurable Traefik ingress and middleware.
- Improve local, development, and production configuration, secrets, PVCs, and
  database setup.
- Improve artifact garbage collection, documentation, chart linting, and
  release packaging.

## v0.3.0 (2026-04-14)

- Support S3 outputs and local ingress via nginx for workflow data downloads
- Configure Argo Workflows archival with label selector and success match expression
- Add authentication secrets and `OGDC_JWT_SECRET_KEY` for the OGDC API
- Add DataOne member node environment variable
- Move environment variables into a ConfigMap and use `configMapRef`
- Update ingress to set and update hostname and pathType
- Add README.md for the helm chart using the bitnami autogen tool, with pre-commit hook
- Update uninstall script to only remove CRDs for local installs
- Add notes on managing CRDs for dev/prod clusters

## v0.2.0 (2025-11-25)

- Add skaffold configuration for local development
- Add deployment configuration for ogdc-runner service
- Add postgresql and adminer services to deployment


## v0.1.0 (2025-10-30)

- Initial changelog file
- Add bumpversion config
