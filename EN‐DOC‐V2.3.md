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

[[_TOC_]]

Installation
---------

Installation via npm:

```
# npm install -s vrack-db
```

Getting started
--------------

Initialization:

```ts
import { Database } from "vrack-db";
// OR
const { Database } = require('vrack-db')

// Create instance of Database
const DB = new Database()
```

You can create multiple instances of independent databases if needed.

Schematics
---------

Schemas determine how long and with what accuracy the data will be stored. The belonging of a metric to a schema is determined by its name.

Example of adding a schema:

```ts
DB.scheme('test', 'test.name', '5s:10m, 1m:2h')
```

 - **name** _test_ - The name of the pattern
 - **pattern** _test.name_ - All metrics with the name `test.name.*` will fall into the `test` group. 
 - **retentions** _5s:10m, 1m:2h_ - Specifies the precision and size of the metrics retention period.

**Name** must be unique. Try not to make it long. Example `boilers`,`houses`, `memory`,`downloads`. 

**Pattern** is written in small letters and uses the dot character '.' as the act separator. When you write a metric named `test.name.1` to the database, the database looks for a matching pattern and applies the pattern rules to it.

**Retentions** (`5s:10m, 1m:2h`) specifies the setting of the layers. Each comma value adds a layer with a specific precision and common period to the schema. 

What is a layer? A layer is a data store that allocates data within itself to memory locations, depending on the length of the layer and its precision. Metrics, on the other hand, are usually stored on multiple layers. For example, you want to store data for the last day with an accuracy of 5 seconds, you add `5s:1d` to the schema. You would also like to store data with an accuracy of 1 minute and a duration of a week - now the schema setting will look like `5s:1d, 1m:1w`. 

It is up to you to judge what precision and distance you want to store data for your application. 

Values like `5s`, `10m`, `2h` are intervals that can be decoded as `5 seconds`, `10 minutes`, `2 hours`. 

Here is a list of supported intervals:

- s - seconds
- m - minutes
- h - hours
- d - days
- w - weeks
- mon - months
- y - years

Intervals start with an integer followed immediately by the type of interval, e.g. `1m`, `10d`, `120s`, `1y`.

Keep in mind that layers do not follow each other, but are placed on top of each other. So if your longest layer holds a year, anything longer than a year you will lose.

If the name of the metric does not fit any pattern, the default pattern will be used:

```ts
{
    name: 'default',
    pattern: '*',
    retentions: '5s:10m, 1m:2h, 15m:1d, 1h:1w, 6h:1m, 1d:1y',
}
```

-----

**The default scheme is designed for about 120 values per layer. This is very low! Please **must** create your own storage schemes with higher precision per period.**

-----

Checking the existence of the circuit:
```ts
DB.schemeHas('schemeName') // return boolean
```

Get list of schema metrics:
```ts
DB.schemeMetrics('schemeName') // return ['test.name.metricid',...]
```

There is currently no way to obtain internal circuit settings. Making changes to them may have unintended consequences. Since you create schemas yourself, the best solution is to store (duplicate) schema settings outside the `Database` class or use class inheritance.

### Calculating the space occupied

You can find out in advance how much your metric will occupy in memory, for this purpose you can divide (it is better to do it in seconds) the period by the interval. The obtained value is the number of memory cells for this layer. Multiplying the obtained value by 12 will give you the size of the layer in bytes. Thus, you can estimate how much you want to store and with what accuracy. 

-----

**Don't forget! You pay with RAM for accuracy** 

-----

Getting the size for the metric (not recommended) using ``Collector``, for example:

```ts
DB.Collector.size('test.name'); 
```

But it's better to look at how much the whole schema and all the metrics within it take up:

```ts
DB.schemeSize('test')
```

Get a list of all schemas created so far:

```ts
DB.schemeList() // return ['default', 'test']
```

Free up memory by deleting the entire schema:
```ts
DB.schemeDestroy('test')
```

Data recording
-------------

Writing the metric to the database:

