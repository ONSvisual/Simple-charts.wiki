![screenshot-2017-9-25 bar-and-line](https://user-images.githubusercontent.com/2945099/30830690-b82cb7dc-a23c-11e7-976d-1e7ba8069f9f.png)

The files for each chart should be of the following format:

![image1](https://user-images.githubusercontent.com/2945099/30038486-1e58ac22-91bd-11e7-8356-96fd6a65c33d.png)

The config file contains all the variables which you can adjust. Data.csv contains the data for your graph. The lib folder contains javascript libraries used. You'll also need the images folder.

If you’re making several charts they can share the same “lib” file as follows

![image2](https://user-images.githubusercontent.com/2945099/30038487-1e5cae94-91bd-11e7-9081-0ddaada98876.png)
![image3](https://user-images.githubusercontent.com/2945099/30038489-1e5d9f70-91bd-11e7-8ca6-8456a303b9da.png)
![image4](https://user-images.githubusercontent.com/2945099/30038488-1e5d650a-91bd-11e7-9746-3b1acf695c96.png)

## Data file
To make a responsive line chart save your data in csv form of the following format: 

| date | var1 | var 2 | var 3| 
| ------------- | ------------- | ------------- | ------------- |
| 2000 |   |   |   |
| 2001 |   |   |   |
| 2002 |  |   |   |
| 2003 |   |   |   |

It’s important to insure the date column is named exactly “date”, with a lower case d. The first variable is plotted as a bar chart, the rest are plotted as lines. 

## config.json

Open the “config.json” file.  You can open this in a text editor such as Notepad++ or TextEdit or download a code editor such as Atom, Dreamweaver, Brackets or Sublime Text 2.

### essentials
These contain the main variables which the chart will need and will possibly need changing for each new chart.
```
"graphic_data_url": "data.csv",
```
where data.csv is the name of the data file, must be in csv form

Specify the date format the data uses – see the [D3 wiki about time formatting](https://github.com/mbostock/d3/wiki/Time-Formatting). 

```"dateFormat":"%b-%y```

```"colour_palette": [ "#274796" , "green", "#E73F40", "#7BCAE2" ],``` specifies the colours for each of the series. Values can be rgb(0,0,0), Hex values or colour names. 

`"legendLabels" : ["data1longerlabeltest", "data2longerlabeltest","data3"],` specifies the text for the legend

`"legendStyle":` can be `"rect"` for squares or blank which gives thin lines. 

```
"sourceText":["Source information"],
"sourceURL":["http://www.ons.gov.uk/ons"],
```
set the text and link for the source.

Set `"draggable": true,` if you want to be able to drag the annotations.

```
"annotationsChart" : [{
"xVal": "2003-06-23T00:00:00.000Z",
"yVal": 900,
"path": "",
"text": "T-bone hamburger swine pancetta kielbasa, ribeye boudin bresaola chicken. Flank andouille drumstick kielbasa biltong pancetta",
"textOffset": [0,0]
}]
```
Annotations are set on the chart by specifying the `xVal` and `yVal` as the X and Y co ordinates with respect to the data. `path` needs to be blank to draw a line. `text` is the text of the annotation. `textOffset` allows the annotations to be draggable and changes when are dragged. 

`"wordwrap":[30,20,10],` set where next line breaks should occur for long labels for the three different views. 

`"annoAlign": ["middle","middle","end"],` specifies the text anchor property of the annotation.

`"annotationBullet" : ["Some other annotation","Some more annotation"],` specifies what annotation to show on small scales. 

`"markers"` can be `false` to have a plain line or `true` for markers on each data point on the line. 

`"yAxisLabel"` specifies the label for the y-axis.

`"yAxisScale":"auto_zero_max",` set the y-axis. Other values are `"auto_min_max"` or an array with values e.g. `[0,150]`.

### optional 
```
"margin_sm": [60, 50, 0, 40],
"margin_md": [60, 50, 0, 40],
"margin_lg": [60, 50, 0, 40],
```
Sets the margin for the three different view sizes

```
"aspectRatio_sm" : [16,13],
"aspectRatio_md" : [16,12],
"aspectRatio_lg" : [16,10],
```
Set the aspect ratio for the three different view sizes

`"mobileBreakpoint" : 610,` set the width where the chart switches to the smallest view

`"xAxisTextFormat_sm_md_lg" : ["%y", "%Y", "%b %y"],` specifies the number for the x-axis for the three chart sizes
                
```
"x_num_ticks_sm_md_lg" : [7,17,17],    
"y_num_ticks_sm_md_lg" : [6,8,10],
```
Set the preference for number of ticks on x and y-axis. This can be overwritten by D3.

Add vertical lines annotations through
```
"vertical_line" : true,
"annotateLineX1_Y1_X2_Y2":[ [["2004",225],["2004",0]], [["2002",250],["2002",0]], [["2003",225],["2003",0]] ],
```
Where lines have a start position with x and y coordinate and an position with an x and y coordinate.

Rectangle annotations or highlights can be added

```
"annotateRect" : true,
"annotateRectX_Y" : [[["2004", 200],["2007", 0]], [["2007", 900],["2014", 0]]],
"lineColor_opcty" : [["#888", 0.2], ["#888", 0.4]],
```
Where the x and y coords of the top left and bottom right corner of highlighting rectangle are specified. `lineColor_opcty` set the colour and opacity of the rectangles.

```
"centre_line" : false,
"centre_line_value" : 0
```
Adds a horizontal line at y value `centre_line_value`
