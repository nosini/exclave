# Exclave (`eu.appwerf.exclave`)

Personal fork of [ExclaveNetwork/Exclave](https://github.com/ExclaveNetwork/Exclave)
with two changes:

- **Application ID:** `eu.appwerf.exclave` (`version.properties`), so it installs
  side-by-side with upstream Exclave.
- **JSON inside `age`-encrypted subscriptions:** `AgeUpdater.parseRaw()` calls
  `RawUpdater.parseJSONConfig()`, allowing post-quantum `age`-encrypted V2Ray
  JSONv4 and sing-box JSON subscriptions (including HTTP/3 with `connectUDP`,
  inline CA `usage: "verify"`, and inline mTLS `usage: "encipherment"`).

## Signing setup (one-time, on the host)

Generate the release keystore outside any repository checkout:

```sh
keytool -genkeypair -keystore "$HOME/.local/share/keys/exclave-release.jks" \
  -storetype PKCS12 -alias exclave -keyalg EC -groupname secp384r1 \
  -sigalg SHA384withECDSA -validity 10000 -dname "CN=Exclave (appwerf)"
```

Print the signing certificate's SHA-256 digest (for `SIGNING_CERT_SHA256`):

```sh
keytool -list -v -keystore "$HOME/.local/share/keys/exclave-release.jks" -alias exclave | grep 'SHA256:'
```

Configure the GitHub repository:

1. Create a `release` environment (**Settings → Environments**) limited to `v*`
   tags, and enable immutable releases (**Settings → General → Releases**).
2. Upload the secrets and variable from the host without piping directly into
   `gh secret set`:

```sh
REPO=<owner>/<repo>
tmp=$(mktemp -p /tmp exclave-ks.XXXXXX)
trap 'rm -f "$tmp"' EXIT
chmod 600 "$tmp"
base64 -w0 "$HOME/.local/share/keys/exclave-release.jks" > "$tmp"
test -s "$tmp"
gh secret set SIGNING_KEYSTORE_BASE64 --env release --repo "$REPO" < "$tmp"
gh secret set SIGNING_STORE_PASSWORD --env release --repo "$REPO"
gh variable set SIGNING_CERT_SHA256 --repo "$REPO" --body "<SHA256_WITHOUT_COLONS>"
```

## Releasing

1. Update `VERSION_NAME` (e.g. `0.17.85-1`) and `VERSION_CODE` in
   `version.properties` on `main`.
2. Tag `v<VERSION_NAME>` on `main` and push both `main` and the tag.
3. `.github/workflows/build.yml` builds the unsigned `arm64-v8a` APK, signs it
   in an isolated `release` environment job (`zipalign -P 16` + v2/v3-only
   `apksigner`), creates a SLSA provenance attestation, and publishes the
   GitHub release.
