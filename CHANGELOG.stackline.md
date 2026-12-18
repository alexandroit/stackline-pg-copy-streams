# Stackline changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 1.0.5 - 2026-11-04

- Make npm select the Stackline README by giving upstream documentation a distinct filename.
- Check the README selected by the actual npm publication parser before release.

## 1.0.4 - 2026-11-04

- Publish the Stackline README with the correct package version.
- Preserve the original upstream README separately; runtime files remain unchanged.
- Verify the README inside the exact npm artifact before publication.

## 1.0.3 — 2026-11-04

- Publish updated development dependencies with security fixes.
- Validate and publish using patched supported Node.js releases.
- Preserve the reviewed upstream runtime payload while correcting development metadata.

## 1.0.0

- Adopt maintenance from `pg-copy-streams@7.0.0` with preserved source history and license.
- Maintenance adoption with preserved runtime payload. No runtime defect correction is claimed. Reports remain visible for subsequent targeted reproduction.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.
