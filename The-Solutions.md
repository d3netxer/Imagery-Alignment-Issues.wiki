##fixes:

-Since the accuracy between the Bing imagery and the provided imagery can not be compared it would be preferable to georectify the provided imagery to the Bing imagery to reduce confusion of the mappers and not have to re-align exisiting features. ***We are looking for an easy, mostly automatic way to do this, preferably opensource.***

-The offset tool in JOSM could be use to shift the newer imagery to match the exisiting Bing imagery and features. However, this adds a little complexity as the mappers will need to edit using JOSM and the offset tool and download the offsets. Also, many times the offset is not a linear offset. 

-If a sufficient amount of relaiable GPS traces are collected in the field then the new image could be re-georectified using the GPS points. Then this new image would be the most accurate and could be used definitively for tracing. 