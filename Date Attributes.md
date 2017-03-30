# Date/Time Attributes

For a full list of the available attributes go [here](#Date/Time Attributes).

Dates can be defined for the range of data that is retrieved.

For example, yesterday at 9:00am would be:

```html
<chart-line day="-1" hour="9"></chart-line>
```

The date attributes can be used in a few ways, which are:
* [Relative (negative)](#Relative) - offsets the current date, allowing data to remain relative to the current time.
* [Representative (positive)](#Representative) - defines the date value, allowing for specific dates and times such as the month or time of day.
* [Rounding (zero)](#Rounding) - defines how the date is rounded.

And see [use with period](#Use With Period)

### Relative (negative)

Relative values is anything below zero which represents a date/time relative to the current date.

To show last months data you would use the `month` tag and have it set to `-1`:

```html
<chart-line month="-1"></chart-line>
```

In this example 1 month is being subtracted from the current date.

You could then add more tags such as day and hour:

```html
<chart-line month="-1" day="-15" hour="-5"></chart-line>
```

This would be 1 month, 15 days and 5 hours ago.

### Representative (positive)

A representative number defines the value of that period for example `month="1"` would be January, `day="10"` would be the 10th day of the month.

These values must be positive.

This can be really useful in combination with relative dates.

To get data from 2:30pm yesterday:

```html
<chart-line day="-1" hour="14" minute="30"></chart-line>
```

This will go back a day from the current date, set the hour to 14 and the minute to 30 resulting in 2:30pm yesterday.

For February last year:

```html
<chart-line year="-1" month="2"></chart-line>
```

For Wednesday last week:

```html
<chart-line week="-1" weekday="3"></chart-line>
```

### Rounding (zero)

Rounding can be defined by setting values to zero, there should only ever be 1 rounding value per element.

It will adjust all lesser date/time values to 0 or 1 depending, for example month rounding would result in day being 1, hour being 0 and minute being 0, in other words 12:00am on the 1st of the month.

For example:

```html
<chart-line month="0"></chart-line>
```

This example would represent 12:00am on the 1st of the current month.

This time last year:

```html
<chart-line year="-1" minute="0"></chart-line>
```

This would represent this time last year (note without `minute="0"` it would represent the start of last year).

The start of this hour yesterday:

```html
<chart-line day="-1" hour="0"></chart-line>
```

This would be the beginning of the hour yesterday (e.g. if it was 1:45pm 29 March, this would represent 1:00pm 28 March).

## Date/Time Attributes

* minute
* hour
* weekday (e.g. 0 = Sunday, 1 = Monday, ..., 6 = Saturday)
* week
* month
* year

## Use With Period

The date and time attributes tend to go hand in hand with the [period attribute](Duration) since the combination will allow you to define specific ranges of time.

For example you could define the last 6 months:

```html
<chart-line month="-6" period="6M"></chart-line>
```

Or to define last week:

```html
<chart-line week="-1" period="1w"></chart-line>
```

Or the first week of the year:

```html
<chart-line year="0" week="1" period="1w"></chart-line>
```

You can essentially specify any time period using the combination of date/time and period attributes.
