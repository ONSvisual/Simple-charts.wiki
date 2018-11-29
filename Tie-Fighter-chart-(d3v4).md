![screenshot-2017-10-11 screenshot](https://user-images.githubusercontent.com/2945099/31428358-67fedc7c-ae62-11e7-8fc2-33544e487922.png)

For this chart, make sure you're using the d3v4 branch of simple-charts.

## Data
This template is good for data that has

- Distribution

It's good at generalising series extremes (min-max, 10-90th pencentile) and averages (mean, median). 

## Usage
This template is used in 
- [Gender Pay Gap explorer](https://visual.ons.gov.uk/explore-the-gender-pay-gap-and-test-your-knowledge/)

## File structure
The files for each chart should be of the following format:

![image1](https://user-images.githubusercontent.com/2945099/30038486-1e58ac22-91bd-11e7-8356-96fd6a65c33d.png)

The config file contains all the variables which you can adjust. Data.csv contains the data for your graph. The lib folder contains javascript libraries used. You'll also need the images folder.

If you’re making several charts they can share the same “lib” file as follows

![image2](https://user-images.githubusercontent.com/2945099/30038487-1e5cae94-91bd-11e7-9081-0ddaada98876.png)
![image3](https://user-images.githubusercontent.com/2945099/30038489-1e5d9f70-91bd-11e7-8ca6-8456a303b9da.png)
![image4](https://user-images.githubusercontent.com/2945099/30038488-1e5d650a-91bd-11e7-9746-3b1acf695c96.png)

## Data file
Save your data in csv form of the following format: 

| name | imin| imax|median|
| ------------- | ------------- |------------- | ------------- |
|North West|-58|160|100|
|North East|87	|110|101|
|Wales|56|120|102|

## config.json

Open the “config.json” file.  You can open this in a text editor such as Notepad++ or TextEdit or download a code editor such as Atom, Dreamweaver, Brackets or Sublime Text.

### essentials
These contain the main variables which the chart will need and will possibly need changing for each new chart.
```
"graphic_data_url": "data.csv",
```
where data.csv is the name of the data file, must be in csv form.

`"dateFormat":"",` set the time format for reading the data and annotations. See the [D3 wiki on time format](https://github.com/d3/d3/wiki/time-formatting) for more details. Can be set to blank if dealing with non time groups in the data. 

`"legendLabels" : ["median","min / max"],` specifies the text for the legend.
`"legendStyle"` can be `"rect"` or left blank for thin lines.
`"colour_palette": [ "#274796" , "#E73F40"]` specifies the colour for the legend.

```       
"sourceText":["Labour Market Statistics, February 2015, Table A02"],
"sourceURL":["http://www.ons.gov.uk/ons/publications/re-reference-tables.html?edition=tcm%3A77-350752"],
```
The source text and link is set with the above options.

```
"annotationChart": ["Example annotation"],
"annotationBullet": ["Example annotation"],
"annotationXY":[["60","North East"]],
"annotationAlign":["middle"],
```
Annotations can be set using the above options. `annotationChart` lists the words to display on the annotation. `annotationBullet` is the words listed as a bullet point in the small version of the graph.`annotationXY` specifies the x and y position of the annotation. `annotationAlign` sets the [text-anchor](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-anchor) attribute of the annotation.

Set `minmaxonly` to `true` if you only want to display the min and max values from the data. The colours will be taken from the `colour_palette` array. This could be useful for example for showing values at two different snapshots.

`"tooltip":"true"` sets a tooltip to be displayed on hovering over the dots. Note if you include the median values in the csv but not display them, they'll still show up in as tooltip. You'll need to delete that column from the dataset.

`arrows` can be used to draw arrows on the lines. `start` draws it at the beginning of the line going left, useful for decreasing amounts. `end` draws it at the end of the line going right, useful for increasing amounts. `both` draws both arrows, could be used to show the value of a change with an annotation.`lowtohigh` automatically puts arrows on depending on whether column 2 is higher than column 1. `hightolow` automatically puts arrows on depending on whether column 1 is higher than column 2. These last two options are useful for changes in time, e.g some regions go up over time and some regions go down. 

`"xAxisLabel":"Amount", sets the label for the x axis
`"yAxisLabel":"Regions and Countries",`sets the label of the y axis
`"xAxisScale":` sets the scale of the x axis. Can be set manually as an array of values e.g. [0,95] or `auto_zero_max` or `auto_min_max`.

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

`"x_num_ticks_sm_md_lg" : [6,8,10],`sets the preference for the number of ticks on the x axis.

A centre line can be set at a set by setting `centre_line` to true and plotted at `centre_line_value` with
```
"centre_line" : false,
"centre_line_value" : 0
```