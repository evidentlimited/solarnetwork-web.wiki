# Usage
The script will allow you to define everything in HTML tags using attributes.

For example to include a temperature value in your website:

```html
The temperature is currently <data source="temperature" metric="degreesCelcius>...</data>°C
```

Once loaded, the page would display:

```html
The temperature is currently 24°C
```

# Prerequisites
First of all the script must be included in the page (it doesn't matter where):

```html
<script src="https://s3-ap-southeast-2.amazonaws.com/evident-solarnetwork-web/template/template-x.js" charset="utf-8"></script>
```

Then replace `template-x.js` with the version you wish to use e.g. `template-1.5.js`