# Master key

My super puper master key used to encrypt backup, keepass DB or other secret keys

github: git@github.com:perses76/vadim_master_key.git

# Generate RSA-4096 keys.

```
# ----------- PRIVATE KEY -------------------------
# generate private key
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out vadim_master.key

# generate fingerprint for private key
cat vadim_master.key | sha256sum > vadim_master.key.fingerprint

# create printable form for private key:
cat vadim_master.key | base64 > vadim_master.key.base64


# ----------- PUBLIC KEY -------------------------
# generate public key from private key
openssl pkey -in vadim_master.key -pubout -out vadim_master.pub

# generate fingerprint for public key
cat vadim_master.pub | sha256sum > vadim_master.pub.fingerprint
```

## Encrypt file using public key

```
openssl pkeyutl -encrypt -inkey vadim_master.pub -pubin -in demo_file.txt -out demo_file.txt.enc
```

## Decrypt file using private key

```
openssl pkeyutl -decrypt -inkey vadim_master.key -in demo_file.txt.enc -out demo_dile.txt.restored
```

## TODO Store private key in yubikey

Temporary in: ~/.private
