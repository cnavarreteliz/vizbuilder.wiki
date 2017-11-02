# Getting Started
For better recommendation of charts in vizbuilder, in **standart dimensions** you can add in `annotation` an object with visualization properties.

A simple VizBuilder config can be generated with the following code:

    "annotations": {
      "vizbuilder": {
        "type": "AGE"
      }
    }

# Available Methods
### type {string}
Define the dimension type. (Required)

### chart {string}
Define the chart that you want for this dimension. By default, VizBuilder try to recognize good options for your data, and below you can see chart by default for type. If "type" is not defined, chart by default is Treemap.

| TYPE | Default Chart |
| --- | --- |
| AGE | BarChart |
| GENDER | BarChart |
| FLOW:FROM | Treemap |
| FLOW:TO | Treemap |
| NETWORK | NetworkChart |
| LOCATION | Geomap |
| OCCUPATION | Geomap |
| EDUCATION | Geomap |

### level {number}
This method allows you to switch between the levels in your dimension. (Default is 1)

### measure {number|string}
Set main measure for to show.

### hasTimeDim {boolean | number | array}
Tell to VizBuilder if chart for this dimension only show data from last year, an specific year, or an interval of years. If hasTimeDim: true, VizBuilder will use data of all years available in cube. Defaults to `false`

| Key | Accepted value(s) | Default value |
| -------- | --- | -------- |
| type | `"AGE"`, `"GENDER"`, `"FLOW:FROM"`, `"FLOW:TO"`, `"NETWORK"`, `"LOCATION"`, `"OCCUPATION"`, `"EDUCATION"` | "UNKNOWN" |
| level | Number | 1 |
| measure | Number, String | 0 |
| hasTimeDim | Boolean, Number, Array | false |


