# GPU price report

Latest snapshot: **2027-01-01** · 81 snapshot(s) since 2026-10-10 · 460 quotes today.

## On-demand price per GPU-hour

![On-demand prices](prices.png)

`instance` = whole-VM price divided by GPU count (includes CPU, RAM, networking). `accelerator_only` = GCP's GPU line item, which excludes the VM it's attached to, so it reads lower and **is not directly comparable**.

| gpu_class | provider | price_basis | regions | min | median | max |
|---|---|---|---|---|---|---|
| A100-40GB | azure | instance | 6 | 3.4 | 4.16 | 4.42 |
| A100-80GB | azure | instance | 37 | 3.67 | 4.78 | 8.19 |
| H100 NVL-94GB | azure | instance | 30 | 6.98 | 8.9 | 10.12 |
| H100-80GB | azure | instance | 27 | 12.29 | 15.98 | 23.33 |
| H200-141GB | azure | instance | 32 | 10.6 | 13.52 | 21.2 |

## Spot discount vs on-demand

| gpu_class | provider | pairs | median_discount_pct |
|---|---|---|---|
| A100-40GB | azure | 6 | 78.3 |
| A100-80GB | azure | 104 | 81.5 |
| H100 NVL-94GB | azure | 56 | 79.7 |
| H100-80GB | azure | 27 | 81.5 |
| H200-141GB | azure | 32 | 0.0 |

## Price index

![Price index](index.png)

**A100-40GB**

| snapshot_date | quotes | matched_quotes | median_price | chained_index | median_index |
|---|---|---|---|---|---|
| 2026-10-10 | 6 | 0 | 4.16 | 100.0 | 100.0 |
| 2026-10-11 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-12 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-13 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-14 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-15 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-16 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-17 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-18 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-19 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-20 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-21 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-22 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-23 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-24 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-25 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-26 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-27 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-28 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-29 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-30 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-10-31 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-01 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-02 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-03 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-04 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-05 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-06 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-07 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-08 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-09 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-10 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-11 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-12 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-13 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-14 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-15 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-16 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-17 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-18 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-19 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-20 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-21 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-22 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-24 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-25 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-26 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-27 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-28 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-11-29 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-01 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-02 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-03 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-04 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-05 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-06 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-08 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-09 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-10 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-11 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-12 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-13 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-14 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-15 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-16 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-17 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-18 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-19 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-20 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-21 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-22 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-23 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-24 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-25 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-26 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-27 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-28 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-29 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-30 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2026-12-31 | 6 | 6 | 4.16 | 100.0 | 100.0 |
| 2027-01-01 | 6 | 6 | 4.16 | 100.0 | 100.0 |

**A100-80GB**

| snapshot_date | quotes | matched_quotes | median_price | chained_index | median_index |
|---|---|---|---|---|---|
| 2026-10-10 | 110 | 0 | 4.78 | 100.0 | 100.0 |
| 2026-10-11 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-12 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-13 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-14 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-15 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-16 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-17 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-18 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-19 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-20 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-21 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-22 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-23 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-24 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-25 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-26 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-27 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-28 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-29 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-30 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-10-31 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-01 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-02 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-03 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-04 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-05 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-06 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-07 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-08 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-09 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-10 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-11 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-12 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-13 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-14 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-15 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-16 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-17 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-18 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-19 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-20 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-21 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-22 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-24 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-25 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-26 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-27 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-28 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-11-29 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-01 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-02 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-03 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-04 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-05 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-06 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-08 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-09 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-10 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-11 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-12 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-13 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-14 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-15 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-16 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-17 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-18 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-19 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-20 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-21 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-22 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-23 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-24 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-25 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-26 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-27 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-28 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-29 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-30 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2026-12-31 | 110 | 110 | 4.78 | 100.0 | 100.0 |
| 2027-01-01 | 110 | 110 | 4.78 | 100.0 | 100.0 |

**H100 NVL-94GB**

