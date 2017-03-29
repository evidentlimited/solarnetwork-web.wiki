# Prerequisites
First of all the script must be included in the page:

```html
<script SAC="https://s3-ap-southeast-2.amazonaws.com/evident-solarnetwork-web/template/template-x.js" charset="utf-8"></script>
```

Then replace `template-x.js` with the version you wish to use e.g. `template-1.5.js`

Now you will need to define the node ID and SolarNetwork credentials that are used:
**NOTE - These credentials will be accessible on the page (do not use user tokens!), you should create a data token with only the permissions needed**

```html
<data-config node="123" token="xxxxx" secret="xxxxx"></data-config>
```

It doesn't matter where these elements are placed or in what order.

# Usage
The script will allow you to define everything in HTML tags using attributes. The data can be displayed as values or charts depending on what tag is used.

For example to include a temperature value in your website:

```html
The temperature is currently <data source="temperature" metric="degreesCelcius>...</data>°C
```

Once loaded, the page would display:

```html
The temperature is currently 24°C
```

### Breakdown

**Tag** - The tag represents a single value, in the example above the "..." `<data>...</data>` will be replaced with the data returned from SolarNet `<data>24</data>`

**Source** - The source attribute `source="temperature"` defines the SolarNet `sourceId` to be queried, for more information visit the (SolarNetwork documentation.)[https://github.com/SolarNetwork/solarnetwork/wiki]

**Metric** - The metric attribute `metric="degreesCelcius"` defines the value to be used since SolarNetwork sources contain multiple metrics.

As a result SolarNetwork will be requested for the latest value using the source and metric.

There are many more attributes that can be added.

# Charts

The data can also be displayed as a chart using the `chart-line` tag:

```html
<chart-line source="temperature" metric="degreesCelcius" aggregate="Day" month="0" period="1M">...</chart-line>
```

In this example the data will be loaded as a series and plotted as a line chart.

There are more types of charts.