```ts
DB.write("test.name.metricid", 1234.5678)
```

Where:

 - `test.name.metricid` - The name of the metric, specified in the same way as patterns
 - `1234.5678` - **The value for the metric is of type float(32bit)**.

By default, data is always written to the database from `now`.

Specifying the time:

```ts
DB.write("test.name.metricid", 1234.5678, 123456789)
```

The default time is `0`. If the value is `0`, the current time will be set to `now`. 
If you use abstract values to specify the time, they must start with a value > 0.

Note that all calculations in the database are in seconds. You cannot use a floating-point number as a time index.

### Modifiers

Writing to the database is done by time index within each layer. This behavior is caused by a feature of the layer that cannot store data more often than the layer's accuracy. In order to compensate for some of the problems associated with this feature, you can apply different value modifiers on writes.

Specifying a value modifier:

```ts
DB.write("test.name.metricid", 1234.5678, 0, 'sum')
```

Here's a list of them:

 - **last** - Permanently overwrites the metric index value
 - **first** - Leaves the first metric value to be overwritten
 - **max** - Overwrites the value if the new value is greater than the old one.
 - **min** - Overwrites the value if the new value is less than the old value
 - **avg** - Calculates the average value between the current value and the previous value
 - **sum** - Adds the current value to the past value.

**Default**, data is always written **using the `last`** modifier. Please keep this in mind.


Data retrievals
----------------

Retrieving data using a simplified period record.

```ts
DB.read('test.name.metricid', 'now-6h:now', '15m')
```

Where:

 - `test.name.metricid` - The name of the metric
 - `now-6h:now` - Relative period
 - `15m` - Interval

Such a query will return all records for the last 6 hours with an accuracy of 15 minutes. Specifying `now` with a calculation (note `now-15m:now`) can only be used in the `Database.read` method.

Example answer:

```json
{
   "relevant": true,
   "start": 1697826000,
   "end": 1697829600,
   "rows": [
      {
          "time": 1697826000,
          "value": 4.7855000495910645
      },
      {
          "time": 1697826300,
          "value": 4.797100067138672
      },
      ...
   ]
}
```

If this metric has not been initialized, the query will return all values equal to `null` and a `relevant` flag equal to `false`.

You can use a query method specifying an arbitrary period time.

```ts
// Interval.now() Returns the time in seconds
const start = Interval.now() - 1000 // start = now - 1000 seconds
const end = Interval.now()
DB.readCustomRange("test.name.metricid", start, end, '15m', 'avg')
```

It is recommended to use a simplified way of specifying the period. It is suitable for implementing presets with a certain accuracy and range of metric view.

Any interval is always converted to seconds, so if there is a need to specify the interval in seconds, it is easiest to form a string with the interval and the required number of seconds.

```ts
DB.readCustomRange("test.name.metricid", start, end, intervalInSec + 's', 'avg')
```

Sometimes it is more convenient to get always the same number of points regardless of the period. This behavior for the chart is more expected for the user. The user always sees the same number of points per chart regardless of presets like 'now-1d:now', 'now-1w:now', 'now-1mon:now'.

For this purpose you can specify instead of interval - number of points.

```ts
DB.read('test.name.metricid', 'now-6h:now', 300)
```

Note that the minimum value for the interval can be 1s, which means that if the transmitted period does not contain 300 points, the number of points will be reduced proportionally to the size of the period. In any case, this behavior is considered conditionally safe and will not lead to a request with a very large number of points on the chart.

### Aggregation

The database read functions support several basic data aggregation functions. These functions will be applied to a data set within period intervals. 

The `last` function is used by default.

List of available functions:
 
- **last** - Will return the last non `null` value, if all values are `null` - will return null
- **first** - Returns the first non `null` value, if all values are `null` - returns null.
- **max** - Returns the maximum value if all values are `null` - returns null
- **min** - Returns the minimum value if all values are `null` - returns null
- **avg** - Returns the average value if all values are `null` - return null
- **sum** - Returns the sum of values if all values are `null` - returns null
 
