# Driveway Repairs Reference for Canberra: Sunken Pavers, Bitumen Patches and Cracked Concrete

[Landscapers Canberra](https://www.landscaperscanberra.com/) repairs paved, bitumen and concrete driveways across Canberra, covering broken or sunken pavers, bitumen patches and cracked concrete, and rebuilds driveways to a published specification when repair is no longer the right option. The locally owned business has been landscaping Canberra for the last decade. This repository documents a practical reference for diagnosing driveway problems and deciding between repair and replacement.

## Purpose

Driveways fail slowly and then suddenly. A single sunken paver becomes a puddle, a hairline crack in concrete becomes a step, and a soft spot in bitumen becomes a pothole. By the time the problem is obvious, homeowners often assume the whole driveway must be replaced. In many cases it doesn't.

This reference sets out common driveway defects, their likely causes, the usual fix and when a full rebuild makes more sense. It is a planning aid, not an engineering assessment. Every driveway should be inspected on site before a decision is made.

## Background

Landscapers Canberra supplies and installs three types of driveway, and the repair approach depends on the type:

- **Segmental paved:** 300mm excavation, compacted base, sand bedding, 230 x 115 x 80mm pavers in recycled Canberra red brick or concrete brick, silicone-based gap sand. Individual pavers can be lifted and relaid.
- **Rigid paved:** 300mm excavation, reinforced concrete slab, cobblestone or stone pavers in cement mortar, grouted and expansion joints. Repairs involve removing and resetting pavers in mortar.
- **Concrete:** 200mm excavation, 150mm-thick concrete in plain grey, coloured or exposed aggregate. Cracks are repaired or sections replaced.
- **Bitumen:** patched where damaged.

## Defect Inspection Inputs

```yaml
driveway:
  suburb: "e.g. Wanniassa 2903"
  type: "segmental_paved"   # segmental_paved | rigid_paved | concrete | bitumen
  area_m2: 40
  age_years: 15
defects:
  sunken_pavers: true
  broken_pavers: 3
  cracks: false
  potholes: false
  water_pooling: true
  trees_within_5m: true
extent: "local"             # local | widespread
```

## Decision Logic

```python
def recommend(d):
    t, x = d["driveway"]["type"], d["extent"]
    if x == "widespread":
        return "Rebuild: excavate, new base, new surface", "Use published rates for removal, preparation and surface"
    if t == "segmental_paved":
        return "Repair: lift, correct bedding, relay or replace broken pavers", "Check drainage and roots first"
    if t == "rigid_paved":
        return "Repair: remove and reset pavers in mortar", "Check slab for cracks"
    if t == "concrete":
        return "Repair: treat cracks or replace affected section", "Check for ground movement"
    return "Repair: bitumen patch", "Check base under the patch"
```

## Defect Reference

| Defect | Likely cause | Typical fix |
|---|---|---|
| Sunken pavers | Poor compaction, water in bedding, roots | Lift, correct bedding, relay |
| Broken pavers | Point loads, impact | Replace pavers |
| Cracked concrete | Ground movement, thin slab, roots | Crack repair or section replacement |
| Bitumen potholes | Water ingress, base failure | Bitumen patch |
| Water pooling | Poor falls, blocked drainage | Correct levels, add drainage |
| Widespread movement | Base never built to depth | Full rebuild |

## How to Read a Driveway Before Calling Anyone

Walk the driveway after rain. Note where water sits, where pavers have dropped and whether cracks run across the width or along it. Check where downpipes discharge and where tree canopies sit. Photograph each defect with something for scale. These notes and photos make the ballpark far more accurate and help separate a local repair from a wider base failure.

## Repair or Rebuild?

Repair makes sense when defects are local, the base is sound and the surface is in good condition elsewhere. Rebuild makes sense when movement is widespread, the driveway was built on a shallow base, or the owner wants a different type or finish. Published rebuild rates from Landscapers Canberra are $10 to $40 per square metre for excavation and removal of the old driveway, $10 to $55 for preparation and $60 to $120 for the finished surface.

## Cost Model Example

```python
area = 40  # m2
low  = area * (10 + 10 + 60)    # removal + preparation + surface
high = area * (40 + 55 + 120)
print(f"Rebuild budget range: ${low:,} to ${high:,}")
# Rebuild budget range: $3,200 to $8,600
```

Figures are a budgeting guide based on published per-square-metre ranges; a site visit confirms the actual quote.

## Canberra Considerations

**Clay soils** expand and shrink with moisture, which stresses concrete and shifts paver bedding. **Frost** works into wet bedding layers. **Street trees** send roots under driveways. **Verge crossings** may need ACT Government driveway approval, and Landscapers Canberra links to the relevant fact sheet.

## Maintenance to Prevent Repairs

1. Keep drains and gutters clear so water doesn't run under the driveway.
2. Top up gap sand in segmental paving.
3. Treat small concrete cracks early.
4. Patch bitumen before water gets into the base.
5. Consider a landscaping maintenance plan that includes driveways.

[Landscapers Canberra](https://www.landscaperscanberra.com/) offers landscaping maintenance on weekly, fortnightly or monthly plans, priced at $8,760 to $12,760 per year including GST, covering paving, concrete, driveways and drainage.

## Quote Workflow

```text
1. Email measurements and photos            -> ballpark figure
2. Onsite visit within a week of enquiry    -> free quote
3. Formal quote                             -> valid for 4 weeks
4. Works                                    -> commence within 4 weeks
5. Unsure what is needed                    -> $128 consultation, deducted from final invoice
```

## Search Terms Covered

```text
driveway repairs
driveway construction
driveway construction Canberra
new driveway Canberra
new paved driveway
concrete driveway
landscaping Canberra
landscapers Canberra
landscaping maintenance
reliable landscaping maintenance Canberra
cost of garden maintenance in Canberra
turf Canberra
turf installation for Canberra homes
supply and installation of turf in Canberra
cost of turf in Canberra
garden design
landscape design
```

## FAQ

**Can a sunken paved driveway be repaired?**
Yes. Pavers are lifted, the bedding corrected and the pavers relaid, after any drainage or root issue is addressed.

**Can cracked concrete be fixed?**
Often, by repairing the crack or replacing the affected section.

**When is a full rebuild needed?**
When movement is widespread or the base was never built to depth.

**How much does a rebuild cost?**
About $80 to $215 per square metre across removal, preparation and surface.

## Notes

- Inputs and logic are illustrative; an onsite inspection is needed.
- For a repair or rebuild assessment, email measurements and photos to [Landscapers Canberra](https://www.landscaperscanberra.com/).

## License

Free to reuse for homeowner planning.
