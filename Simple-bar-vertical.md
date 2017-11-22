![screenshot-2017-9-26 simple vertical](https://user-images.githubusercontent.com/2945099/30886377-ae8070c0-a30e-11e7-954d-b1da8f920ccc.png)

The files for each chart should be of the following format:

![image1](https://user-images.githubusercontent.com/2945099/30038486-1e58ac22-91bd-11e7-8356-96fd6a65c33d.png)

The config file contains all the variables which you can adjust. Data.csv contains the data for your graph. The lib folder contains javascript libraries used. You'll also need the images folder.

If you’re making several charts they can share the same “lib” file as follows

![image2](https://user-images.githubusercontent.com/2945099/30038487-1e5cae94-91bd-11e7-9081-0ddaada98876.png)
![image3](https://user-images.githubusercontent.com/2945099/30038489-1e5d9f70-91bd-11e7-8ca6-8456a303b9da.png)
![image4](https://user-images.githubusercontent.com/2945099/30038488-1e5d650a-91bd-11e7-9746-3b1acf695c96.png)

## Data file
Save your data in csv form of the following format: 

| date | value | 
| ------------- | ------------- |
|2008|58|
|2009|87|
|2010|56|
|2011|12|

## config.json

Open the “config.json” file.  You can open this in a text editor such as Notepad++ or TextEdit or download a code editor such as Atom, Dreamweaver, Brackets or Sublime Text 2.

### essentials
These contain the main variables which the chart will need and will possibly need changing for each new chart.
```
"graphic_data_url": "data.csv",
```
where data.csv is the name of the data file, must be in csv form

`"colour_palette": [ "#274796"]` sets the colour of the bars. `"negative_colour":["#D32F2F"]` set the colour of bars if they are negative.
        
`"dateFormat":"%Y",` set the time format for the annotations. See the [D3 wiki on time format](https://github.com/d3/d3/wiki/time-formatting) for more details. Set the date format to blank if you want to not use dates as the names of your bars. 
        
```       
"sourceText":["Labour Market Statistics, February 2015, Table A02"],
"sourceURL":["http://www.ons.gov.uk/ons/publications/re-reference-tables.html?edition=tcm%3A77-350752"],
```
The source text and link is set with the above options.

```
"annotationChart": ["Bar annotation  words  more words","Claws in your leg"],
"annotationBullet": ["The three troughs are due to the economic downturns in the early  1980s, early 1990s and late 2000s. The most recent downturn had  less impact on the employment rate than previous downturns",
"Claws in your leg. Purr for no reason"],
"annotationXY":[["1984","-1"],["2008","3"]],
"annotationAlign":["middle","middle"],
```
Annotations are set up these options. `annotationChart` set the words for charts in medium and large view. A double space forces a new line. `annotationBullet` is the text displayed belowed the graph in bullet points in the small view. `annotationXY` specifies the positions of the annotations. `annotationAlign` sets the [text-anchor](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-anchor) attribute of the annotation.

`"yAxisLabel":"%",` set the label for the y axis.
`"yAxisScale":[-3,6],` set the range of the y axis. Other options include `auto_min_max` or `auto_zero_max`.
If the data is far from the 0, you can add the symbol to represent that the y axis has been shortened with `"yAxisBreak": true,`.
`"yAxisBreak_sm_md_lg": [65,65,65]` set the height of the chart in the three different sizes. 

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

`"y_num_ticks_sm_md_lg" : [6,8,10],` set the preference for the number of ticks on the y axis. D3 can override these.

```
"vertical_line" : true,
"annotateLineX1_Y1_X2_Y2":[
[["1995",6],["1995",-3]],  
[["2013",6],["2013",-3]]
],
```
Vertical lines can be added using these variables. `annotateLineX1_Y1_X2_Y2` specifies the start and end points of the lines.

```
"annotateRect" : true,
"annotateRectX_Y" : [ [[40, "South West"],[75, "West Midlands"]]],
"lineColor_opcty" : [["#888", 0.2]],
```
Adds a rectangle to the chart if `annotateRect` is true. `annotateRectX_Y` sets the top left and bottom right position of the rectangle. The colour and opacity is specified with `lineColor_opcty`

```
"centre_line" : false,
"centre_line_value" : 0
```
If `centre_line` is `true` it draws a line across all the bars at the value specified in `centre_line_value`.