Example of use:
```ts
DB.read('test.name.metricid', 'now-6h:now', '15m','avg')
```

You can use the `MetricResult` class to apply an aggregation function to the results of a metrics query. This can be useful, for example, to get the maximum and minimum values in a sample.

```ts
const data = DB.read('test.name.metricid', 'now-6h:now', '15m','avg')
const dataMax = MetricResult.aggregate(data, 'max') // Returns a number or null
```

Search for available metrics
-----------------------

If you are using the `Database` class, you can include a metrics tree. The metric tree allows you to search for metrics by mask. 

To enable the metric tree, you must specify the `metricTree: true` parameter when creating the `Database` class:

```ts
const DB = new Database({ metricTree:true })
```

For example if you want to find all metrics with the pattern `test.list.*`, you can get them using the `find` method of the `MetricTree` class:

```ts
 DB.MetricTree.find('test.list.*')
```

Such a query will return an array of paths/metrics:

```ts
[{
   leaf: true, // Is the path a finite path (false if the path is a list)
   name: 'name', // Act name
   path: 'test.list.name', // Full path
}]
```

The metrics tree is very expensive for memory usage, please keep this in mind. If you want to save memory, you can shorten the metrics name as much as possible. 

## Advanced features

### Schema Optimization

Schema optimization is more of an advanced feature. If you need to start working with the database right away, it is recommended to skip this item.

Layers support different storages to optimize data storage. The default storages used now are `Uint64` for time storage and `Float` for value storage.

Such storages may not be particularly optimal, for example, for storing Boolean values, or if numeric labels of small values are used as time stamps instead of real time.

To optimize storage, you can specify specific value and time storages. 

```ts
DB.scheme('test', 'test.name.bit', '10s:3h, 2m:1d, 30m:3mon, 1h:1y', StorageTypes.Bit, StorageTypes.Uint64)
```

Now only bit values (0,1) can be used as values for metrics named `test.name.bit.1`. Only 1 byte of memory will be allocated for every 8 metrics in this group, which is 32 times less than if the standard memory type was used.

It should be taken into account that the time storage must hold the required index 100%. For example, if we choose the type for the `Uint8` time store, and try to write a value of 256, we will actually write a value of 0 to the timestamp, which will cause the `startTime` and `endTime` layer to be offset. Such a bias can lead to data loss. Therefore, when selecting a storage for time, we need to make sure that the values to be written always fit into this type. 

Naturally, only integer data types should be used for storing the time index. Otherwise it can lead to unpredictable consequences when rounding numbers to the layer accuracy. 

The following types are supported:

 - Bit - Bit value 1 or 0
 - Double - Floating point number (64 bit size) 
 - Float - Floating point number (32 bit size)
 - Int8 - Integer up to 127 (can be negative)
 - Int16 - Integer up to 32,767 (can be negative)
 - Int32 - Integer up to 2,147,483,647 (may be negative)
 - Int64 - Integer up to 9,223,372,036,854,775,807 (can be negative)
 - Uint8 - Integer from 0 to 255
 - Uint16 - Integer from 0 to 65 535  
 - Uint32 - Integer from 0 to 294 967 295 
 - Uint64 - Integer from 0 to 18 446 744 073 709 551 615

### Working with layer time

If you are using a database to cache data, you may run into the problem of getting data in a relative period. Let's say you took old data and wrote it to the database. How do you know the beginning and end of the graph?

Since version 2.3.0 it is now possible to get the estimated start and end of the chart:

```ts
if ( DB.Collector.has(test.metric)){
    const startedAt = DB.Collector.start('test.metric')
    const endedAt = DB.Collector.end('test.metric')
}
``` 

Also, a special method has been added to get the entire graph:

```ts
// metric.id & points count
const result = DB.readAll('test.metric', 300)
``` 

With this method you can easily build an "infinite" graph. 

