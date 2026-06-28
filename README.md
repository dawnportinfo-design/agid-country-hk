# Hong Kong AGID Country Pack

Seed repository for Hong Kong (HK).

## Purpose

This repo defines the safe AGID country model, postal status, source policy, quality gates, and synthetic conformance fixtures for Hong Kong. It is not a dump of personal addresses.

## Postal status

`no-postal-code-strong-geo-oss`

## Address model

1. `territory`
2. `district`
3. `area`
4. `street_or_estate`
5. `building_or_place`
6. `unit`

## Notes

No postal-code system. AGID, district, building/place candidates, and map evidence are primary.

## Privacy boundary

This repo stores AGID-compatible rules and metadata only. It must not contain personal address records, recipients, private coordinates, proof witnesses, private keys, or connector secrets.
