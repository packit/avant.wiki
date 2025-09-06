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

## Run the service

```bash
docker compose up -d
```

## Expose the service for testing purposes

To forward webhooks/requests between Forgejo and the service, you can use [smee.io](https://smee.io).  
Follow the instructions there to create a new channel.

Use the URL provided by Smee as your Webhook **Target URL** for the bot.

## Setup Dashboard

1.  Clone the dashboard repository:
    
    ```bash
    git clone https://github.com/packit/dashboard
    ```
    
2.  Copy the secrets from the service setup:
    
    ```bash
    cp -r secrets/packit/dev <dashboard-repo>/secrets
    ```
    
3.  Update the API URLs:  
    Edit `app.py`, `config.py`, and `run_httpd.sh` to replace `API_URL` with the address of your local service, so the dashboard can query jobs and pipelines.