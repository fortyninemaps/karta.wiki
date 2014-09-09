The following script provides a simple demonstration of how *karta* can be used to read and plot a GeoTiff file (using GDAL underneath).

```python
import karta

url = [...]
raster = karta.gtiffread(url)

print(raster.get_extents())
```
