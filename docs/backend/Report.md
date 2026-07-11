# Report Generation

## Overview

WasteWise produces a downloadable PDF report summarizing a completed
analysis: inputs, scores, charts, and a location map. The pipeline
runs the Analysis Engine, hands the result to a PDF composer built on
top of QuestPDF, and returns the resulting file to the client.

Two supporting pieces feed content into that PDF:

- A charting module built on ScottPlot.
- A map renderer built on SkiaSharp and GeoServer.

## Entry Point

`Report.GenerateAnalysisReport`, in the `Reporting` namespace, is the
endpoint handler behind report generation. Given an
`IAnalysisService`, it returns a delegate that:

1. Runs the analysis for the given input (`Controller.RunAnalysis`),
   producing an `AnalysisResultIncludingInputDto`.
2. Passes that result to `AnalysisReport.Generate`, which returns the
   PDF as a `byte[]`.
3. Writes those bytes to `report.pdf` on the server's local
   filesystem, in addition to returning them to the caller.
4. Returns the bytes as a file download named `report.pdf`.

## PDF Composition

`AnalysisReport.Generate` is the composition root for the PDF itself:
it takes the full analysis result and assembles it into a
document.

The page-level composers behind it (`FrontPageComposer`,
`IntroComposer`, `Part1Composer`, and the `EnergyRecovery` composers)
build the individual sections of the report, using shared layout
building blocks (`Section`, `Table`, `Components`, `Fonts`,
`CustomColors`) for visual consistency across pages, as already noted
in the [Backend Overview](Overview.md).

## Chart Generation

`GenerateDiagrams` produces the chart images embedded in the report,
using the ScottPlot library. It exposes three chart types:

| Diagram Type         | Description                                                                                                                                                                                                                         |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `GenerateBarChart`   | One bar per business model, with value labels on each bar and an optional fixed Y-axis maximum.                                                                                                                                     |
| `GenerateRadarChart` | A multi-axis radar plot comparing business models across a set of metric labels, with a semi-transparent fill per series.                                                                                                           |
| `TrendDiagram`       | A line chart plotting a metric over the years of the plant's projected lifetime, one line per business model, built from the same year-keyed dictionaries produced by the financial projection covered in the Analysis Engine page. |

All three chart types share a consistent, three-color palette
(`ModelColors`, from `DiagramColors`), applied by index so that the
same business model is drawn in the same color across every chart in
the report. 

Business model names are abbreviated for axis labels and
legends. Every chart is rendered with a transparent background and
returned as PNG bytes, sized for direct embedding into the PDF.

## Site Map Rendering

`OsmMapRenderer.RenderAsync` produces the location map image shown in
the report, combining a country boundary from GeoServer with an
OpenStreetMap basemap:

1. It fetches the target country's boundary geometry from **GeoServer
   over WFS** (`GetFeature`, filtered by country name, in the
   `wastewise` workspace), selecting the layer by country:
   `ghanacountry_3857` for Ghana, `vietwaste_prj` for Vietnam. Any
   other country name is currently unsupported and causes the render
   to fail.
2. It computes the bounding box of that geometry, and derives a zoom
   level and pixel offset that frame the country with an 8% padding
   margin, panned to leave room for the plant marker and label (30% of
   width to the right, 15% of height toward the top).
3. It downloads the OpenStreetMap tiles covering that view directly
   from `tile.openstreetmap.org`, and composites them onto a canvas
   with SkiaSharp.
4. It masks out everything outside the country boundary with a semi-transparent gray overlay, so the highlighted country stands out against the surrounding map.
5. It draws the plant's marker and name label at the plant's coordinates, and returns the finished image as PNG bytes.

Notice: the basemap tiles come from the public OpenStreetMap tile
service, not from GeoServer; GeoServer is used here only as the source
of the country boundary vector layer.
