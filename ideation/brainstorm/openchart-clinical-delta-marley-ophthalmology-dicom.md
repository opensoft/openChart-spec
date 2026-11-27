Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# Delta C4 — Ophthalmology Module & DICOM Image Viewer (OpenEMR's Lead)

## What the capability is

Two niche clinical assets: (a) a full ophthalmology documentation
module (refraction, anterior/posterior exam, imaging results
structured into the eye record); and (b) an embedded DICOM viewer and
image annotation for scans attached to encounters.

## How the leader implements it

OpenEMR ships an extensive eye form set, making it one of the few
cost-free EHRs genuinely usable for eye practices, and integrates a
DICOM modality/viewer path so imaging-review stays in the chart.

## Where the other system stands

Neither exists in Marley. No imaging-viewer surface; no structured
ophthalmology module. Custom DocTypes could approximate it, but no
shipped asset.

## Implication for openChart

Deferrable on pattern (Synthesis Theme 5): only build if launch
customers are eye clinics or imaging centers; otherwise leave as an
integration contract (external PACS/viewer embeds in the UI) and put
ophthalmology on the later-specialty backlog. DICOM is not a core
EHR primitive — treat it as a pluggable viewer slot with a defined
storage/URL contract, not a build.

## Build / adopt options

- Defer both.
- Integration: defined "attach-and-view" contract so a PACS vendor
  can plug in; never build a DICOM engine greenfield.
- Later-option: ophthalmology DocType suite if an eye-practice
  customer appears (then it becomes a Theme 4 specialty play).

## Verification links

- OpenEMR features incl. eye module/DICOM: https://open-emr.org/wiki/index.php/OpenEMR_Features
