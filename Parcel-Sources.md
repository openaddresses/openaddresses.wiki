#### Parcel sources without situs addresses
- [ ] [us-ak-sitka](http://www.mainstreetmaps.com/AK/Sitka/downloads/AK_Sitka_Parcels.zip)
- [ ] [us-ca-humboldt_county](http://humboldtgov.org/276/GIS-Data-Download)
- [ ] [us-de](http://firstmap.gis.delaware.gov/arcgis/rest/services/PlanningCadastre/DE_Parcels/MapServer) (Kent, New Castle, Sussex Counties)
- [ ] [us-il-macoupin](http://services2.bhamaps.com/arcgis/rest/services/AGS_macoupin_co_il_taxmap/MapServer/0)
- [ ] [us-il-williamson](http://services2.bhamaps.com/arcgis/rest/services/AGS_williamson_co_il_taxmap/MapServer/0)
- [ ] [us-la-acadia](http://gis.totaland.com/arcgis/rest/services/AcadiaTax/AcadiaTax/MapServer/2)
- [ ] [us-ms-city_of_pelahatchie] (http://gis.cmpdd.org/arcgis/rest/services/Rankin/Pelahatchie/MapServer/16)
- [ ] [us-nc-randolph](http://www.co.randolph.nc.us/gis/gisData//parcels.zip)
- [ ] [us-nj-city_of_newark](http://njgin.ci.newark.nj.us/arcgis/rest/services/CityBaseMap/8Parcels/MapServer/0)
- [ ] [us-ny-westchester](http://giswww.westchestergov.com/wcgis/MunTaxParcels.htm)
- [ ] [us-pa-allegheny](http://www.pasda.psu.edu/data/alleghenycounty/AlleghenyCounty_Parcels201510.zip)
- [ ] [us-or-columbia](http://www.co.columbia.or.us/departments/assessors-office/assessors-gis-data)

#### Existing open parcel resources
* Many Northeastern US Towns are available here: http://www.caigisonline.com/ArcGIS/rest/services/
* [Federal parcels](http://www.geocommunicator.gov/GeoComm/lsis_home/home/)
* OKFdn has a list of US cities with open parcel data: http://us-city.census.okfn.org/dataset/parcels
* Boulder County, Colorado [Parcels](http://gis.bouldercounty.opendata.arcgis.com/datasets/89ae49d4ddf246388ee5f5e952aa84db_0) and [CSV with Addresses and Parcel ID](http://webpubapps.bouldercounty.org/Assessor/ASR_PublicDataFiles/Owner_Address.csv) [General Info](http://www.bouldercounty.org/dept/assessor/pages/propertydatadownload.aspx)
* Adams County, Iowa (https://adamsgis.integritygis.com/H5/Index.html?viewer=adams)
* Appanoose County, Iowa (http://maps.camavision.com/map/appanooseia)

#### Checked but not very promising: 
* Fairview Industries has a [map of parcel data](http://fairview-industries.com/page7/page7.html) but iandees [reports](https://github.com/openaddresses/machine/issues/77#issuecomment-77898280) on 2015/03/09 that many of the URLs 404
* The [GIS Inventory System](http://gisinventory.net/map.html?map_view=national_cadastral_map&cad_map_view=2#3/45.35/-111.35) from the National States Geographic Information Council has coverage of hundreds of areas

#### Potential parcel exploration workflows

1. Pull all sources with geometry type `Polygon` (leave out `Polygon 2.5D` for now) 
2. Skim through fields and file names for indications they _aren't_ parcel data (unless trend suggests most aren't) 
