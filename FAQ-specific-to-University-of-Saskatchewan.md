## Frequently asked questions - USask edition
This page contains only information relevant to the computational infrastructure available at the University of Saskatchewan.

Content:
- [Running Geopandas on Copernicus](#running-geopandas-on-copernicus)

<br></br>
### Running Geopandas on Copernicus
Geopandas has certain geospatial libraries as dependencies. These need to be pre-loaded before Geopandas can be installed and used in a Python environment:

```
module load python/3.7
module load proj/7.0.1
module load geos/3.8.1
module load gdal/3.0.4
virtualenv --no-download geopandas-env
source geopandas-env/bin/activate
pip install --no-index --upgrade pip
pip install --no-index geopandas
deactivate
```