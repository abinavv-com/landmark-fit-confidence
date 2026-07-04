# Fit Confidence — Pre-Purchase Return-Risk Scoring

A fit-confidence prototype built for Landmark Group to reduce apparel returns before they happen.

## The problem

The #1 blocker to buying apparel online isn't price or selection — it's "I don't know if it'll look good on *me*." That uncertainty drives returns, and returns quietly eat margin.

## What this does

A short profile quiz (height range, body-type, fit preference) filters a pool of synthetic tagged fit-reviews (body profile + keep/return outcome + fit note) for each of 15 synthetic apparel products, computing a genuine confidence score — the "keep rate" among reviewers who match your actual profile. Change your profile and every product's score and fit notes recompute live, because the underlying filter is real, not a static number per product.

## Run it

Single self-contained HTML file, no build step, no server, no dependencies beyond a Google Fonts import (falls back to system fonts offline).

```
open index.html
```

## Status

Prototype / concept demo built with synthetic data ahead of a Landmark Group scoping call. Not connected to real review or sizing systems.
