# Vendored libraries

## androidx-webkit-subset.jar

Extracted from the official **androidx.webkit 1.14.0** AAR
(`https://dl.google.com/dl/android/maven2/androidx/webkit/webkit/1.14.0/webkit-1.14.0.aar`),
trimmed to the transitive closure of the three classes Kancil uses:

- `androidx.webkit.WebSettingsCompat` — `setUserAgentMetadata`,
  `setRequestedWithHeaderOriginAllowList`
- `androidx.webkit.WebViewFeature` — feature guards
- `androidx.webkit.UserAgentMetadata` — Client Hints metadata

185 of 237 classes kept (179 KB jar, ~+123 KB in the final dex). It powers
the OAuth/Google sign-in fix in `MainActivity.java` (mechanism ported from
Mono Browser 1.11, commit `a272ade`): clean Client Hints that match real
Chrome and suppression of the `X-Requested-With` package header. Both
build scripts put this jar on the javac classpath and feed it to d8.

License: Apache License 2.0 — Copyright The Android Open Source Project.
Full text: https://www.apache.org/licenses/LICENSE-2.0
Upstream: https://developer.android.com/jetpack/androidx/releases/webkit

To regenerate from a newer webkit release: download the AAR, take its
`classes.jar`, and keep the constant-pool closure of the three entry
classes above (plus their inner classes).
