## Forecasting functions

[Exponential Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#exponential-smoothing)

[Holt Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#holt-smoothing)

[Holt Winters Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#holt-winters-smoothing)

### Exponential smoothing
`ssci.fore.expon()`

A forecasting procedure relying on simple updating equations to calculate the forecast. The data series should be evenly spaced in the x-coordinate, show no trend and have no seasonality.

**.data(data)**

Sets the data to be passed to the smoothing function.

**.x([function])**

Sets or gets if no function is defined the function used to obtain the data for the x coordinates

**.y([function])**

Sets or gets if no function is defined the function used to obtain the data for the y coordinates

**.factor([value])**

Sets or gets the factor for the exponential smoothing

**.output()**

Returns the smoothed data points as an array of points i.e. [[x1, y1], [x2, y2]]

**.residuals()**

Returns the residuals for each data point

**.sumSquares()**

Returns the sum of the squares of the residuals

#### Example
```javascript
var dObj = ssci.fore.expon()
                    .x(function(d) { return d.x; })
                    .y(function(d) { return d.y; })
                    .data(data)
                    .factor(0.3);

dObj();
```

### Holt Smoothing

### Holt-Winters Smoothing
