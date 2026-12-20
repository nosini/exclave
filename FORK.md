# Exclave (`eu.appwerf.exclave`)

Personal fork of [ExclaveNetwork/Exclave](https://github.com/ExclaveNetwork/Exclave)
with the following changes:

- **Application ID:** `eu.appwerf.exclave` (applied in
  `buildSrc/src/main/kotlin/Helpers.kt`, leaving `version.properties` untouched
  for clean rebases onto upstream releases), so it installs side-by-side with
  upstream Exclave. The app version appends `-<rev>` (default `-1`, or
  `-PforkRevision=<N>`) to upstream's `VERSION_NAME`.
- **JSON inside `age`-encrypted subscriptions:** `AgeUpdater.parseRaw()` calls
  `RawUpdater.parseJSONConfig()`, allowing post-quantum `age`-encrypted V2Ray
  JSONv4 and sing-box JSON subscriptions (including HTTP/3 with `connectUDP`,
  inline CA `usage: "verify"`, and inline mTLS `usage: "encipherment"`).
- **TLS session resumption, curve preferences, and HTTP/3 resilience:**
  `library/core/go.mod` points `github.com/exclavenetwork/exclave-core/v5` at
  `github.com/nosini/exclave-core/v5`, adding per-outbound TLS client session
  resumption (`tlsSettings.enableSessionResumption`), per-profile key-exchange
  preferences (`tlsSettings.curvePreferences`), and HTTP/3 outbound connection
  resilience (wall-clock staleness redial, decoupled dial context, and
  preserving the shared QUIC connection on single-stream errors). The V2Ray/VLESS
  and HTTP/3 parsers, beans, config builder, and profile settings wire both
  TLS fields through to the core.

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

1. Rebase `main` onto the target upstream release tag (e.g. `0.17.85`), leaving
   `version.properties` unchanged.
2. Tag `v<VERSION_NAME>-<N>` (e.g. `v0.17.85-1`) on `main` and push both `main`
   and the tag.
3. `.github/workflows/build.yml` verifies the tag matches
   `v<VERSION_NAME>-<N>`, builds the unsigned `arm64-v8a` APK with
   `-PforkRevision=<N>`, signs it in an isolated `release` environment job
   (`zipalign -P 16` + v2/v3-only `apksigner`), creates a SLSA provenance
   attestation, and publishes the GitHub release.
