## Adding a TileLayer from Python

**Will be added in 0.60**

```python
plugin = qgis.utils.plugins.get("TileLayerPlugin")
if plugin:
  from TileLayerPlugin.tiles import BoundingBox, TileLayerDefinition
  #bbox = BoundingBox(-180, -85.05, 180, 85.05)
  layerdef = TileLayerDefinition(u"title", u"attribution", "http://example.com/xyz/{z}/{x}/{y}.png", zmin=1, zmax=18)
  plugin.addTileLayer(layerdef)

else:
  from PyQt4.QtGui import QMessageBox
  QMessageBox.warning(None,
                      u"TileLayerPlugin not installed",
                      u"TileLayerPlugin is not installed. Please install it and try again.")
```