In some situations it may be necessary to build an "infinite" graph. Such a graph collects for example 600 points, after which only modification of data inside the graph takes place. The data set in such a graph as if constantly compresses it, and the graph does not shift in time.

High accuracy is important only for the first set of values, then you can use a layer with lower accuracy. For example, we get data every second, let's add a layer `1s:10m`, it will occupy about 8KB of memory and hold our 600 points. Next, we need to add a layer that would take the brunt of the storage over time. While we have added a layer to store only 10 minutes, let's add a layer for 3 hours with the same number of points `18s:3h`. Then we can add less and less precise layers, for example `2m:1d`, `1h:1mon`.


Of course, the graph will not be infinite and still in a month it will start to shift, but usually such amount of time is not required to collect time data of an infinite graph.

Alerting
-------------------

Since version 2.1.0, the `Alerting` tool is now available for tracking and creating alarm messages. 

To use this tool you need an already initialized `Database` class. 

Initialization:

```ts
const AT = new Alerting(DB)
```

The `Alerting` class itself requests data from the database using the settings defined in the `AlertQuery` class. 

Example of creating a query customization class that will query the average value every 5 seconds for the last 15 seconds:

```ts
const aQuery = new AlertQuery('5s', '1s', 'now-15s:now', 'avg')
```

 - **evaluateInterval** _5s_ - Interval at which the data will be requested
 - **interval** _1s_ - Request Interval
 - **period** _now-15s:now_ - Relative period of the request
 - **func** _avg_ - Query aggregation function

The `BasicCondition` class is used to define conditions:

```ts
// level, condition type, params
const aConfig = new BasicCondition('danger',"outRange",[-5,5])
```

 - **level** _danger_ - Text representation of the danger level (user defined, will be reflected in the message). This field can be left blank to save memory.
 - **type** _outRange_ - Type of status check
 - **params** _[-5,5]_ - Parameters for the status check.

Available check types for `BasicCondition`:

 - **isAbove** - Value above parameter
 - **isBelow** - Value below the parameter
 - **isEqual** - Value equal to the parameter,
 - **outRange** - Out of parameter (requires 2 parameters),
 - **inRange** - Entering the limits defined by the parameters (requires 2 parameters).
 - **noValue** - If the query results in a `null` value (requires no parameters).
 
Now that the parameters are defined, you can assign them to the desired metric:

```ts
// path, query, config, id, additional
AT.watch('test.name.2',aQuery, aConfig, '', {})
```

 - **path** _test.name.2_ - Path to the metric
 - **query** _aQuery_ - Instance of the `AlertQuery` query customization class
 - **config** _aConfig_ - Instance of the `BasicCondition` state checker customization class
 - **id** _''_ - Unique identifier. If you specify an empty string, it will be generated automatically.
 - **additional** _{}_ - Additional data that will be passed if the rule is violated.

--------

You can assign the same rules and query settings to different metrics. **If you create new metrics for each tracking point, you may lose a lot more memory**.

--------

You need to subscribe to receive triggered condition messages:

```ts
AT.addListener((alert) => { console.log(alert) })
```

If you violate a rule, you will receive a message such as:


```ts
{
  id: '24cf92b9066b5',
  value: 7.50190642674764,
  status: 'updated',
  count: 36,
  timestamp: 1702377145,
  created: 1702377145,
  condition: {
    level: 'danger',
    id: '6633a39c10328',
    type: 'outRange',
    params: [ -5, 5 ]
  },
  areas: [ [ null, -5 ], [ 5, null ] ],
  threshholds: [ -5, 5 ],
  additional: {}
}
```

 * **id** - Tracking point identifier (specified in the `watch` function)
 * **value** - Query result for the metric
 * **status** - Message status
     * **created** - When the message was first received
     * **updated** - When the message is repeated more than once
     * **ok** - Message when data has stopped violating conditions
 * **count** - Number of violations
 * **timestamp** - Time of update.
 * **created** - Time of creation
 * **condition** - Violated condition
 * **areas** - Condition Zones
 * **threshholds** - Threshold value
 * **additional** - Additional Tracking Point Information

