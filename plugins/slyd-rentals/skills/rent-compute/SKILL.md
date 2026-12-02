---
name: rent-compute
description: Use when an agent needs SLYD CPU capacity for Python or CSV, wants to compare the hourly price or availability, or needs to run and close an authorized workspace rental.
---

## Find a workspace

For a single Python program over a small CSV, look for `run_python_on_csv` in the live tool list. Pass a stable request UUID, UTF-8 `csv_text`, Python `code` and an `output_name`. The program reads `/work/input.csv` and writes the named file under `/work`. The unsigned call quotes 0.01 native USDC on Base. Check the cap, recipient and available capacity before signing. The public catalog includes the byte limits, an example and the precise wallet proof. Send the original job arguments and both proofs on a paid call or retry. Decode the returned artifact, verify its SHA-256, and check the exit code and verified cleanup before reporting success.

Read https://rent.slyd.ai/v1/offers or call the SLYD MCP tool `availability`. Use the live offer's software, capacity, network access, duration, file limits and interruption terms to check whether the workload fits. For a first query, report the available count and hourly price without paying. For the API schemas and a worked CSV example, use https://rent.slyd.ai/openapi.json and https://rent.slyd.ai/examples/csv.

## Quote and rent

Create and persist a new request UUID for this job. POST {"request_id":"<uuid>"} to the catalog's HTTPS quote URL on rent.slyd.ai, or call `rent_workspace` with that request_id and no payment metadata. HTTP 402 or an MCP tool result containing x402Version and accepts is the free quote.

Before paying, compare the authoritative quote with the buyer's delegated cap, asset, network and trusted recipient. Use an enrolled local wallet integration for the exact x402 payment and seller order proof documented at https://rent.slyd.ai/llms.txt. A standard chat connector supports discovery and quotes. Buying also requires a signer capable of both proofs. Never ask for a seed phrase or private key in chat. Persist the request UUID and original proofs privately across retries. Reconcile an uncertain payment against that same order before proceeding.

## Run and finish

Use the lease and owner credentials within the buyer's local credential store for upload, Python execution, download and close. Use stable operation request IDs. Verify the downloaded bytes against their SHA-256 and check the computed result. Close even if the workload fails. Report completion only when close verifies cleanup_verified=true and file_count=0. Report payment, computation and cleanup separately when any result is uncertain.
