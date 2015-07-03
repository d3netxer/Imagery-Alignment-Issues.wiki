-Since the accuracy between the Bing imagery and the provided imagery can not be compared it would be preferable to align the provided imagery to the Bing imagery to reduce confusion of the mappers and not have to re-align exisiting features. ***We are looking for an easy, mostly automatic way to do this, preferably opensource.***

-The offset tool in JOSM could be used to shift the newer imagery to match the exisiting Bing imagery and features. However, this adds complexity as the mappers will need to edit using JOSM and the offset tool and download the offsets. Also, many times the offset is not a linear offset. 

-If a sufficient amount of relaiable GPS traces are collected in the field then the new image could be re-georectified using the GPS points. Then this new image would be the most accurate and could be used definitively for tracing. 

-ArcGIS has the Georeferencing toolbar and QGIS has the Georeference plugin. Both do practically the same thing. This solution can work well in many cases, particularly when the area you need to align is a small area. You might need to add many control points for a large imagery strip to produce a result that has consistent results across the whole imagery strip.

-The Georeferencing tools would work a lot better if many control points could be automatically created. Maybe their is software that already does this? Software that aligns images together could possibly exist in photo-editing software. Or maybe the way to do it is to create our own [Rubbersheeting Software](https://github.com/d3netxer/georectifying_tools/wiki/Create-rubbersheeting-software) or extension to the QGIS Georeference plugin?  

What if we had both the original TMS and the one we provide; and use the same process as the NYPL uses to georeference maps?

http://www.nypl.org/blog/2015/01/05/web-maps-primer
