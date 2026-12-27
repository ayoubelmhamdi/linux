# Create Oracle VM

To set up a free VPS on `cloud.oracle.com`, you should use a specific RSA key.

## 1. Generate the RSA key pair

```bash
openssl genrsa -out ~/.ssh/oracle-private.pem 4096 && \
openssl rsa -in ~/.ssh/oracle-private.pem -pubout -out ~/.ssh/oracle-public-pem.pem && \
chmod 600 ~/.ssh/oracle-private.pem && chmod 644 ~/.ssh/oracle-public-pem.pem
```

## 2. Upload the public key to Oracle

Upload the public key into Oracle under **My Profile → API Keys**.

Oracle will generate a config text, then copy it and paste it into `~/.oci/config`, then update/edit the private key path inside `~/.oci/config`.

## 3. Verify the fingerprint

The fingerprint shown on the webpage after uploading the public key should match the local key (uploading or pasting to the wrong key may produce a different fingerprint).

The fingerprint is shown like:

```
23:d7:ad:69:dc:19:a7:d9:c1:20:e6:34:1b:a3:7d:a6
```

To check if they match:

```bash
$ python - <<'PY'
import os
import oci
config = oci.config.from_file("~/.oci/config", "DEFAULT")
key = os.path.abspath(os.path.expanduser(config["key_file"]))
print("key_file:", key)
print("exists:", os.path.exists(key))
print("readable:", os.access(key, os.R_OK))
PY

# key_file: /home/ubuntu/oracle-freetier-instance-creation/oci_api_private_key.pem
# exists: True
# readable: True

# use the same $KEY as above:
$ KEY="/home/ubuntu/oracle-freetier-instance-creation/oci_api_private_key.pem"
openssl pkey -in "$KEY" -check -noout
openssl pkey -in "$KEY" -pubout -outform DER | openssl md5 -c
# Key is valid
# MD5(stdin)= 23:d7:ad:69:dc:19:a7:d9:c1:20:e6:34:1b:a3:7d:a6
```

## 4. Test that OCI works

```bash
#!/usr/bin/env python3
import oci

config = oci.config.from_file("~/.oci/config", "DEFAULT")
oci.config.validate_config(config)

identity = oci.identity.IdentityClient(config)
response = identity.get_user(config["user"])

print(response.status)
print(response.data.id)
print(response.data.name)
```

