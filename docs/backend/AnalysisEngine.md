# Analysis Engine and Calculation Modules

The Analysis Engine is the calculation core of WasteWise. Given a
single scenario definition (the site location, the technology context,
and a set of 3 Business Models), it produces a ranked,
multi-dimensional result for each business model, covering technology,
environment, people, health, institutions, markets, and finance.

The engine is exposed through `IAnalysisService`:

```csharp
Task<List<AnalysisResultPerBusinessModel>> Analysis(AnalysisInputModel inputModel);
```

A single call evaluates the 3 Business Models supplied in the input
and returns one result per business model, each carrying its own
`Indexes` (the full set of domain scores) and its own
`FeasibilityIndex` (a single ranking score). The list returned by
`Analysis` is the raw material both for the results shown in the UI
and for the PDF report.


```mermaid
flowchart TD
    Input["AnalysisInputModel<br/>(scenario + RRR Objective + Business Models)"]

    subgraph Engine["Analysis Engine"]
        direction TB

        McdmRef[("McdmDb<br/>MCDA reference scores")]

        subgraph PerBM["Per Business Model"]
            direction TB
            RRP["ResourceRecoveryPotential<br/>Energy or Nutrient case"]
            GHG["GreenHouseGases<br/>Calculation"]
            FinProj["FinancialProjection<br/>year-by-year cash flow"]
            FinCalc["FinancialIndicatorsCalculator<br/>IRR (Excel.FinancialFunctions)"]
            FinInd["FinancialIndicators<br/>NPV / IRR / ROI / BCR / Payback"]
            IntInd["InternalIndicators<br/>(traceability values)"]
            BuildIdx["Indexes.BuildIndexes"]

            FinProj --> FinCalc
            FinProj --> FinInd
            FinCalc --> FinInd
            FinProj --> IntInd

            McdmRef --> BuildIdx
            RRP --> BuildIdx
            GHG --> BuildIdx
            FinInd --> BuildIdx
            IntInd --> BuildIdx
        end

        FeasIdx["FeasibilityIndex Calculation<br/>(TOPSIS across all Business Models)"]
    end

    Result["AnalysisResultPerBusinessModel<br/>(BusinessModel, Indexes, FeasibilityIndex)"]

    Input --> PerBM
    BuildIdx -->|"Indexes<br/>(one per Business Model)"| FeasIdx
    FeasIdx -->|"ranked by closeness ratio"| Result
    BuildIdx -.->|"Indexes"| Result

    style McdmRef fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
```

## Input Model

`AnalysisInputModel` captures everything the engine needs for a
scenario:

* The plant identity and location (`WTFName`, `Latitude`, `Longitude`,
`CountryName`, `District`).
* The waste stream (`WasteCategory`, `WasteType`, `WasteQuantity`,
`WasteCollectionEfficiency`).
* The plant configuration (`ScaleOfPlantValue`, `PlantCapacityFactor`,
 `ExpectedLifeOfPlant`, `FuelType`), logistics (`AvgDistanceTraveled`,
 `TruckCapacity`).
* The target output (`ValueAddedProductType`).
* The list of Business Models to evaluate (`List<BusinessModel>`).
* The **RRR Objective** (`RRRObjectiveModel`).

The RRR Objective is a set of user-defined weights:

- `Technology`
- `People`
- `Environment`
- `Finance`
- `InstitutionsAndMarket`

Each is a `Percentage` expressing how much the user cares about each
domain. This directly drives the ranking produced by the Feasibility
Index (see below).

Several value types in this model are small wrapper records rather
than raw primitives (`Percentage`, `WasteCollectionEfficiency`,
`PlantCapacityFactor`, `BusinessModel`), each validating its own
constraints at construction time (e.g. `Percentage.Of` rejects values
outside 0–100). This avoids passing unvalidated raw `decimal`/`int`
values around the calculation pipeline.

## Output Model

For each business model, the engine returns an `AnalysisResultPerBusinessModel`, composed of:

