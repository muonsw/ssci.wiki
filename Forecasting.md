## Forecasting functions

* [Exponential Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#exponential-smoothing)
* [Holt Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#holt-smoothing)
* [Holt Winters Smoothing](https://github.com/muonsw/ssci/wiki/Forecasting#holt-winters-smoothing)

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

A forecasting procedure relying on simple updating equations to calculate the forecast. The data series should be evenly spaced in the x-coordinate, have no seasonality but can have a trend.

**.data(data)**

Sets the data to be passed to the smoothing function.

**.x([function])**

Sets or gets if no function is defined the function used to obtain the data for the x coordinates

**.y([function])**

Sets or gets if no function is defined the function used to obtain the data for the y coordinates

**.factor([value])**

Sets or gets the factor for the exponential smoothing

**.trend([value])**

Sets or gets the factor for the trend for the exponential smoothing

**.initialLevel([value])**

Used to specify the initial value of the level parameter or return it if no value is specified.

**.initialTrend([value])**

Used to specify the initial value of the trend parameter or return it if no value is specified.

**.output()**

Returns the smoothed data points as an array of points i.e. [[x1, y1], [x2, y2]]

**.residuals()**

Returns the residuals for each data point

**.sumSquares()**

Returns the sum of the squares of the residuals

**.forecast(value)**

Forecast the y coordinate value number of periods ahead. If the data is monthly it will be 'value' months ahead.

#### Example
```javascript
var dObj = ssci.fore.holt()
                    .x(function(d) { return d.x; })
                    .y(function(d) { return d.y; })
                    .data(data)
                    .factor(0.3)
                    .trend(0.3);

dObj();
```

### Holt-Winters Smoothing

A procedure used to calculate the forecast for a data series with a trend and multipicative seasonality. The data series should be evenly spaced in the x-coordinate. The function is coded differently to the other functions. There are no parameters to pass with the main function. A foreHoltWinter() object is created and parameters are passed via setter functions.

**.data(data)**

Sets the data to be passed to the smoothing function.

**.x([function])**

Sets or gets if no function is defined the function used to obtain the data for the x coordinates

**.y([function])**

Sets or gets if no function is defined the function used to obtain the data for the y coordinates

**.level([value])**

Sets or gets the factor for the exponential smoothing

**.trend([value])**

Sets or gets the factor for the trend for the exponential smoothing

**.season([value])**

The seasonal factor to apply. It can take a value between 0 and 1. This factor is used to correct for the seasonality. If used with no parameter it returns the current factor. Defaults to 0.3.

**.period([value])**

The periodicity of the data e.g. 12 for monthly data. If used with no parameter it returns the current periodicity. Defaults to 12.

**.initialLevel([value])**

Used to specify the initial value of the level parameter or return it if no value is specified.

**.initialTrend([value])**

Used to specify the initial value of the trend parameter or return it if no value is specified.

**.initialSeason(value)**

Used to set the initial values for the first 'period' values of the seasonal component. Must be passed an array with the same number of values as 'period'.

**.output()**

Returns the smoothed data points as an array of points i.e. [[x1, y1], [x2, y2]]

**.residuals()**

Returns the residuals for each data point

**.sumSquares()**

Returns the sum of the squares of the residuals

**.forecast(value)**

Provides a set of points that are n+1 to n+value periods ahead of the last data point.

#### Example
```javascript
var dObj = ssci.fore.holtWinter()
                    .x(function(d) { return d.x; })
                    .y(function(d) { return d.y; })
                    .data(data)
                    .factor(0.3)
                    .trend(0.3)
                    .season(0.3)
                    .period(12);

dObj();
```