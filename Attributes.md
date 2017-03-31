# Attributes

There are several attributes that can be used to modify how the data is loaded.

General Attributes
* [source](#source)
* [metric](#metric)
* [update](#update)
* [round](#round)
* [average](#average)

[Chart Specific Attributes](#Chart Specific Attributes)
* [width and height](#width and height)

Also check out the [date/time attributes](Date Attributes)

## source

The source attribute defines the SolarNet source ID to be queried, in most cases this will be a single source ID, but you can enter multiple separated by a comma.

#### General

```html
<data source="temperature"></data>
```

#### Multiple

By default adding multiple sources will result in the data being averaged.

```html
<data source="temperature,outdoorTemperature"></data>
```

#### Different metrics

Different metrics can be defined by adding a colon after the source followed by the metric.

```html
<data source="temperature:degreesCelcius,temperature:degreesFahrenheit"></data>
```

If no metric is supplied the metric attribute will be used.

```html
<data source="meter1,meter2:wattHours" metric="watts"></data>
```

This example will result in `meter1` using the metric `watts` and `meter2` using the metric `wattHours`.

## metric

The metric is used to define the the value that is taken from SolarNet.

Each SolarNet source ID can contain multiple values, so the value must be defined.

```html
<data source="meter" metric="watts"></data>
```

This example will get `watts` from `meter`.

The metric can also be placed in the source attribute, to see how check [source](#source)

## update

The update attribute will create a repeating timed update based on the value provided.

The value uses the [Duration Syntax](Duration).

```html
<data source="meter" metric="watts" update="10s"></data>
```

The above example will update the value every 10 seconds.

```html
<data source="meter" metric="watts" update="1m"></data>
```

The above example will update the value every minute.

## round

The round attribute will round the number to a specific number of decimal places.

The value is equal to the number of decimal places (0 = whole number/no decimal places)

```html
<data source="meter" metric="kilowatts" round="2"></data>
```

The above example will round the number to 2 decimal places and would produce a number such as `1.53`.

```html
<data source="meter" metric="kilowatts" round="0"></data>
```

The above would be a whole number `2`.

## average

By default numbers are averaged, this can be changed to total by setting average to `false`.

```html
<data source="meter1,meter2" metric="watts" average="false"></data>
```

# Chart Specific Attributes

There are also chart specific attributes.

## width and height

Specifies the dimensions of the chart.

```html
<chart-line width="800" height="300"></chart-line>
```

## label

The naming convention for sources, layout mimics sources and will replace the source ID when being displayed.

```html
<chart-line source="meter1,meter2" label="consumption,generation"></chart-line>
```

In this case meter1 will be consumption and meter2 will be generation.

Use with iterate will represent the values defined in the iterate attribute.

## stacked

Can only be used with `chart-area` and `chart-bar`. It will stack the results on top of each other.

```html
<chart-area source="meter1,meter2" stacked></chart-area>
```

## unit

Defines the unit of measurement to be displayed on the chart.

```html
<chart-bar unit="kW"></chart-bar>
```

## title

Shows a title at the top of the chart, only supported by `chart-line`, `chart-area`, `chart-bar`.

```html
<chart-line title="Today's Energy Consumption"></chart-line>
```

## colors

Defines the colours used for lines, bars or pie slices depending on the chart.

The values represent the sources or the iterate values if defined.

```html
<chart-pie source="consumption,generation" colors="#d87e2f,#9de825"></chart-pie>
```

## min-y and max-y

The minimum and maximum values on the y-axis, this will set the bottom and/or top of the chart to the value defined.

For example if you have a percentage which is 0 to 100:

```html
<chart-line min-y="0" max-y="100"></chart-line>
```

## legend-position

The position that the legend is displayed on the chart.

Possible values:
* right
* left
* top
* bottom

```html
<chart-bar legend-position="top"></chart-bar>
```

## pie-hole

Creates a doughnut chart instead of a pie chart with a specified hole size.

The values can range from `0.0` to `1.0`.

```html
<chart-pie pie-hole="0.5"></chart-pie>
```

## background

Change the background color.

```html
<chart-line background="none"></chart-line>
<chart-line background="#000000"></chart-line>
```

## gridlines

Change the color of the gridlines.

```html
<chart-line gridlines="#fff"></chart-line>
```

## color

Change the color of the text on the chart.

```html
<chart-line color="#fff"></chart-line>
```

## time-format

The format in which the time is displayed on the x-axis of the chart. Find out more [here](https://developers.google.com/chart/interactive/docs/datesandtimes).

```html
<chart-line time-format="MMM DD, YYYY"></chart-line>
```

## border-color

The color of the border.

```html
<chart-line border-color="#fff"></chart-line>
```

## border-width

The thickness of the border

```html
<chart-line border-width="2"></chart-line>
```

## chart-padding

The padding in between the chart and outer elements.

```html
<chart-line chart-padding="10"></chart-line>
```

