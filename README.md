# OSEwatchdog releases

This repo holds only build artifacts for OSEwatchdog kiosks - no source code.
Kiosks fetch from here, unattended, to check for and apply software updates
and to pick up the current signed IOC (indicator of compromise) bundle. The
application's source is maintained in a separate, private repository.

## Contents

- `VERSION` - plain text version string of the latest release.
- `osewatchdog-latest.tar.gz` - built release artifact (compiled frontend
  assets, backend/analysis Python source, and the install/update scripts a
  kiosk needs to apply an update). No wrapping top-level directory.
- `iocs/bundle.json` - the current signed IOC bundle, produced by
  `tools/sign_iocs.py` in the source repo and verified on-device against a
  fixed Ed25519 public key before it's ever applied.

## Publishing a release

From the source repo:

```
git archive HEAD -- server analysis update.sh uninstall.sh \
    assets/requirements.txt assets/scheme.sql \
    app/frontend/dist app/backend/dist | tar -x -C <staging-dir>
tar -czf osewatchdog-latest.tar.gz -C <staging-dir> .
```

Update `VERSION` to match, commit, and push. Kiosks pick up the change on
their next scheduled check (see `spyguard-selfupdate.timer`).

## Publishing a new signed IOC bundle

```
python3 tools/sign_iocs.py sign --key <offline signing.key> \
    --in <iocs-source.json> --version <N> --out iocs/bundle.json
```

`<N>` must be strictly greater than the version currently applied on kiosks,
or they will reject it. Commit and push - kiosks pick it up on their next
6-hourly check (see `watchers.py`).