Areas - Zones are always specified from smaller to larger. For example the zone from 3 to 5 `[3,5]`.

Zones can start at minus infinity and end at infinity. In this case `null` will be specified instead of the value.

Below is the general scheme of VRackDB base operation

 - ![general.drawio.svg](uploads/18a72d4d8a2c9e48694beb7efa5f732c/general.drawio.svg)

[[_TOC_]]


Layer
=====

In VRackDB, the `Layer` class acts as a layer. When creating a new layer, we can specify its total size (period) and how much our period will be divided (interval).

In code, it can look like this:

```ts
const lay = new Layer(1,10) 
```

Thus we have created a layer with interval 1 and period 10. To calculate how many cells are in this layer, we can divide the period by the interval (10/1=10). Thus we have found out that this layer cannot contain more than 10 values. 

Let's see how to write a value to the layer:

```ts
lay.write(1, 0.25)
```

We have written the time index 1 and the value 0.25 into the cell. In this way we can write all 10 values of the layer. What happens if after writing 10 cells, we want to write the next cell? In this case, the layer will overwrite the first cell with the new value.


## Layer vs Array

If you have read the introduction, it tells you what problems a ring array has for storing metrics data. And a legitimate question arises, what is the difference between a ring array and a layer. Let's try to understand it. 

To give an illustrative example, let's create another layer with a period of 100 and an interval of 10. It will also contain only 10 cells.

Now let's try to write a value with time index 155 into it, what will happen?

```ts
lay.write(155, 2.25)
```

First, our layer will take the value 155 to the layer's precision (interval) (time-(time%precission)), the result of the calculation will be 150. And in which cell will the layer write our value? In the first cell? In order? How does the layer distribute the value among the cells? 

The cell index for the layer is calculated based on the passed time index. It essentially doesn't matter what size we pass the time index, it must be written to the cell. Yes, the time index can go far beyond the interval and period. 

Here is how the cell index is calculated in the layer:


```ts
  const coilIndex = Math.floor(points + time / interval) % points;
```

Where:
 - **coilIndex** - Cell Index
 - **time** - Time Index
 - **points** - Number of cells in the layer
 - **interval** - Interval of our layer

Let's calculate the cell index for our value of 150 using this formula and get a value of 5. Whenever we write any number as a time index for a metric, it will first be cast to the layer's precision and then the cell index will be calculated. 
Let's take a look at our cell layer:

```
   1       2       3       4       5       6       7       8       9      10
| null |  null |  null |  null |  2.25 |  null |  null |  null |  null |  null |
| null |  null |  null |  null |   155 |  null |  null |  null |  null |  null |
```

Let us now try to write the value '2.45' for index 174:

```
   1       2       3       4       5       6       7       8       9      10
| null |  null |  null |  null |  2.25 |  null |  2.45 |  null |  null |  null |
| null |  null |  null |  null |   150 |  null |   170 |  null |  null |  null |
```

This is how a layer distributes values in memory. This means that unlike a ring array that stores every value, a layer can actually hold much less data. But unlike a ring array, a layer stores data linearly over time. 

Now let's look at one more thing. Let's add the value 3.31 with index 267, and this is what the layer memory will look like:

```
   1       2       3       4       5       6       7       8       9      10
| null |  null |  null |  null |  2.25 |  3.31 |  2.45 |  null |  null |  null |
| null |  null |  null |  null |   150 |   260 |   170 |  null |  null |  null |
```


First of all, we can note another advantage of a layer over a ring array - we don't need to rebuild the array every time we write a new value. The new value is always placed in an already prepared cell.  
Secondly, now it is not clear at all how we can get the data so that it would be relevant. After all, now we have index 260 between indexes 150 and 170.

In order to solve the issue of relevance of the data returned from the layer, two values responsible for the beginning and the end of the time indexes were introduced into the layer.

