# Running locally

The quickest way to run the service locally is to use docker compose.

## Building Images locally

Setup secrets, clone [deployment](https://github.com/packit/deployment.git)

```bash
git clone https://github.com/packit/deployment.git
cd deployment

# Copy the dev template for secrets
cp vars/dev_template.yml vars/dev.yml

```

Fill in the keys

```bash
DEPLOYMENT=dev make render-secrets-from-templates
```

Some of them are already pre-filled.

- `copr` - Your COPR credentials
- `packit-service.yml` - Fill in the testing farm secrets if you are going to run tests.
  - `fas_user:` - your Fedora Account System username 
  - `validate_webhooks:`
  - `server_name: service.localhost:8443`
copy the secrets over to the root of the service.

- Also, make sure to fill `FORGEJO_TOKEN` in `docker-compose.yml` with your token for Forgejo API access.

```bash
cp -r secrets ~/avant/secrets
```

Run the service

```bash
docker compose up -d
```