| snapshot_date | quotes | matched_quotes | median_price | chained_index | median_index |
|---|---|---|---|---|---|
| 2026-10-10 | 58 | 0 | 9.07 | 100.0 | 100.0 |
| 2026-10-11 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-12 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-13 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-14 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-15 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-16 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-17 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-18 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-19 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-20 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-21 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-22 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-23 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-24 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-25 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-26 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-27 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-28 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-29 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-30 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-10-31 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-01 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-02 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-03 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-04 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-05 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-06 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-07 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-08 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-09 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-10 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-11 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-12 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-13 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-14 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-15 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-16 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-17 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-18 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-19 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-20 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-21 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-22 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-24 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-25 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-26 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-27 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-28 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-11-29 | 58 | 58 | 9.07 | 100.0 | 100.0 |
| 2026-12-01 | 60 | 58 | 8.9 | 100.0 | 98.1 |
| 2026-12-02 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-03 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-04 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-05 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-06 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-08 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-09 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-10 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-11 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-12 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-13 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-14 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-15 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-16 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-17 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-18 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-19 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-20 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-21 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-22 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-23 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-24 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-25 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-26 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-27 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-28 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-29 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-30 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2026-12-31 | 60 | 60 | 8.9 | 102.33 | 98.1 |
| 2027-01-01 | 60 | 60 | 8.9 | 102.33 | 98.1 |

**H100-80GB**

| snapshot_date | quotes | matched_quotes | median_price | chained_index | median_index |
|---|---|---|---|---|---|
| 2026-10-10 | 24 | 0 | 15.98 | 100.0 | 100.0 |
| 2026-10-11 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-12 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-13 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-14 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-15 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-16 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-17 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-18 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-19 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-20 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-21 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-22 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-23 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-24 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-25 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-26 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-27 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-28 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-29 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-30 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-10-31 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-01 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-02 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-03 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-04 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-05 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-06 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-07 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-08 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-09 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-10 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-11 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-12 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-13 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-14 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-15 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-16 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-17 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-18 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-19 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-20 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-21 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-22 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-24 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-25 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-26 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-27 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-28 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-11-29 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-01 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-02 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-03 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-04 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-05 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-06 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-08 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-09 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-10 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-11 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-12 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-13 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-14 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-15 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-16 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-17 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-18 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-19 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-20 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-21 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-22 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-23 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-24 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-25 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-26 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-27 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-28 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-29 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-30 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2026-12-31 | 24 | 24 | 15.98 | 100.0 | 100.0 |
| 2027-01-01 | 27 | 24 | 15.98 | 100.0 | 100.0 |

**H200-141GB**

| snapshot_date | quotes | matched_quotes | median_price | chained_index | median_index |
|---|---|---|---|---|---|
| 2026-10-10 | 31 | 0 | 13.25 | 100.0 | 100.0 |
| 2026-10-11 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-12 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-13 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-14 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-15 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-16 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-17 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-18 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-19 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-20 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-21 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-22 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-23 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-24 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-25 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-26 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-27 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-28 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-29 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-30 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-10-31 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-01 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-02 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-03 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-04 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-05 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-06 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-07 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-08 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-09 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-10 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-11 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-12 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-13 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-14 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-15 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-16 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-17 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-18 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-19 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-20 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-21 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-22 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-24 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-25 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-26 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-27 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-28 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-11-29 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-01 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-02 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-03 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-04 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-05 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-06 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-08 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-09 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-10 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-11 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-12 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-13 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-14 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-15 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-16 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-17 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-18 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-19 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-20 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-21 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-22 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-23 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-24 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-25 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-26 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-27 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-28 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-29 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-30 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2026-12-31 | 31 | 31 | 13.25 | 100.0 | 100.0 |
| 2027-01-01 | 32 | 31 | 13.52 | 100.0 | 102.0 |

## Data quality

| severity | check | count |
|---|---|---|
| error | conflicting_duplicate | 38 |
| error | spot_at_or_above_on_demand | 2511 |
| warning | large_price_change | 4 |
| warning | price_outlier | 1199 |

<details><summary>All issues</summary>

