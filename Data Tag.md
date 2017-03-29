# Data Tag

The data tag is used for single values, allowing you to place data directly into your HTML

For example:

```html
You are currently generating <data source="solar" metric="watts">...</data> watts
```

The result:

```
You are currently generating 753 watts
```

The value inside the data tag will be replaced by the SolarNet data.

### Breakdown

**Tag** - The tag represents a single value, in the example above the "..." `<data>...</data>` will be replaced with the data returned from SolarNet `<data>753</data>`

**Source** - The source attribute `source="solar"` defines the SolarNet `sourceId` to be queried, for more information visit the (SolarNetwork documentation.)[https://github.com/SolarNetwork/solarnetwork/wiki]

**Metric** - The mertic attribute `metric="watts"` defines the value to be used since SolarNetwork sources contain multiple metrics.

