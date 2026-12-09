# ADR-0004: Hosting region and data protection
Status: **Accepted for the region: London (aws-eu-west-2)**, founder decision of 9 December 2026 (D-10). The NDPA assessment is still to do before production use (OPEN-2).

## Options
Neon aws-eu-west-2 (London) or aws-eu-central-1 (Frankfurt), with app hosting in the same region. Neon has no African region (checked 8 Dec 2026).

## Needed before it can be accepted
- ~~The founder picks London or Frankfurt.~~ Done: **London**.
- An NDPA cross-border transfer assessment, and customer contract terms covering the transfer (PRD §15). AgroSphere is the data processor; each tenant is the controller.
- App hosting chosen in the same region.

## Consequences
- A Neon project's region is set when the project is created. Changing it later means creating a new project and migrating the data, so decide before the Neon setup in SETUP.md §2.
- Revisit if an in-Nigeria or in-Africa option becomes necessary for customers or regulators.
- Network latency from Northern Nigeria to Europe is a factor for NFR-PERF-01 (3 s on 3G). Measure early in R1.