When we wrote a value with index 260, the end of the layer had the value 170, since 260 is greater than 170 it was overwritten. When the end of the layer is overwritten, the beginning of the layer is overwritten as well (start = end - interval * (points - 1)). As a result, our start and end values are 170 and 260. 

Let's see how the layer gives data for a certain period. When we want to get data for a certain period, we have to pass the start and end. 

```ts
lay.read(150, 280) // from, to
```

The layer will first check if the passed value from or to goes beyond the internal start or end, they are cast to it. 

Inside the layer, the query will look already equivalent:

```ts
lay.read(170, 260)
```

Then the layer calculates the index of the first cell and starts reading them in a row.

Let's remember how the layer's memory looks like at this point:

```
   1       2       3       4       5       6       7       8       9      10
| null |  null |  null |  null |  2.25 |  3.31 |  2.45 |  null |  null |  null |
| null |  null |  null |  null |   150 |   260 |   170 |  null |  null |  null |
```

Let's look at the step-by-step process of retrieving the query data:
```
Calculate the cell for the time index 170 - 7
We take the time index from the cell itself - 170
The index value is between the beginning and the end of the layer
The cell value is considered relevant and we write to the result array
We add to 170 one interval of the layer - 180 - cell 8.
We take the time index of the cell itself - null.
We write the value null for the time index 180 into the result array.
...
Calculate the cell for time index 250 - 5
Take the time index from the cell itself - 150.
The index value goes beyond the beginning or end of the layer
Write the value null to the result array for time index 250
Calculate the cell for time index 260 - 6
Take the time index from the cell itself - 260
The index value is between the beginning and the end of the layer
The cell value is considered relevant and we write to the result array
```

The result of such a query would be:

```json
{
  "relevant":true,
  "start": 170,
  "end": 260,
  "rows": [
    { "time": 170, "value": 2.45 },
    { "time": 180, "value": null },
    { "time": 190, "value": null },
    ...,
    { "time": 250, "value": null },
    { "time": 260, "value": 3.31 }
  ]
}
```

In practice, you can clearly see that a layer works quite differently. A layer, unlike a ring array, cannot store a value more than the specified interval (precision) of the layer. When rounding the time index, the data will always fall into the same cell overwriting the previous value.

This feature of the layer is both its strength and weakness. It is desirable to choose the layer interval so that no data is lost. But there is a solution that partially compensates for this problem.
 

## Modifiers

When writing data, we can apply a modifier to the cell value. The default modifier is the `last` function, which basically just overwrites the cell value to a new one. But you can use different functions to achieve the desired result.

Here is the list of available functions:
 - **last** - Overwrites the last value
 - **first** - Leaves the first value to be written.
 - **avg** - Calculates average
 - **max** - Leaves the maximum.
 - **min** - Leaves the minimum
 - **sum** - Sums up the values

Example of recording a value with a function:

```ts
lay.write(177,3.23, 'avg')
```

## Conclusion

The `Layer` class can be used separately from all other classes, but we don't recommend it. Layers are the lowest level of the VRackDB database. Using higher level classes such as `Collector` and `Database` will get the desired result much faster.

# Collector

**Collector** deals with metrics initialization, all its methods operate only on metrics. It is the next level of VRackDB after the layer. Its operation starts with the initialization of a metric, which can consist of several layers of different precision and length.

Example of creating a collector:

```ts
const col = new Collector()
```

An example of initializing a metric:

```ts
col.initMetric('test', '10s:1m') 
```

 - **name** _test_ - Name of the metric. Further all operations with the metric are performed through its name
 - **retentions** _10s:1m_ - Describes layers, in this case one layer of size 10s:1m where 10s is 10 seconds (interval) and 1m is 1 minute (total period of the layer)

All operations in the database occur in seconds. But it is not always convenient to specify always a specific number of seconds, for example, it is difficult to say at a glance how many seconds there are in a week. To simplify the time indication, the interval format is used to specify the number and type of intervals. 

