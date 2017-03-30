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


