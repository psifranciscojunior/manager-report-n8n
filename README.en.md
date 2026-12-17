<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

# Manager Report

<img src="https://img.shields.io/badge/type-case_study-a371f7?style=flat-square&labelColor=0d1117" alt="type: case study">

> [!NOTE]
> This repository is a case study. The code belongs to the organization where it was built; here you'll find scope, architecture and lessons learned, using fictitious data.

## The problem

To follow their own teams, managers had to ask HR for the numbers, and HR built each report by hand, one by one.

## The solution

- n8n workflow triggered on a schedule or manually, for testing
- Fetches the data through HTTP requests
- Computes each manager's indicators in code nodes
- A condition decides whether that manager gets an email
- Builds an HTML email from a template and sends it
- Preview route: HR opens in the browser the report that would be sent, before sending

## How it works

```mermaid
flowchart LR
  A[Schedule] --> C[Fetch data]
  B[Manual trigger] --> C
  C --> D[Indicators per manager]
  D --> E{Has data?}
  E -- yes --> F[HTML template]
  F --> G[Email to manager]
  E -- no --> H[No send]
  P[Preview] --> Q[Build report]
  Q --> R[HTML in the browser]
```

## Results

- Each manager gets their team's indicators without asking HR
- HR no longer builds reports by hand
- Preview before sending, to check the content

## Privacy and LGPD

Each manager receives only their own team's data. Credentials and addresses live in n8n's credential store, never in the workflow. The workflow image on this page was redrawn, with no real credentials or addresses.

## Screens (fictitious data)

<img src="docs/01-email.png" width="100%" alt="Email received by the manager">

<sub>Email received by the manager</sub>

<img src="docs/02-workflow.png" width="100%" alt="Simplified, redrawn workflow">

<sub>Simplified, redrawn workflow</sub>

## Stack

`n8n` · `JavaScript` · `HTML email` · `HTTP`
