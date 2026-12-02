---
name: rent-compute
description: Check live compute availability and get a free price quote for running Python on a small CSV. Use when checking whether a CSV job fits a budget or workload limit.
---

For a CSV price or fit question, call `quote_python_csv` with an empty object. The quote needs no customer data. Compare the returned input, source, output and execution limits with the user's task. Report the unit price, currency, network and observation time. If capacity is zero, the offer is unlisted or the lookup fails, report that status without quoting a cached price.

For current capacity, call `check_availability` with an empty object. Report availability for the requested offer. Products can share slots, so treat each count separately. Both tools are informational. A free quote reserves no capacity.