| check | severity | snapshot_date | provider | region | instance_type | pricing_model | detail |
|---|---|---|---|---|---|---|---|
| conflicting_duplicate | error | 2026-12-01 | azure | australiaeast | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.870361 to $2.056587 |
| conflicting_duplicate | error | 2026-12-01 | azure | australiaeast | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.740722 to $4.113174 |
| conflicting_duplicate | error | 2026-12-01 | azure | canadacentral | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.587432 to $1.745488 |
| conflicting_duplicate | error | 2026-12-01 | azure | canadacentral | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.174864 to $3.490976 |
| conflicting_duplicate | error | 2026-12-01 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $4.914339 to $5.459616 |
| conflicting_duplicate | error | 2026-12-01 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $9.830632 to $10.921187 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.418336 to $1.56003 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $2.836672 to $3.12006 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $3.537464 to $3.890652 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $7.074928 to $7.781304 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus3 | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $0.002 to $1.396 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus3 | Standard_NC40ads_H100_v5 | on_demand | 2 rows with prices from $0.01 to $6.98 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus3 | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $0.002 to $2.792 |
| conflicting_duplicate | error | 2026-12-01 | azure | eastus3 | Standard_NC80adis_H100_v5 | on_demand | 2 rows with prices from $0.01 to $13.96 |
| conflicting_duplicate | error | 2026-12-01 | azure | indonesiacentral | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.644017 to $1.826141 |
| conflicting_duplicate | error | 2026-12-01 | azure | indonesiacentral | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.287833 to $3.652059 |
| conflicting_duplicate | error | 2026-12-01 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | 2 rows with prices from $10.551811 to $11.600438 |
| conflicting_duplicate | error | 2026-12-01 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $3.250865 to $3.611173 |
| conflicting_duplicate | error | 2026-12-01 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $6.50173 to $7.222346 |
| conflicting_duplicate | error | 2026-12-01 | azure | koreacentral | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $2.025945 to $2.250212 |
| conflicting_duplicate | error | 2026-12-01 | azure | koreacentral | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $4.05189 to $4.500425 |
| conflicting_duplicate | error | 2026-12-01 | azure | malaysiawest | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.987031 to $2.20754 |
| conflicting_duplicate | error | 2026-12-01 | azure | malaysiawest | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.973819 to $4.41481 |
| conflicting_duplicate | error | 2026-12-01 | azure | southcentralus | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.733822 to $1.925724 |
| conflicting_duplicate | error | 2026-12-01 | azure | southcentralus | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.467644 to $3.851448 |
| conflicting_duplicate | error | 2026-12-01 | azure | spaincentral | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $1.692301 to $1.880133 |
| conflicting_duplicate | error | 2026-12-01 | azure | spaincentral | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $3.384602 to $3.760266 |
| conflicting_duplicate | error | 2026-12-01 | azure | switzerlandnorth | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $2.093016 to $2.325573 |
| conflicting_duplicate | error | 2026-12-01 | azure | switzerlandnorth | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $4.188237 to $4.651379 |
| conflicting_duplicate | error | 2026-12-01 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | 2 rows with prices from $10.551811 to $12.886645 |
| conflicting_duplicate | error | 2026-12-01 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $3.313292 to $3.681032 |
| conflicting_duplicate | error | 2026-12-01 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $6.626584 to $7.362064 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $5.247494 to $5.771971 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $10.494988 to $11.543943 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $3.265942 to $3.537464 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $6.531884 to $7.074928 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | 2 rows with prices from $3.915082 to $4.349936 |
| conflicting_duplicate | error | 2026-12-01 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | 2 rows with prices from $7.830164 to $8.699872 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-10 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-11 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-12 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-13 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-14 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-15 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-16 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-17 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-18 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-19 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-20 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-21 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-22 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-23 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-24 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-25 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-26 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-27 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-28 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-29 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-30 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-10-31 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-01 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-02 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-03 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-04 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-05 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-06 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-07 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-08 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-09 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-10 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-11 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-12 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-13 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-14 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-15 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-16 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-17 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-18 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-19 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-20 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-21 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-22 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-24 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-25 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-26 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-27 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-28 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-11-29 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-01 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-02 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-03 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-04 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-05 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-06 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-08 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-09 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-10 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-11 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-12 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-13 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-14 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-15 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-16 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-17 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-18 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-19 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-20 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-21 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-22 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-23 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-24 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-25 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-26 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-27 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-28 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-29 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-30 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2026-12-31 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | australiaeast | Standard_ND96isr_H200_v5 | spot | spot $122.96 vs on-demand $122.96 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | australiasoutheast | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | brazilsouth | Standard_ND96isr_H200_v5 | spot | spot $169.6 vs on-demand $169.6 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | centralus | Standard_ND96isr_H200_v5 | spot | spot $95.824 vs on-demand $95.824 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | eastus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | francecentral | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | germanywestcentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | indonesiacentral | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | italynorth | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | japaneast | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | japanwest | Standard_ND96isr_H200_v5 | spot | spot $131.44 vs on-demand $131.44 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | koreasouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | malaysiawest | Standard_ND96isr_H200_v5 | spot | spot $99.216 vs on-demand $99.216 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | mexicocentral | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | northcentralus | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | northeurope | Standard_ND96isr_H200_v5 | spot | spot $101.76 vs on-demand $101.76 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | norwayeast | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | polandcentral | Standard_ND96isr_H200_v5 | spot | spot $130.592 vs on-demand $130.592 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | southafricanorth | Standard_ND96isr_H200_v5 | spot | spot $123.808 vs on-demand $123.808 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | southcentralus2 | Standard_ND96isr_H200_v5 | spot | spot $93.28 vs on-demand $93.28 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | southeastasia | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | spaincentral | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | swedencentral | Standard_ND96isr_H200_v5 | spot | spot $110.272 vs on-demand $110.272 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | uaenorth | Standard_ND96isr_H200_v5 | spot | spot $121.264 vs on-demand $121.264 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | uksouth | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | ukwest | Standard_ND96isr_H200_v5 | spot | spot $111.088 vs on-demand $111.088 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | usgovarizona | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | usgovvirginia | Standard_ND96isr_H200_v5 | spot | spot $106.0 vs on-demand $106.0 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | westus | Standard_ND96isr_H200_v5 | spot | spot $110.24 vs on-demand $110.24 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | westus2 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| spot_at_or_above_on_demand | error | 2027-01-01 | azure | westus3 | Standard_ND96isr_H200_v5 | spot | spot $84.8 vs on-demand $84.8 |
| large_price_change | warning | 2026-12-02 | azure | eastus3 | Standard_NC40ads_H100_v5 | spot | 99.7% since 2026-12-01 ($0.699 -> $1.396) |
| large_price_change | warning | 2026-12-02 | azure | eastus3 | Standard_NC40ads_H100_v5 | on_demand | 99.7% since 2026-12-01 ($3.495 -> $6.98) |
| large_price_change | warning | 2026-12-02 | azure | eastus3 | Standard_NC80adis_H100_v5 | spot | 99.9% since 2026-12-01 ($1.397 -> $2.792) |
| large_price_change | warning | 2026-12-02 | azure | eastus3 | Standard_NC80adis_H100_v5 | on_demand | 99.9% since 2026-12-01 ($6.985 -> $13.96) |
| price_outlier | warning | 2026-10-10 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-10 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-10 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-10 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-10 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-10 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-10 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-10 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-10 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-10 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-10 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-10 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-10 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-10 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-10 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-10 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-10 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-10 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-10 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-10 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-11 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-11 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-11 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-11 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-11 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-11 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-11 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-11 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-11 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-11 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-11 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-11 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-11 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-11 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-11 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-11 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-11 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-11 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-11 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-11 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-12 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-12 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-12 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-12 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-12 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-12 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-12 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-12 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-12 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-12 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-12 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-12 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-12 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-12 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-12 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-12 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-12 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-12 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-12 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-12 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-13 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-13 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-13 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-13 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-13 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-13 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-13 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-13 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-13 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-13 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-13 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-13 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-13 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-13 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-13 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-13 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-13 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-13 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-13 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-13 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-14 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-14 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-14 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-14 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-14 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-14 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-14 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-14 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-14 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-14 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-14 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-14 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-14 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-14 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-14 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-14 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-14 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-14 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-14 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-14 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-15 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-15 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-15 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-15 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-15 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-15 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-15 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-15 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-15 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-15 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-15 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-15 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-15 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-15 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-15 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-15 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-15 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-15 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-15 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-15 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-16 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-16 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-16 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-16 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-16 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-16 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-16 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-16 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-16 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-16 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-16 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-16 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-16 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-16 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-16 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-16 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-16 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-16 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-16 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-16 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-17 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-17 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-17 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-17 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-17 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-17 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-17 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-17 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-17 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-17 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-17 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-17 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-17 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-17 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-17 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-17 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-17 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-17 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-17 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-17 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-18 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-18 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-18 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-18 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-18 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-18 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-18 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-18 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-18 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-18 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-18 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-18 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-18 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-18 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-18 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-18 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-18 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-18 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-18 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-18 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-19 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-19 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-19 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-19 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-19 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-19 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-19 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-19 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-19 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-19 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-19 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-19 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-19 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-19 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-19 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-19 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-19 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-19 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-19 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-19 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-20 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-20 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-20 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-20 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-20 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-20 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-20 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-20 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-20 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-20 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-20 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-20 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-20 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-20 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-20 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-20 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-20 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-20 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-20 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-20 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-21 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-21 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-21 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-21 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-21 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-21 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-21 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-21 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-21 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-21 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-21 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-21 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-21 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-21 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-21 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-21 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-21 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-21 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-21 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-21 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-22 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-22 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-22 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-22 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-22 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-22 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-22 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-22 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-22 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-22 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-22 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-22 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-22 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-22 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-22 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-22 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-22 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-22 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-22 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-22 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-23 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-23 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-23 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-23 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-23 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-23 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-23 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-23 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-23 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-23 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-23 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-23 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-23 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-23 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-23 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-23 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-23 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-23 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-23 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-23 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-23 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-23 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-24 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-24 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-24 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-24 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-24 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-24 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-24 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-24 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-24 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-24 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-24 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-24 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-24 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-24 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-24 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-24 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-24 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-24 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-24 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-24 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-25 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-25 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-25 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-25 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-25 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-25 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-25 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-25 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-25 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-25 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-25 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-25 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-25 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-25 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-25 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-25 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-25 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-25 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-25 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-25 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-26 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-26 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-26 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-26 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-26 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-26 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-26 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-26 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-26 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-26 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-26 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-26 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-26 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-26 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-26 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-26 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-26 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-26 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-26 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-26 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-27 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-27 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-27 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-27 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-27 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-27 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-27 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-27 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-27 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-27 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-27 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-27 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-27 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-27 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-27 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-27 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-27 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-27 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-27 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-27 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-28 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-28 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-28 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-28 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-28 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-28 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-28 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-28 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-28 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-28 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-28 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-28 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-28 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-28 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-28 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-28 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-28 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-28 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-28 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-28 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-29 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-29 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-29 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-29 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-29 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-29 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-29 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-29 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-29 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-29 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-29 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-29 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-29 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-29 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-29 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-29 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-29 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-29 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-29 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-29 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-30 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-30 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-30 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-30 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-30 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-30 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-30 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-30 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-30 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-30 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-30 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-30 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-30 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-30 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-30 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-30 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-30 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-30 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-30 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-30 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-30 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-30 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-31 | azure | australiaeast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-31 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-10-31 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.88 (modified z=5.8) |
| price_outlier | warning | 2026-10-31 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-31 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.96/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.7) |
| price_outlier | warning | 2026-10-31 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.88 (modified z=4.6) |
| price_outlier | warning | 2026-10-31 | azure | italynorth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-31 | azure | japaneast | Standard_ND96amsr_A100_v4 | spot | $1.53/GPU-hr vs A100-80GB median $0.88 (modified z=3.6) |
| price_outlier | warning | 2026-10-31 | azure | japanwest | Standard_ND96amsr_A100_v4 | spot | $1.64/GPU-hr vs A100-80GB median $0.88 (modified z=4.1) |
| price_outlier | warning | 2026-10-31 | azure | norwayeast | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-31 | azure | polandcentral | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-31 | azure | southafricanorth | Standard_ND96amsr_A100_v4 | spot | $1.54/GPU-hr vs A100-80GB median $0.88 (modified z=3.7) |
| price_outlier | warning | 2026-10-31 | azure | southindia | Standard_ND96amsr_A100_v4 | spot | $1.59/GPU-hr vs A100-80GB median $0.88 (modified z=3.9) |
| price_outlier | warning | 2026-10-31 | azure | switzerlandnorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-31 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-31 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.88 (modified z=5.3) |
| price_outlier | warning | 2026-10-31 | azure | uaenorth | Standard_ND96amsr_A100_v4 | spot | $1.51/GPU-hr vs A100-80GB median $0.88 (modified z=3.5) |
| price_outlier | warning | 2026-10-31 | azure | uksouth | Standard_ND96amsr_A100_v4 | spot | $1.61/GPU-hr vs A100-80GB median $0.88 (modified z=4.0) |
| price_outlier | warning | 2026-10-31 | azure | westus | Standard_NC40ads_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-31 | azure | westus | Standard_NC80adis_H100_v5 | spot | $4.77/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=5.5) |
| price_outlier | warning | 2026-10-31 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-10-31 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.95/GPU-hr vs H100 NVL-94GB median $1.79 (modified z=4.4) |
| price_outlier | warning | 2026-11-01 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-01 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-01 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-01 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-01 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-01 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-01 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-01 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-02 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-02 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-02 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-02 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-02 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-02 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-02 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-02 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-03 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-03 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-03 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-03 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-03 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-03 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-03 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-03 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-04 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-04 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-04 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-04 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-04 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-04 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-04 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-04 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-05 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-05 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-05 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-05 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-05 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-05 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-05 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-05 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-06 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-06 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-06 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-06 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-06 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-06 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-06 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-06 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-07 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-07 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-07 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-07 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-07 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-07 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-07 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-07 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-08 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-08 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-08 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-08 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-08 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-08 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-08 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-08 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-09 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-09 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-09 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-09 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-09 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-09 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-09 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-09 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-10 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-10 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-10 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-10 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-10 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-10 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-11 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-11 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-11 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-11 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-11 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-11 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-12 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-12 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-12 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-12 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-12 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-12 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-13 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-13 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-13 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-13 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-13 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-13 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-14 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-14 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-14 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-14 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-14 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-14 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-15 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-15 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-15 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-15 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-15 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-15 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-16 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-16 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-16 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-16 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-16 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-16 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-17 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-17 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-17 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-17 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-17 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-17 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-18 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-18 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-18 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-18 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-18 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-18 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-19 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-19 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-19 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-19 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-19 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-19 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-20 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-20 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-20 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-20 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-20 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-20 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-21 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-21 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-21 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-21 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-21 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-21 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-22 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-22 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-22 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-22 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-22 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-22 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-24 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-24 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-24 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-24 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-24 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-24 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-25 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-25 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-25 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-25 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-25 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-25 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-26 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-26 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-26 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-26 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-26 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-26 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-27 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-27 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-27 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-27 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-27 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-27 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-28 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-28 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-28 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-28 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-28 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-28 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-11-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-11-29 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-29 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.9) |
| price_outlier | warning | 2026-11-29 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-29 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=4.7) |
| price_outlier | warning | 2026-11-29 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-11-29 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $4.35/GPU-hr vs H100 NVL-94GB median $1.84 (modified z=3.8) |
| price_outlier | warning | 2026-12-01 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-01 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.2) |
| price_outlier | warning | 2026-12-01 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=3.8) |
| price_outlier | warning | 2026-12-01 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=3.8) |
| price_outlier | warning | 2026-12-01 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $5.46/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.2) |
| price_outlier | warning | 2026-12-01 | azure | eastus3 | Standard_NC40ads_H100_v5 | on_demand | $0.01/GPU-hr vs H100 NVL-94GB median $8.73 (modified z=-45.7) |
| price_outlier | warning | 2026-12-01 | azure | eastus3 | Standard_NC40ads_H100_v5 | spot | $0.0/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=-27.2) |
| price_outlier | warning | 2026-12-01 | azure | eastus3 | Standard_NC80adis_H100_v5 | on_demand | $0.0/GPU-hr vs H100 NVL-94GB median $8.73 (modified z=-50.4) |
| price_outlier | warning | 2026-12-01 | azure | eastus3 | Standard_NC80adis_H100_v5 | spot | $0.0/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=-29.9) |
| price_outlier | warning | 2026-12-01 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.5) |
| price_outlier | warning | 2026-12-01 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.1) |
| price_outlier | warning | 2026-12-01 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.5) |
| price_outlier | warning | 2026-12-01 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.25/GPU-hr vs H100 NVL-94GB median $1.88 (modified z=4.1) |
| price_outlier | warning | 2026-12-02 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-02 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-02 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-02 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-02 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-02 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-02 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-02 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-02 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-02 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-02 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-02 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-02 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-02 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-02 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-02 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-03 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-03 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-03 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-03 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-03 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-03 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-03 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-03 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-03 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-03 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-03 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-03 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-03 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-03 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-03 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-03 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-04 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-04 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-04 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-04 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-04 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-04 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-04 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-04 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-04 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-04 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-04 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-04 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-04 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-04 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-04 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-04 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-05 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-05 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-05 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-05 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-05 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-05 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-05 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-05 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-05 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-05 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-05 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-05 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-05 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-05 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-05 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-05 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-06 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-06 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-06 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-06 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-06 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-06 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-06 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-06 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-06 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-06 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-06 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-06 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-06 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-06 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-06 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-06 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-08 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-08 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-08 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-08 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-08 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-08 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-08 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-08 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-08 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-08 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-08 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-08 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-08 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-08 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-08 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-08 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-09 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-09 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-09 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-09 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-09 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-09 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-09 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-09 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-09 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-09 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-09 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-09 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-09 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-09 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-09 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-09 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-10 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-10 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-10 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-10 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-10 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-10 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-10 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-10 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-10 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-10 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-10 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-10 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-10 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-10 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-10 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-11 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-11 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-11 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-11 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-11 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-11 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-11 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-11 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-11 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-11 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-11 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-11 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-11 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-11 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-11 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-12 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-12 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-12 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-12 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-12 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-12 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-12 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-12 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-12 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-12 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-12 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-12 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-12 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-12 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-12 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-13 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-13 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-13 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-13 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-13 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-13 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-13 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-13 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-13 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-13 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-13 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-13 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-13 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-13 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-13 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-14 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-14 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-14 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-14 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-14 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-14 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-14 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-14 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-14 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-14 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-14 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-14 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-14 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-14 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-14 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-15 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-15 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-15 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-15 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-15 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-15 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-15 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-15 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-15 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-15 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-15 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-15 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-15 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-15 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-15 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-16 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-16 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-16 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-16 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-16 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-16 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-16 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-16 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-16 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-16 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-16 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-16 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-16 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-16 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-16 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-17 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-17 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-17 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-17 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-17 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-17 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-17 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-17 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-17 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-17 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-17 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-17 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-17 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-17 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-17 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-18 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-18 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-18 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-18 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-18 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-18 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-18 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-18 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-18 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-18 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-18 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-18 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-18 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-18 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-18 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-19 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-19 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-19 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-19 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-19 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-19 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-19 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-19 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-19 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-19 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-19 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-19 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-19 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-19 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-19 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-20 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-20 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-20 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-20 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-20 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-20 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-20 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-20 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-20 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-20 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-20 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-20 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-20 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-20 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-20 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-21 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-21 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-21 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-21 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-21 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-21 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-21 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-21 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-21 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-21 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-21 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-21 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-21 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-21 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-21 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-22 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-22 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-22 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-22 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-22 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-22 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-22 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-22 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-22 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-22 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-22 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-22 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-22 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-22 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-22 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-23 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-23 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-23 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-23 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-23 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-23 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-23 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-23 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-23 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-23 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-23 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-23 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-23 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-23 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-23 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-23 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-24 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-24 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-24 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-24 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-24 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-24 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-24 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-24 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-24 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-24 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-24 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-24 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-24 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-24 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-24 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-25 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-25 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-25 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-25 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-25 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-25 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-25 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-25 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-25 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-25 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-25 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-25 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-25 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-25 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-25 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-26 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-26 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-26 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-26 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-26 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-26 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-26 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-26 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-26 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-26 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-26 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-26 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-26 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-26 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-26 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-27 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-27 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-27 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-27 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-27 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-27 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-27 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-27 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-27 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-27 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-27 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-27 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-27 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-27 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-27 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-28 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-28 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-28 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-28 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-28 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-28 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-28 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-28 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-28 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-28 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-28 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-28 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-28 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-28 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-28 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-29 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-29 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-29 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-29 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-29 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-29 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-29 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-29 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-29 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-29 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-29 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-29 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-29 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-29 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-29 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-30 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-30 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-30 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-30 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-30 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-30 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-30 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-30 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-30 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-30 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-30 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-30 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-30 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-30 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-30 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-30 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-31 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2026-12-31 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.97 (modified z=3.7) |
| price_outlier | warning | 2026-12-31 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-31 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=7.2) |
| price_outlier | warning | 2026-12-31 | azure | eastus2 | Standard_NC40ads_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-31 | azure | eastus2 | Standard_NC80adis_H100_v5 | spot | $3.89/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.6) |
| price_outlier | warning | 2026-12-31 | azure | japaneast | Standard_NC40ads_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-31 | azure | japaneast | Standard_NC80adis_H100_v5 | spot | $3.25/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-31 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-31 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $3.31/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.5) |
| price_outlier | warning | 2026-12-31 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-31 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=8.3) |
| price_outlier | warning | 2026-12-31 | azure | westus2 | Standard_NC40ads_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-31 | azure | westus2 | Standard_NC80adis_H100_v5 | spot | $3.27/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=4.4) |
| price_outlier | warning | 2026-12-31 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2026-12-31 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.69 (modified z=5.7) |
| price_outlier | warning | 2027-01-01 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | on_demand | $8.19/GPU-hr vs A100-80GB median $4.78 (modified z=3.6) |
| price_outlier | warning | 2027-01-01 | azure | brazilsouth | Standard_ND96amsr_A100_v4 | spot | $2.11/GPU-hr vs A100-80GB median $0.92 (modified z=4.5) |
| price_outlier | warning | 2027-01-01 | azure | centralindia | Standard_NC40ads_H100_v5 | spot | $4.91/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=5.6) |
| price_outlier | warning | 2027-01-01 | azure | centralindia | Standard_NC80adis_H100_v5 | spot | $4.92/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=5.6) |
| price_outlier | warning | 2027-01-01 | azure | germanynorth | Standard_ND96amsr_A100_v4 | spot | $1.78/GPU-hr vs A100-80GB median $0.92 (modified z=3.6) |
| price_outlier | warning | 2027-01-01 | azure | switzerlandnorth | Standard_ND96isr_H200_v5 | spot | $3.03/GPU-hr vs H200-141GB median $13.25 (modified z=-9.9) |
| price_outlier | warning | 2027-01-01 | azure | switzerlandwest | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.92 (modified z=4.1) |
| price_outlier | warning | 2027-01-01 | azure | uaecentral | Standard_ND96amsr_A100_v4 | spot | $1.96/GPU-hr vs A100-80GB median $0.92 (modified z=4.1) |
| price_outlier | warning | 2027-01-01 | azure | westeurope | Standard_NC40ads_H100_v5 | spot | $4.05/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=4.5) |
| price_outlier | warning | 2027-01-01 | azure | westeurope | Standard_NC80adis_H100_v5 | spot | $4.05/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=4.5) |
| price_outlier | warning | 2027-01-01 | azure | westus | Standard_NC40ads_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=6.5) |
| price_outlier | warning | 2027-01-01 | azure | westus | Standard_NC80adis_H100_v5 | spot | $5.77/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=6.5) |
| price_outlier | warning | 2027-01-01 | azure | westus3 | Standard_NC40ads_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=4.3) |
| price_outlier | warning | 2027-01-01 | azure | westus3 | Standard_NC80adis_H100_v5 | spot | $3.92/GPU-hr vs H100 NVL-94GB median $1.78 (modified z=4.3) |

</details>

## Rows filtered during cleaning

| provider | reason | count |
|---|---|---|
| azure | windows_license_included | 642 |
| azure | price_type_devtestconsumption | 632 |
| azure | price_type_reservation | 477 |
| azure | low_priority_batch | 184 |
