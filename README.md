<p align="center">
  <img src="agrogest-app/apps/mobile/assets/branding/v2/logo-apresentacao.svg" alt="AgroGest" width="380">
</p>

<p align="center">
  <strong>From paper receipt to field-level cost decisions.</strong><br>
  FIAP · Global Solution 2026 · CitizenTech: Technology Serving Citizens
</p>

<p align="center">
  <a href="#problem--proposal">Proposal</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture--technologies">Architecture</a> ·
  <a href="#run-locally">Run locally</a>
</p>

# AgroGest

An offline-first mobile and web application for cattle producers and rural field teams to log farm expenses, track herds, and analyze cost per lot. Receipts and records are stored locally on the device so field work keeps moving without connectivity.

## Problem & proposal

Manually transcribing paper receipts and reconciling scattered spreadsheets slows down rural operations and obscures the true cost of maintaining each cattle lot. AgroGest unifies expense capture, supervisor review, and lot-level cost indicators in a single workflow.

Built for the FIAP Global Solution 2026 theme (**smart agriculture and rural development**), the goal is to cut administrative rework and surface clear, reviewable cost data for everyday farm decisions.

## How it works

1. **Capture the receipt.** Take or upload a photo of the expense voucher.
2. **Review AI extraction.** A vision-language model suggests amount, date, and description; the operator confirms or edits every field.
3. **Assign cost allocation.** Select expense category and target cattle lots.
4. **Submit for approval.** Entries follow role-based operational permissions.
5. **Track herd economics.** Approved expenses update cumulative cost, cost per head, and lot-level indicators.

The original receipt image stays linked to each entry. Offline records queue locally and sync automatically once a connection returns (image extraction requires the vision service to be reachable).

<p align="center">
  <img src="agrogest-app/docs/imagens/revisao-comprovante-laranja.png" alt="Receipt review screen in AgroGest showing suggested amount, description, and date for human verification" width="760">
</p>
<p align="center"><em>Demo using a synthetic receipt. Vision extraction pre-fills fields; every entry remains subject to human review.</em></p>

## Target users

- **Producers:** Monitor cost per lot and upcoming farm obligations.
- **Field teams:** Capture daily expenses offline and sync when back in coverage.
- **Partners & managers:** Inspect attached receipts, approve entries, and review audit history.

Expected impact is lower logging friction and better visibility for rural management; field-level productivity or income gains remain to be measured in a live producer pilot.

## Architecture & technologies

| Capability | Implementation in AgroGest |
| --- | --- |
| Computer vision | Receipt photo ingestion and structured field reading |
| Applied AI | Single-step vision extraction (`Qwen3-VL-2B` locally or Cloudflare Workers AI) with mandatory human review |
| Data analytics | Cumulative spend, cost per head, and per-lot cost breakdown |
| Edge cloud | Cloudflare Workers (application & API), D1 (relational data), R2 (receipt object storage), and Workers AI |

Aligned with **UN SDG 2 (Target 2.3)** by improving access to actionable operational data for small and mid-size producers.

## Run locally

With Node 24 and local Docker running, execute from the repository root:

```sh
npm run setup:local
npm run build:web
npm start
```

Open **`http://127.0.0.1:8787/entrar`**. Demo accounts and walkthrough notes are documented in the [local Cloudflare guide](agrogest-app/docs/CLOUDFLARE_LOCAL.md).

- **Local visual AI (optional):** Uses `Qwen3-VL-2B` to read receipt photos and suggest fields in one pass.
- **Cloudflare Workers AI mode:** Runs without Docker or a local GPU.

## Documentation

[Pitch Deck (PDF)](agrogest-app/docs/gs/pitch/agrogest-pitch.pdf) · [Global Solution Requirements](agrogest-app/docs/gs/REQUISITOS_GS.md) · [Project Docs](agrogest-app/docs/README.md) · [Validation History](agrogest-app/docs/HISTORICO_REVISOES.md)
