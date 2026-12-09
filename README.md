# platform-pipeline

Gemeinsame Lieferkette für die Anwendungen auf der Plattform (k3s auf dem Mac mini).

- `.github/workflows/platform-build.yml` – wiederverwendbar (`workflow_call`): ARM64 bauen, Trivy (CRITICAL/HIGH brechen ab),
  SBOM, Push nach `ghcr.io/hinata-platform`, cosign-Signatur und SBOM-Bescheinigung, neue Prüfsumme ins Deploy-Repository.
- `probe/` und `.github/workflows/probe.yml` – winziges Prüf-Image für die Gegentests der Eingangskontrolle
  (unsigniert, ohne SBOM, fremd signiert). Es wird nie ausgerollt.

Aufrufer binden die Pipeline mit fester Commit-Prüfsumme ein.
