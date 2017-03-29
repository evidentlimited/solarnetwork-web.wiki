# Tags

There are several tags that can be used to display data in different ways.

All tags:
* [data](#data) 
* [chart-line](#chart-line)
* [chart-area](#chart-area)
* [chart-bar](#chart-bar)
* [chart-pie](#chart-pie)
* [chart-energy](#chart-energy)

### data

The simplest of tags is `data` since it just displays a single value and all it requires is `source` and `metric` to display the current value.

```html
<data source="meter" metric="watts">...</data>
```

This will replace anything within the tag (...) with the current watts value.

This can be used with different [attributes](Attributes) to customise the data displayed.

### chart-line

This tag will take time series data and plot it as a line chart. The time range is affected by the date/time and period attributes.

```html
<chart-line source="meter" metric="watts" week="-1" period="1w"></chart-line>
```

This example will display the watts of meter from last week.

Multiple lines can be included:

```html
<chart-line source="meter1,meter2" metric="watts" ="-1" period="1w"></chart-line>
```

This will display the 
