# Chart Tags

There are several chart tags that can be used to visualise data.

Including:
* [chart-line](#chart-line)
* [chart-area](#chart-area)
* [chart-bar](#chart-bar)
* [chart-pie](#chart-pie)
* [chart-energy](#chart-energy)

# chart-line

The `chart-line` tag will simply render the data as a line chart.

```html
<chart-line source="meter" metric="watts" week="0" period="1w" unit="watts" width="800" height="300"></chart-line>
```

# chart-area

The same as the line chart apart from a few visual changes.

```html
<chart-area source="meter" metric="watts" week="0" period="1w" unit="watts" width="800" height="300"></chart-area>
```

# chart-bar

Renders a bar chart.

```html
<chart-bar source="meter" metric="watts" week="0" period="1w" unit="watts" width="800" height="300"></chart-bar>
```

# chart-pie

Displays data in a pie chart.

```html
<chart-pie source="meter" metric="watts" unit="watts" width="600" height="300"></chart-pie>
```

# chart-energy

Shows the distribution of energy use including grid energy use, solar energy use and energy consumption.

Simply supply the energy consumption and energy generation sources and it will calculate the grid consumption,

```html
<chart-energy source="consumption,generation" metric="kW"></chart-energy>
```
