# Awesome Scientific Figures [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

> Tools, assets, standards and reading for making the figures that go into papers.

A figure is the part of a paper people look at first and the part authors leave until last.
This list collects what actually helps: drawing tools, plotting libraries for specific figure
types, icon sets you are allowed to publish, the reporting standards journals check against,
and the small literature on doing it well.

`FREE` open access · `OSS` open source · `FREEMIUM` free tier with paid limits · `PAID` no usable free tier

## Contents

- [Illustration and Graphical Abstracts](#illustration-and-graphical-abstracts)
- [Icon and Asset Libraries](#icon-and-asset-libraries)
- [Reporting Diagrams](#reporting-diagrams)
- [Statistical Figures](#statistical-figures)
- [Figure Assembly and Layout](#figure-assembly-and-layout)
- [Color and Accessibility](#color-and-accessibility)
- [Standards and Journal Requirements](#standards-and-journal-requirements)
- [Image Integrity](#image-integrity)
- [Reading](#reading)

## Illustration and Graphical Abstracts

- [Inkscape](https://inkscape.org/) `OSS` - Vector editor. The default answer for hand-drawn scientific figures, and it reads and writes the SVG that plotting libraries emit.
- [BioRender](https://www.biorender.com/) `FREEMIUM` - Life-science illustration with a large curated icon library. Free tier watermarks and restricts publication rights.
- [Mind the Graph](https://mindthegraph.com/) `FREEMIUM` - Illustration templates aimed at graphical abstracts and posters.
- [Figwise](https://figwise.app) `FREEMIUM` - Generates graphical abstracts, conceptual frameworks and common statistical figures from a description or your numbers.
- [LitFigure](https://litfigure.com/) `FREEMIUM` - AI-assisted scientific figure and graphical abstract drafts; three one-time credits after email verification, shared by generation and revisions.
- [Affinity Designer](https://affinity.serif.com/designer/) `PAID` - One-time-purchase vector editor, a common Illustrator replacement in labs.
- [Adobe Illustrator](https://www.adobe.com/products/illustrator.html) `PAID` - Still what most journal production departments expect when they ask for editable vector files.

## Icon and Asset Libraries

Publishing a figure means you need assets you hold the rights to. All of the below are usable in papers; check each license for attribution terms.

- [Bioicons](https://bioicons.com/) `FREE` `OSS` - Several thousand science icons, CC0 / CC-BY, downloadable as SVG.
- [SciDraw](https://scidraw.io/) `FREE` - Peer-shared scientific drawings, mostly neuroscience and animal models, each with an explicit license.
- [Servier Medical Art](https://smart.servier.com/) `FREE` - Large medical and anatomical illustration set under CC-BY.
- [Reactome Icon Library](https://reactome.org/icon-info) `FREE` - Molecular and cellular biology icons, CC-BY.
- [TogoTV Picture Gallery](https://togotv.dbcls.jp/en/pics.html) `FREE` - Life-science illustrations from DBCLS, CC-BY.
- [PhyloPic](https://www.phylopic.org/) `FREE` - Silhouettes of organisms for phylogenies and evolutionary figures.

## Reporting Diagrams

Systematic reviews and trials have to report their flow as a diagram that follows a published standard. These are the tools built for that.

- [PRISMA2020](https://github.com/prisma-flowdiagram/PRISMA2020) `FREE` `OSS` - R package and Shiny app from the PRISMA authors that renders a compliant PRISMA 2020 flow diagram from a spreadsheet.
- [Figwise](https://figwise.app/prisma-flow-diagram-generator) `FREEMIUM` - Browser-based PRISMA 2020 and CONSORT 2010 flow diagram generators; checks the arithmetic between stages.
- [robvis](https://mcguinlu.shinyapps.io/robvis/) `FREE` `OSS` - Risk-of-bias traffic-light and summary plots for Cochrane RoB and ROBINS-I.
- [draw.io](https://app.diagrams.net/) `FREE` `OSS` - General diagramming. Fine for a one-off flow diagram if you are willing to lay it out yourself.
- [Mermaid](https://mermaid.js.org/) `FREE` `OSS` - Diagrams as text. Useful for flowcharts kept under version control alongside a manuscript.

## Statistical Figures

Libraries that produce a specific, recognisable figure type rather than charts in general.

- [survminer](https://github.com/kassambara/survminer) `OSS` - Publication-ready Kaplan-Meier curves with risk tables, on top of `survival`.
- [EnhancedVolcano](https://github.com/kevinblighe/EnhancedVolcano) `OSS` - Volcano plots for differential expression, with sane labelling of significant genes.
- [ComplexHeatmap](https://github.com/jokergoo/ComplexHeatmap) `OSS` - The reference implementation for annotated, clustered heatmaps.
- [metafor](https://wviechtb.github.io/metafor/) `OSS` - Meta-analysis in R, including forest and funnel plots.
- [forestploter](https://github.com/adayim/forestploter) `OSS` - Forest plots treated as a table, which is what reviewers usually want.
- [UpSetR](https://github.com/hms-dbmi/UpSetR) `OSS` - Set intersections, the readable alternative to a six-way Venn diagram.
- [ggtree](https://github.com/YuLab-SMU/ggtree) `OSS` - Phylogenetic trees with data mapped onto them.
- [SciencePlots](https://github.com/garrettj403/SciencePlots) `OSS` - Matplotlib styles matching the look of specific journals.
- [ggpubr](https://github.com/kassambara/ggpubr) `OSS` - Wrappers for the boxplot-with-significance-brackets figure, on top of ggplot2.
- [Seaborn](https://seaborn.pydata.org/) `OSS` - Statistical plotting for Python, with distributions and categorical comparisons handled well.

## Figure Assembly and Layout

Multi-panel figures with the labels journals ask for.

- [patchwork](https://patchwork.data-imaginist.com/) `OSS` - Compose ggplot2 objects with an operator syntax, auto-tag panels A, B, C.
- [cowplot](https://wilkelab.org/cowplot/) `OSS` - Panel assembly and annotation for ggplot2, from the author of *Fundamentals of Data Visualization*.
- [svgutils](https://github.com/btel/svg_utils) `OSS` - Assemble SVG panels from any source in Python, without a GUI.
- [Multipanelfigure](https://cran.r-project.org/package=multipanelfigure) `OSS` - Assemble panels from mixed sources, including bitmaps, into one labelled figure.

## Color and Accessibility

Around one in twelve men has a red-green color vision deficiency. Journals increasingly ask about this.

- [ColorBrewer](https://colorbrewer2.org/) `FREE` - Sequential, diverging and qualitative palettes, filterable by colorblind-safe and print-safe.
- [viridis](https://github.com/sjmgarnier/viridis) `OSS` - Perceptually uniform colormaps that survive grayscale printing.
- [Paul Tol's palettes](https://sronpersonalpages.nl/~pault/) `FREE` - Colorblind-safe qualitative and diverging schemes with the reasoning shown.
- [Okabe-Ito palette](https://jfly.uni-koeln.de/color/) `FREE` - The eight-color set designed for color-deficient viewers; the usual default for categorical data.
- [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/) `FREE` - Upload a finished figure and see it under several color vision deficiencies.
- [colorspace](https://colorspace.r-forge.r-project.org/) `OSS` - Palette construction plus desaturation and CVD emulation for checking your own figures.

## Standards and Journal Requirements

- [EQUATOR Network](https://www.equator-network.org/) - The index of reporting guidelines. Start here to find the standard for your study type.
- [PRISMA 2020](https://www.prisma-statement.org/) - Reporting standard for systematic reviews, including the flow diagram.
- [CONSORT 2010](https://www.equator-network.org/reporting-guidelines/consort/) - Reporting standard for randomised trials, including the participant flow diagram.
- [ARRIVE 2.0](https://arriveguidelines.org/) - Reporting standard for animal research.
- [Nature figure guidelines](https://www.nature.com/nature/for-authors/final-submission) - Concrete numbers for size, resolution and file format; a useful default even for other journals.
- [ICMJE Recommendations](https://www.icmje.org/recommendations/) - Includes the expectations on figure manipulation and on patient-identifiable images.

## Image Integrity

- [Office of Research Integrity: forensic tools](https://ori.hhs.gov/forensic-tools) `FREE` - Droplets and guidance for detecting manipulation in gels and micrographs. Worth running on your own figures before submission.
- [ImageTwin](https://imagetwin.ai/) `PAID` - Automated detection of duplicated and manipulated images, used by publishers at screening.
- [Proofig](https://www.proofig.com/) `PAID` - Same category, also sold to authors for pre-submission self-checks.

## Reading

- [Ten Simple Rules for Better Figures](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003833) - Rougier, Droettboom & Bourne, 2014. Still the best short thing written on the subject.
- [Fundamentals of Data Visualization](https://clauswilke.com/dataviz/) - Claus Wilke. Free online, and unusually clear on figure types that mislead.
- [Points of View](https://www.nature.com/collections/qghhqm) - Bang Wong's Nature Methods column on visual design for biology.
- [Data to Viz](https://www.data-to-viz.com/) - Decision tree from data shape to chart type, with the caveats for each.
- [Better Posters](https://betterposters.blogspot.com/) - Zen Faulkes on conference posters, which is where figures go to be misused.

## Related Lists

- [awesome-scientific-writing](https://github.com/writing-resources/awesome-scientific-writing) - Everything around the text rather than the figures.
- [awesome-research](https://github.com/emptymalei/awesome-research) - Broad list of research tooling.
- [awesome-reproducible-research](https://github.com/leipzig/awesome-reproducible-research) - Making the analysis behind the figure reproducible.

## Contributing

Additions welcome, one entry per pull request. See [contributing.md](contributing.md).

A note on scope: this list includes commercial tools, because most people making figures use
at least one. Every entry carries its pricing tag, and entries are ordered by usefulness rather
than by who submitted them. Figwise is maintained by this list's maintainer and is tagged and
placed on the same terms as everything else.
