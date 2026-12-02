# Local TLS certificate

The local Docker stack mounts `leaf.key` and `leaf.pem` from this folder. They are not committed. Generate a self-signed pair before running `docker compose up`:

```sh
cd docker/env_files
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout leaf.key -out leaf.pem \
  -subj "/C=US/ST=VA/O=LEAF/OU=LEAF/CN=localhost"
```

Values in `secrets.env` are local development placeholders only.
