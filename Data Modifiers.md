# Data Modifiers

Data modifiers are a way to modify the data before it is displayed, this is useful for things like unit conversion or calculating remainders.

There are a few ways that data can be modified:
* [adjust](#adjust) - simply adjust the value before displaying.
* [modify](#modify) - define how the sources are combined.
* [override](#override) - override the entire data handling process.

The operators:
* + Addition
* - Subtraction
* * Multiplication
* / Division
* % Modulus

# adjust

The simplest option is to adjust the value.

The `adjust` attribute will allow you to perform calculations on the data.

When using the attribute `i` represents the data.

An example of converting kilowatts into watts:

```html
<data source="meter" metric="kilowatts" adjust="i * 1000"></data>
```

This is equivalent to "kilowatts x 1000".

And watts into kilowatts:

```html
<data source="meter" metric="watts" adjust="i / 1000"></data>
```

Degrees Celsius to Fahrenheit:

```html
<data source="temperature" metric="degreesCelcius" adjust="i * 9 / 5 + 32"></data>
```

The data is calculated using [BODMAS](https://www.skillsyouneed.com/num/bodmas.html).

# modify

The modify attribute is used to calculate based on multiple sources.

Each value defined in the source attribute is available using `i[x]` where x is the index of the source.

For example where `source="meter1,meter2"`, meter1 could be accessed using `i[0]` and meter2 `i[1]`.

It simply counts up starting at zero.

For example adding up to total power use:

```html
<data source="meter1,meter2" metric="watts" modify="i[0] + i[1]"></data>
```

This is equivalent to "meter1 + meter2".

To get the percentage of solar to the overall power use:

```html
<data source="meter,solar" metric="watts" modify="(i[1] / i[0]) * 100"></data>
```

# override

Override is the most complicated and will probably never be needed, this is because it is handling the SolarNet query response directly.

An example of what the query response will look like:

```json
[
	{
		"created": "2016-11-08 18:45:12.341Z",
		"nodeId": 254,
		"sourceId": "energyMeter",
		"localDate": "2016-11-08",
		"localTime": "18:45:12",
		"watts": 1065.228
	},
	{
		"created": "..."
	}
]
```

The query response will be available as the `i` variable.

The attribute is calculated as Javascript and would generally be a loop that can be validated or adjusted.

An example of adding up all of the numbers while checking if it is null:

```html
<data source="meter" metric="watts" override="var x = 0; for(d in i){ if(i[d].watts != null) x += i[d].watts; } x"></data>
```

Notice that variables can be defined, functions can be called, it is executing as Javascript on the web page.

The important part is that the resulting value must be defined at the end of the statement, in this case `x` is defined as a variable and added to the end of the statement.

The result is a for loop that will check if the data is there and add to x if it is, then return x as the value.