All types of intervals:
- s - seconds
- m - minutes
- h - hours
- d - days
- w - weeks
- mon - months
- y - years

You can specify several layers at once with different precision using commas. 
for example '10s:1m, 1m:6h, 1h:1w'.

There are **2 rules** for adding layers:

 1. You cannot add a layer where the interval will be larger than the period, such as '1h:1m', because then, even 1 interval cannot fit into the total period.

 2. You can't add a new layer with more precision but with a larger size than you already have. For example, it doesn't make sense to add a layer with parameters 10s:1y and then add 1m:1y, since there is already a layer for the same total period but with higher precision.

When added, layers are sorted by the length of the affected time - see `Layer.timeSize(). `Layer.timeSize()`. They can be represented as a layered inverted pie, equalized on the right-hand side: 


```
          Направление времени    
>-------------------------------------->

                index 0
|--------------------------------------|
                     index 1 
          |----------------------------|
                           index 2
                     |-----------------|
```

Sorting is needed to optimize the retrieval of data from layers, it cannot be broken!


## Writing data

A peculiarity of writing a value to a metric is that `Collector` performs writes to all layers simultaneously. What does this behavior lead to? To get high graph accuracy over a small distance, we need to write metric data frequently. Since time is always rounded to the layer accuracy, the data in the cell of the less accurate layer will be continuously overwritten (using the last function) until the time is incremented by the layer interval. 

In this way, the data is distributed among all layers. This approach results in high accuracy at a small distance and low accuracy at a large distance. 

Of course we can make one high precision layer for a large distance, but in practice it doesn't matter much. This approach will take up a lot of memory and the resulting accuracy will be redundant. 
So we need to strike a balance between accuracy and utility. 

Write example:

```ts
col.write('test', 23.131)
```

To write a value to a metric we need to specify 2 parameters - name and value. Using `Collector` we don't need to specify the time index, but we can. By default, the time from "now" is used.

## Data Retrieval

Collector provides a smarter data retrieval feature, allowing all layers of the metric to be touched, and also allowing arbitrary periods to be used for the query.

For example, you can request data that is not included in any of the layers at all, and then a response will be generated consisting of the specified intervals and `null` values. This is a useful behavior that allows you to not have to think about whether the data will be in the query or not, and always respond to the query result in the same way.

Another feature of Collector's data reading is the traversal of all data layers. 
You can query data with precision higher than the longest layer and less than the layer below, and for that response Collector will try to generate a response with maximum precision.

Similar work can be done through several layers, gradually getting more and more accurate data. If 

An example of such work:


```ts
// request 
col.read('test', 1, 9, '1s')
/*
            Слои
                    2s:10s
|----------------------------|
                    1s:4s
                |------------|
*/

