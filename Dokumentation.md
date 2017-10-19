# ogr2ogr
Kommandoer til at konvertere filer med [GDALs ogr2ogr](http://www.gdal.org/ogr2ogr.html)
## shp -> dxf (3d)
```ogr2ogr -f "dxf" /path/to/output_file.dxf /path/to/input_file.shp -zfield elev```
