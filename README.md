# grass-visualization-tools
A collection of GRASS addons for exploratory data analysis and statistical visualization of raster, vector and spatio-temporal data.

![](https://raw.githubusercontent.com/ecodiv/grass-visualization-tools/f7d7ddf52eed9d1f073048f80316ff82755e5112/logo.png)

## What these tools can do for you

- Explore spatial data directly within GRASS, without having to export data to external statistical or visualization software.
- Examine data distributions, variability, outliers and relationships between variables using a range of statistical plots.
- Explore spatial heterogeneity by comparing data distributions and summary statistics across spatial units or categories.
- Visualize temporal patterns, trends and changes in raster time series.
- Create customizable, publication-quality figures for scientific publications, reports and presentations.
- Integrate data exploration and visualization into automated and reproducible geospatial analysis workflows.

The tools are intended for researchers, students and professionals working with spatial data in fields such as ecology, environmental sciences, geography and remote sensing.

## Available addons

| Addon | Description | Maintained in |
|---|---|---|
| `r.barplot` | Bar charts and pie charts of raster category areas or aggregated raster statistics. | GRASS addons | 
| `r.boxplot` | Boxplots of raster values, optionally grouped by spatial zones. | GRASS addons | 
| `r.histogram` | Histograms of raster values. | GRASS addons |
| `r.series.boxplot` | Boxplots of a series of raster layers. | GRASS addons | 
| `r.spiderplot` | Spider (radar) plots for multivariate data exploration. | This repository | 
| `v.boxplot` | Boxplots of vector attribute values. | GRASS addons | 
| `v.scatterplot` | Scatterplots of vector attribute values. | GRASS addons | 
| `t.rast.boxplot` | Boxplots of raster time series. | GRASS addons | 
| `t.rast.line` | Line plots of raster time series. | GRASS addons | 

## Development and distribution

This repository brings together a collection of GRASS addons with a common focus on data exploration and statistical visualization. It serves both as a central entry point for these tools and as a development platform for new visualization methods and functionality.

The collection comprises two types of addons:

- **Officially distributed addons:** addons included in the [GRASS Addons repository](https://github.com/OSGeo/grass-addons). These are maintained upstream and automatically synchronized with this repository. They can be installed using the standard GRASS extension manager.
- **Development addons:** addons maintained directly in this repository. These may include newer or experimental tools and functionality that have not yet been incorporated into the official GRASS Addons repository. 

The aim is to make new tools available to the wider GRASS community through the official GRASS Addons repository where appropriate.

## Installation

### Addons distributed through the official GRASS Addons repository

These addons can be installed using the standard GRASS extension manager, either through the graphical user interface or from the command line, for example:

```bash
g.extension extension=r.boxplot
```

### Addons maintained in this repository

Addons that are not yet available through the official GRASS Addons repository can be installed from their source code using `g.extension` on Linux and macOS. See the [g.extension manual](https://grass.osgeo.org/grass-stable/manuals/g.extension.html) for instructions on installing addons from alternative repositories or local source directories.

Alternatively, addons can be installed manually by following the [compilation and installation instructions](https://grasswiki.osgeo.org/wiki/Compile_and_Install#Addons) on the GRASS Wiki. Installation from alternative sources using `g.extension` on Windows is available in GRASS 8.6+.

## Contributions

Feedback, suggestions for new functionality, bug reports and code contributions are welcome.

For addons maintained in the official GRASS Addons repository, issues and pull requests should preferably be submitted upstream. For addons developed directly in this repository, please use the issue tracker and pull requests of this repository.

## Further information

- [Data exploration and visualization tools on Ecodiv.earth](https://ecodiv.earth/tools/visualisationgrass/)
- [GRASS website](https://grass.osgeo.org/)
- [Official GRASS Addons repository](https://github.com/OSGeo/grass-addons)

## Acknowledgements

The development of various addons in this collection has benefited from my work within the Innovative Bio-monitoring and Climate-robust Landscapes research groups at HAS green academy, as well as from support provided by the research projects [COMBINED](https://www.combined-project.eu/) (NWO project <https://doi.org/10.61686/RBBAE06156> ) and [Save the tiger! Save the Grasslands! Save the Water!](https://savethetiger.nl/) (NWO project <https://doi.org/10.61686/UYHYF97856>).
