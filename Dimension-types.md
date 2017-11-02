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
Define recommended chart for this dimension. Above you can see custom chart type.

| TYPE | Description | Default Chart |
| --- | --- | --- |
| AGE | BarChart | BarChart |
| FLOW | | Treemap |
| NETWORK | | NetworkChart |
| LOCATION | Geomap | Geomap |
| OCCUPATION | Treemap | Treemap |
| EDUCATION | Treemap | Treemap |

### level {number}
Set depth in chart for this dimension (Default is 1)