| Element            | Description                                                 |
|--------------------|-------------------------------------------------------------|
| `BusinessModel`    | which business model this result belongs to                 |
| `Indexes`          | the full set of domain results (see below)                  |
| `FeasibilityIndex` | the single aggregated ranking score for this business model |

`Indexes` groups the results by domain:

| Element              | Description                                                                                                                                                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `TechnologyResult`   | operational reliability, resource recovery potential, technology maturity/readiness, compatibility, complexity, and nutrient recovery potentials (nitrogen/phosphorus/potassium) |
| `EnvironmentResult`  | water/land/energy use, noise and odour pollution risk, waste diversion rate, biodiversity impact, and net GHG                                                                    |
| `PeopleResult`       | job creation potential, gender/youth inclusion, social acceptance                                                                                                                |
| `HealthResult`       | occupational health & safety, health mitigation capacity                                                                                                                         |
| `InstitutionsResult` | policy/institutional support, regulatory compliance ease, financial/incentive mechanisms, land access & tenure security                                                          |
| `MarketsResult`      | market demand, price competitiveness, market infrastructure/distribution, market accessibility/inclusiveness, standards/certification/buyer confidence                           |
| `FinanceResult`      | NPV, IRR, ROI, benefit-to-cost ratio, payback period                                                                                                                             |
| `InternalIndicators` | a detailed, non-domain-specific record of every intermediate value computed during the run (see below)                                                                           |

Most of the individual scores in `TechnologyResult`, `EnvironmentResult`, `PeopleResult`, `HealthResult`, `InstitutionsResult`, and `MarketsResult` are `WithWeight` values: meaning each score carries its own weight from the MCDA reference data (`McdmDb`), rather than being a bare number. This weight is what the Feasibility Index calculation consumes when composing domain scores.

## Calculation Flow

`Indexes.BuildIndexes` is the assembly point where the results of the individual calculation modules are combined into the final `Indexes` for a single business model. It takes:

| Element               | Description                                                                                                                                                              |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `McdmDbModel`         | the MCDA reference scores for technology, environment, people, institutions, and markets (looked up from the `McdmDb` reference data, not computed by the engine itself) |
| `Potential`           | the resource recovery potential result (energy or nutrients: see below)                                                                                                  |
| `FinancialIndicators` | the computed financial metrics                                                                                                                                           |
| `GHGResult`           | the computed greenhouse gas result                                                                                                                                       |
| `InternalIndicators`  | the full set of intermediate calculated values                                                                                                                           |

The Analysis Engine runs this assembly once per business model, then computes the Feasibility Index across the full set of results so that business models can be ranked against each other.

## Plant Scale

`ScaleOfPlant` maps the plant's configured scale (500 / 2000 / 10000, corresponding to Small / Medium / Large) to a **scaling factor** (1 / 0.7 / 0.5 respectively) used elsewhere in the pipeline to reflect economies of scale as plant size increases. This mapping is fixed: any other scale value throws.

## Resource Recovery Potential & Greenhouse Gas Calculations

The `ResourceRecoveryPotential` module produces a `Potential` result, modeled as a discriminated result type with two cases:

- `EnergyPotentialCase`: a single `Potential` value, used when the scenario targets energy recovery
- `NutrientPotentialCase`: `Total`, `NitrogenPotential`, `PhosphorusPotential`, `PotassiumPotential`, used when the scenario targets nutrient recovery

`Indexes.BuildIndexes` pattern-matches on this result to populate `TechnologyResult.ResourceRecoveryPotential` and the nitrogen/phosphorus/potassium fields, zeroing out the nutrient fields for an energy scenario and vice versa.

The `GreenHouseGases` module produces a `GHGResult`, whose `GHG` value feeds directly into `EnvironmentResult.NetGHG`.

## Financial Indicators

The `FinancialIndicators` module produces the `FinanceResult` values (NPV, IRR, ROI, benefit-to-cost ratio, payback period) from a year-by-year financial projection of the plant's operation.

**Projection.** `FinancialProjections.ProjectNextYears` builds the
plant's cash flow year by year from a `ProjectionInputs` record (total
capital cost, base electricity generated, base selling price, base
tipping fees, base operational cost, escalation rate, discount rate):