// result
{
    start: 1,
    end: 9,
    rows: [
        {time: 1, value: null}, 
        {time: 2, value: 2.5},    
        {time: 3, value: null},    
        {time: 4, value: 4.5},    
        {time: 5, value: null},
        {time: 6, value: 6.5},
        {time: 7, value: 7.5},    
        {time: 8, value: 8.5},    
        {time: 9, value: 9.5},    
    ]
}
```

**Please note that at layer junctions the data may not always be predictable**. This is because the rounding of intervals is not done with layer precision. Because of this, it is at layer junctions that you may get `null` instead of the value you expect.


## Conclusion

`Collector` is a really significant part of VRackDB. It allows you to work with named metrics with user-defined precision. Only the basic principles of its work are described here. It also defines the basic principles of forming layers for a full-fledged metric. Despite its fairly complete operation, we still do not recommend using it separately from `Database`.


# Database

Database is the highest level of VRackDB, and it operates on metric schemas. A schema is a user-defined metric pattern and a set of layers for it. This way you can, depending on the metric name, assign different parameters to the metric itself.

Initialization:

```ts
const DB = new Database()
``` 

Example of adding a scheme:
```ts
DB.scheme('test', 'test.name', '5s:10m, 1m:2h')
```

 - **name** _test_ - Schema name, allocates metrics to a named group
 - **pattern** _test.name_ - All metrics named `test.name.*` will go into the `test` group. 
 - **retentions** _5s:10m, 1m:2h_ - List of schema layers

`Database` also provides higher-level methods for writing/retrieving data.


For example, if we are using `Collector`, then before writing a metric to the database, we need to create it, otherwise we will get an error. But in the case of `Database`, we can just write metrics to the database and if they don't exist, they will be created automatically. 

If you are using `Database`, we do not recommend initializing metrics through an available internal instance of the `Collector` class. Doing so may result in metrics being counted incorrectly and errors may occur.

Before you can initialize a metric, you need to know which pattern the metric belongs to. By looping through the pattern acts of the schemas, an attempt will be made to match the name and the schema. If this fails, the default scheme will be used.

Each time a new metric is initialized, it is included in the list of the corresponding schema and its size is automatically taken into account. Accordingly, if you delete a schema, all metrics in that schema will also be deleted. This is one example of why you can not initialize metrics with `Collector` using `Database`.

There are peculiarities when retrieving data as well. For example, if you try to retrieve data from a non-existent metric, you will get a perfectly valid response filled with `null` values for each time index. The difference from the existing metric will be in the `relevant` flag, it will be set to false. Thus, you can build an empty chart but still know that such a metric does not exist yet.

The format of the query and the interval are different as well. If before we used seconds as parameters of the read method, now we can use relative period.

Here is an example of reading data for the last hour, with an interval of five minutes:

```ts
DB.read('test.name.1', 'now-1h:now', '5m')
```

 - **name** _test.name.1_ - Name of the metric
 - **period** _now-1h:now_ - Query period
 - **interval** _5m_ - Data interval for the query

There is no magic here, the period `now-1h:now` is converted to seconds at the current moment. We can perform simple calculations in the period, for example data from 24 hours ago `now-2d:now-1d`.

Instead of an interval, we can specify the maximum number of points to be received. It is more convenient than building the period dependence on the interval, and the graph with a static number of points looks prettier when the period changes.

It works with the help of a special method that calculates the number of seconds in the interval that is necessary to get a specific number of points in the period.

Here it is:

```ts
static getIntervalOfFixedCount(start: number, end: number, count: number) : number {
    let cnt = Math.floor(Math.abs(start - end) / count)
    if (isNaN(cnt) || cnt < 1) cnt = 1
    return cnt
}
```

## Conclusion

Each time we go a level higher, we get additional conveniences and functionality to work with layers. But no matter how you work with layers and their conceptual understanding can help you to learn the whole VRackDB database.

We recommend that you start using VRackDB specifically with `Database`. This approach will yield positive results immediately and may solve your problems. If the functionality will not be enough - you can go down to a lower level. Sometimes it is really necessary, for example to get information about metric layers, or about time indexes of the layer itself. 

In any case, we recommend you to familiarize yourself with the guide to start working properly

# Interval

You may find the class useful for calculating intervals and working with time when using a database, it is recommended to read the source code of the class `/src/Interval.ts`.

Here is a list of the main functions of the class:

 - **now**() - Returns the current time in seconds
 - **toTime**(jsTime: *number*) - Converts JS timestamp microseconds to seconds 
 - **roundTime**(time: *number*, precision: *number*) - Returns the passed time rounded to precision accuracy
 - **getIntervals**(start:*number*, end: *number*, precision: *number*) - Returns an array of dates at a certain interval (precision)
 - **period**(period: string) - Parses a string of type 'now-1d:now' and returns the period in carbon retention format
 - **partOfPeriod**(str:*string*) - Allows to calculate in simple form a part of a period e.g: `now-10d`,`now+1h`
 - **retentions**(str: *string*) - Parses a string of time with specified intervals for patterns like `10s:1m, 1m:6h, 1h:1w`.
 - **parseInterval**(str: string) - Returns the number of seconds in the specified amount of time, see Intervals