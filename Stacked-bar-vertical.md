![screenshot-2017-9-27 screenshot 1](https://user-images.githubusercontent.com/2945099/30932917-e6c715f8-a3c0-11e7-99df-08b532cbdf8e.png)

The files for each chart should be of the following format:

![image1](https://user-images.githubusercontent.com/2945099/30038486-1e58ac22-91bd-11e7-8356-96fd6a65c33d.png)

The config file contains all the variables which you can adjust. Data.csv contains the data for your graph. The lib folder contains javascript libraries used. You'll also need the images folder.

If you’re making several charts they can share the same “lib” file as follows

![image2](https://user-images.githubusercontent.com/2945099/30038487-1e5cae94-91bd-11e7-9081-0ddaada98876.png)
![image3](https://user-images.githubusercontent.com/2945099/30038489-1e5d9f70-91bd-11e7-8ca6-8456a303b9da.png)
![image4](https://user-images.githubusercontent.com/2945099/30038488-1e5d650a-91bd-11e7-9746-3b1acf695c96.png)

## Data file
Save your data in csv form of the following format: 

| group | 1985/86| 1986/87|1987/88|
| ------------- | ------------- |------------- | ------------- |
|Rail|30.4|6.036	|0.321|
|Underground|30.8	|6.238	|0.315|
|Light rail  and tram 	|32.4|6.339|0.301|

## config.json

Open the “config.json” file.  You can open this in a text editor such as Notepad++ or TextEdit or download a code editor such as Atom, Dreamweaver, Brackets or Sublime Text 2.

### essentials
These contain the main variables which the chart will need and will possibly need changing for each new chart.
```
"graphic_data_url": "data.csv",
```
where data.csv is the name of the data file, must be in csv form

`"dateFormat":"",` set the time format for reading the data and annotations. See the [D3 wiki on time format](https://github.com/d3/d3/wiki/time-formatting) for more details. Can be set to blank if dealing with non time groups in the data. 

`"legendLabels" : ["1985/86","1986/87","1987/88","1988/89","1989/90"],` specifies the text for the legend.

```       
"sourceText":["Labour Market Statistics, February 2015, Table A02"],
"sourceURL":["http://www.ons.gov.uk/ons/publications/re-reference-tables.html?edition=tcm%3A77-350752"],
```
The source text and link is set with the above options.

```
"annotationChart": ["Example annotation"],
"annotationBullet": ["Example annotation"],
"annotationXY":[["Light rail  and tram ","68.4"],["Underground","20"]],
"annotationAlign":["middle"],
```
Annotations can be set using the above options. `annotationChart` lists the words to display on the annotation. `annotationBullet` is the words listed as a bullet point in the small version of the graph.`annotationXY` specifies the x and y position of the annotation. `annotationAlign` sets the [text-anchor](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-anchor) attribute of the annotation.

Circle annotation can be set if `circles` is true and `annotationCXCY` specifies the x y position of the centre of the circle.
```
"circles" : true,    
"annotationCXCY":[["Rail","68.4"]],
```

`"yAxisLabel":"%",`sets the label of the x axis

`"yAxisScale":"auto_zero_max",` sets the scale of the x axis. Can be set manually. `auto_min_max` cannot be used here. 

`"yAxisBreak": true,` if true, draw the symbol for a shortened axis.

`"yAxisBreak_sm_md_lg": [65,65,65]` sets the width of the chart in the three different sizes.

### optional

```
"margin_sm": [20, 10, 55, 30],
"margin_md": [20, 10, 45, 30],
"margin_lg": [20, 10, 45, 30],
```
sets the margin for the three view sizes. 

```
"aspectRatio_sm" : [16,13],
"aspectRatio_md" : [16,12],
"aspectRatio_lg" : [16,10],
```
sets the aspect ratio for the three view sizes. 

`"mobileBreakpoint" : 610,` sets the width for the mobile/small view. 
`"xAxisTextFormat_sm_md_lg" : ["%y", "%Y", "%b %y"]` can be used to set the date format for the x axis if the data is a number and has been specified in the `dateFormat` option. It sets the date format for the three different views.
```
"x_num_ticks_sm_md_lg" : [6,8,10], 
"y_num_ticks_sm_md_lg" : [6,8,10],
```
sets the preference for the number of ticks on the x and y axis.

A centre line can be set at a set by setting `centre_line` to true and plotted at `centre_line_value` with
```
"centre_line" : false,
"centre_line_value" : 0
```
