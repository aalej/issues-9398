# Repro for issue 9398

## Versions

firebase-tools: v14.21.0

## Steps to reproduce

1. Run `firebase deploy --only hosting --project PROJECT_ID`

```
$ firebase deploy --only hosting --project PROJECT_ID

=== Deploying to 'PROJECT_ID'...

i  deploying hosting
Running command: flutter build web --base-href /app/ --output build/web/app
Wasm dry run succeeded. Consider building and testing your application with the `--wasm` flag. See docs for more info:
https://docs.flutter.dev/platform-integration/web/wasm
Use --no-wasm-dry-run to disable these warnings.
Compiling lib/main.dart for the Web...                              4.7s
✓ Built build/web/app
✔  hosting: Finished running predeploy script.
i  hosting[PROJECT_ID]: beginning deploy...
i  hosting[PROJECT_ID]: found 33 files in build/web
✔  hosting[PROJECT_ID]: file upload complete
i  hosting[PROJECT_ID]: finalizing version...
✔  hosting[PROJECT_ID]: version finalized
i  hosting[PROJECT_ID]: releasing new version...
✔  hosting[PROJECT_ID]: release complete

✔  Deploy complete!
```
