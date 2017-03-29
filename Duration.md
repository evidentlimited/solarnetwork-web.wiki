# Duration

The duration syntax is used in attributes such as update and period.

It is a way to represent a time period by using something like `10s` for 10 seconds or `5d` for 5 days.

### Format

The format is simply a number with a duration suffix.

`[number][suffix]`

For example: `10h`

### Suffixes

* **s** - seconds
* **m** - minutes
* **h** - hours
* **d** - days
* **w** - weeks
* **M** - months
* **y** - years

### Use

It is used in attributes such as update and period.

```html
<chart-area source="meter:watts" period="1m" update="10s"></chart-area>
```

This will create a chart with 1 minutes worth of data and update it every 10 seconds.
