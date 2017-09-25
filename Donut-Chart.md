![screenshot-2017-9-25 donut](https://user-images.githubusercontent.com/2945099/30828683-5b089c98-a236-11e7-8dd4-75813db2a2b6.png)

The files for each chart should be of the following format:

![image1](https://user-images.githubusercontent.com/2945099/30038486-1e58ac22-91bd-11e7-8356-96fd6a65c33d.png)

The config file contains all the variables which you can adjust. Data.csv contains the data for your graph. The lib folder contains javascript libraries used. You'll also need the images folder.

If you’re making several charts they can share the same “lib” file as follows

![image2](https://user-images.githubusercontent.com/2945099/30038487-1e5cae94-91bd-11e7-9081-0ddaada98876.png)
![image3](https://user-images.githubusercontent.com/2945099/30038489-1e5d9f70-91bd-11e7-8ca6-8456a303b9da.png)
![image4](https://user-images.githubusercontent.com/2945099/30038488-1e5d650a-91bd-11e7-9746-3b1acf695c96.png)

## Data file
To make a responsive line chart save your data in csv form of the following format: 

| group | value| 
| ------------- | ------------- |
| variable 1| 95.59292705  | 
| variable 2| 3.695606832  |  
| variable 3| 0.711466115  |  

The donut will be made up of how many variables are listed and the proportion of the donus is changed depending on the value for each variable. 

## config.json

### essentials
These contain the main variables which the chart will need and will possibly need changing for each new chart.
```
"graphic_data_url": "data.csv",
```
where data.csv is the name of the data file, must be in csv form.

`"legendStyle"` can either be `"rect"` or blank for lines.

`"legendLabels":[ "variable1" ,	"variable2" , "variable3" ],` specifies what to show for the legend.

```
"sourceText":["Source information"],
"sourceURL":["http://www.ons.gov.uk/ons"],
```
Specifies the text and link for the source.

For annotations change the options
```
            "annotationChart": [
                "annotation1",
                "annotation2"
            ],
            "annotationBullet": [
                "text donut chart annotation1",
                "text donut chart annotation2"
            ],
			
            "annotationXY":[
                [0,0],
                [-50,50]
            ],
            "annotationAlign":[
                "middle",
                "middle"
            ],
```
The option `annotationXY` specifies the co-ordinate of the annotation with [0,0] the centre of the circle. `annotationAlign` specifies the [text anchor](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-anchor) attribute. 

`colour_palette` specifies the colours of the donut segments and the legend. It can take `rgb(79, 166, 184)` values, HEX codes e.g. `#4286f4`, or colour names. 

### optional
```
"margin_sm": [10, 50, 35, 40],
"margin_md": [10, 50, 35, 40],
"margin_lg": [10, 50, 35, 40],
```
Sets the margin for the three different sized views.

```
"aspectRatio_sm" : [16,13],
"aspectRatio_md" : [16,12],
"aspectRatio_lg" : [16,10],
```
Set the aspect ratio for the three different views.

`"mobileBreakpoint" : 610` sets the width for the smallest view