- Year 1 is the first operating year, with the total capital cost
  applied as a negative cash flow (`-totalCapitalCost`).
- Each subsequent year escalates selling price, tipping fees, and operational cost by the configured escalation rate, computes revenue, profit, cash flow, cumulative cash flow, a discounted cash flow (using the discount rate), and ROI for that year.

The result is a `FinancialAnalysis`, a `Dictionary<int,
YearFinancialAnalysis>` keyed by year: this is the same structure
surfaced inside `InternalIndicators.FinancialAnalysis` and used later
in the reporting pipeline to chart cash flow over the plant's
lifetime.

**IRR.** `FinancialIndicatorsCalculator.Irr` computes the Internal
Rate of Return from the full cash flow series using the
`Excel.FinancialFunctions` library (the same IRR algorithm Excel
uses). If the calculation fails: e.g. no sign change in the cash flow
series: the error is logged through Serilog and `-1` is returned as a
sentinel value rather than throwing.

All financial calculations use `decimal` throughout (not `double`),
consistent with the rest of the engine's emphasis on precision for
monetary values; `DecimalMath` supplies the power function
(`DecimalMath.Pow`) needed for compounding and discounting, since
`decimal` has no built-in exponentiation.

## Feasibility Index

The `FeasibilityIndex` module produces the single ranking score used
to compare business models against each other for the same
scenario. It implements a **TOPSIS-style multi-criteria decision
method** (Technique for Order of Preference by Similarity to Ideal
Solution), run once across *all* business models being evaluated in
the same `Analysis` call:

1. **Composite domain scores.** For each business model, a composite
   score is computed per domain (Environment, Technology, Finance,
   People, Institutions) by summing the weighted MCDA sub-criteria for
   that domain. For a handful of metrics that vary numerically across
   business models rather than coming from fixed MCDA weights:
   resource recovery potential, IRR, ROI, benefit-to-cost ratio,
   payback period, and net GHG: a **relative factor** is computed
   instead (`Factor`, in `Calculation.cs`): each business model's
   value is min-max rescaled against the range of values across *all*
   business models being compared, into a 1–5 scale, then weighted.
2. **Normalization.** Domain scores are normalized across business
   models by vector normalization (`Scale`): each score is divided by
   the square root of the sum of squares of that domain's scores
   across all business models.
3. **RRR Objective weighting.** The normalized domain scores are then
   multiplied by the user's RRR Objective weights
   (`ApplyRRRObjective`): this is where the user's stated priorities
   (technology vs. environment vs. finance vs. people
   vs. institutions/markets) directly influence the ranking.
4. **Ideal solution.** For each domain, the best (`Max`) and worst
   (`Min`) value across all business models is identified (`Ideals`).
5. **Separation measures.** For each business model, the squared
   distance from the ideal best and ideal worst is computed per
   domain, then summed across domains (`SeparationMeasures`, `Sum`).
6. **Closeness ratio & ranking.** Each business model receives a ratio
   of `distance from worst / (distance from worst + distance from
   best)`: the classic TOPSIS closeness coefficient. Business models
   are ordered by this ratio, descending, and rounded to two decimal
   places to produce the final `FeasibilityIndex` (`OrderAndRound`).

Because this method is inherently comparative: a business model's
factors and ideal points depend on the full set of business models
being evaluated: the Feasibility Index cannot be computed for a single
business model in isolation; it always requires the complete set of
candidates from the same `Analysis` call.

## Internal Indicators

`InternalIndicators` is a flat record carrying the full set of
intermediate values computed during a run: plant scale, technology
efficiency, CAPEX/OPEX (total and per ton), waste characteristics
(quantity, total solids, bulk density), fuel and energy figures (LHV,
calorific value, consumption, emission factor), electricity
generated/consumed/net, transport figures (vehicle waste volume,
number of trips, distance covered, area covered), landfill gas yield,
process emissions, and the full `FinancialAnalysis` year-by-year
projection.
