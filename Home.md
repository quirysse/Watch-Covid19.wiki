# Welcome to the Watch-Covid19

## Main goals of this piece of software:
* Make the link between different country databases: Covid-19 and country facts
* Perform some data analysis on the raw data: curve smoothing, speed and acceleration monitoring, exponential curve fitting, etc.
* Provide graphical summary that is easy to read and easy to share

## Two main sources of data are tied together:
* [REST COUNTRIES](https://restcountries.eu/)
* [2019 Novel Coronavirus COVID-19 (2019-nCoV) Data Repository by Johns Hopkins CSSE](https://github.com/CSSEGISandData/COVID-19)

## Example of what is possible
`canada = database['CA']`  
`numpy_array = canada['timeseries']`  
`population = canada['info']['population']`  
`death_by_million= numpy_array[-1] / population * 1e6`  

## ToDo list
* Manage external dictionary to support multiple languages
* Output a consistent HTML page with multiple graph (cumulative and rate for progression and death)
* Estimate the (moving) exponential base for each data series