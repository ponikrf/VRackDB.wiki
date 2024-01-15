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