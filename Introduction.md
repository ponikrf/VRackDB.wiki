VRackDB is an **In Memory** database designed for storing time series (graphs). The database shows itself especially well in building graphs on the basis of constantly coming data.

Features: 
 - Very simple/economical/fast
 - Stores data in memory. If you close the program, the data will be lost
 - Always returns data as a graph. 
 - Has a simple query format
 - Aggregation and data modifiers
 - Reserves metric memory, subsequent addition of metric data does not increase memory consumption

What tasks does this base solve?
=============================

It is not always obvious how difficult it is to work with graphs until you try it yourself. Let's imagine that you need to generate a graph about your application's memory consumption. You would like to see dynamics on a small distance and general trends on a large distance.

If you write the current memory state to the array:
 - Memory consumption will increase depending on the number of iterations of the data being collected. If you delete data after a certain amount of data has been acquired, you will not be able to plot a long distance graph
 - Even though you can use timers to collect data, your data will be time-shifted, sometimes dramatically, sometimes imperceptibly, it all depends on the CPU utilization. This non-linearity negatively affects the graph display
 - To get data for a certain time period, you need to almost completely search your data set. If the value is not that much, this is not a problem. But as the amount of data increases, this method will get slower and slower.
 - A normal informative graph usually holds between 120 and 1200 points. Increasing the number of points in a graph can make it too dense and not informative. Another problem with very dense charts is performance. Therefore, you will need to simplify the chart in some way before displaying it.

Of course, this is only an example of a task. But even on such a seemingly simple task there are many rather complex problems. To these problems can be added aggregation problem, multiple metrics storage system, storage systematization, search, etc.

If you need to build graphs that don't make sense after the application is closed - VRackDB may be a good tool for you. 

Here are some examples of VRackDB applications:
 - Plotting a graph of a file download
 - Analyzing application memory consumption
 - Diagnose latency of HTTP/API/WebScoket and other requests
 - Quantitative analysis of successful/unsuccessful operations per time interval 
 - Applications for SOC computers and devices based on them (multimeters, etc.)
 - Data caching for quick display/analysis of graphs

It is enough to try VRackDB to realize how practical and simple it is.