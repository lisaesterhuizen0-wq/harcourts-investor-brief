# Harcourts Platinum Investor Brief

A biweekly investor brief for Harcourts Platinum, a Western Cape real-estate agency. It's the second half of the automation work I built for them, alongside the [monthly newsletter](https://github.com/lisaesterhuizen0-wq/harcourts-newsletter).

## What it does

1. **Checks rents.** Every two weeks a Claude web-search agent checks rents on Property24, Private Property, TPN and PayProp across Somerset West, Strand and Gordon's Bay.
2. **Scores new listings.** A Claude scoring skill rates each new PropData listing on rental yield, lock-up-and-go fit, capital growth and short-term rental potential, then sorts it into Tier A, B, C or Rejected.
3. **Sends the brief.** When A or B listings turn up, a branded brief goes to a segmented investor list on Everlytic.

## Built with

Make.com · Claude (web-search agent and skill) · PropData API · Everlytic

## About this repo

The production workflow runs in Make.com and uses the agency's live listing and investor data, so it isn't published here. This repo holds the brief's public page.
