# Dynamic JavaScript Quiz with multiple choice questions and sliders
![](https://user-images.githubusercontent.com/22635434/36728148-b642a22a-1bb7-11e8-8273-920706b488b7.png)

The files for this should be in the following order: 

![](https://user-images.githubusercontent.com/22635434/36728309-32f85a44-1bb8-11e8-85e7-1672eaa84fac.png)

There is no csv file for the data as the config file contains the variables you will need to change. 
To change the header image, you will need to save the svg in the img folder and put the url in the code like this:
 `"imgFull":"url(img/ChildrenSpending_header_outlines-01.svg)",`

 `"imgMobile":"url(img/ChildrenSpending_mobile_outlines-03.svg)",`

### The Questions

For questions that are multiple choice, you will need to ensure you have the correct 'type', which is nested in the questions variable.

### Multiple Choice

`  "type": "multiple",`

For the question content, you will need to fill in the following variables with your content:

`  "question": "Which age group spent the largest percentage of their money on ice cream?",`

`        "options": ["7-to-9-year-olds", "10-to-12-year-olds", "13-to-15-year-olds"],`

`        "correctAnswer": "7-to-9-year-olds",`

`  "explainerCorrect": "Correct! The Answer is A. 22% of seven to nine year olds bought at least one ice cream, compared to 15% of 13-to-15 year olds.",`

`        "explainerIncorrect": "Incorrect! The Answer is A. 22% of seven to nine year olds bought at least one ice cream, compared to 15% of 13-to-15 year olds."`

### Sliders

Near the top of the config file, there is a variable called setValue.
**The correct answer for your slider must correspond to it's position in the text.** For example, if questions 1 & 2 are not sliders, put two 0s. If question 3 is a slider and the answer is 14, type in the answer in the 3rd position.
`  "setValue": [0, 0, 14, 50, 0],`

Similarly to the multiple choice questions, you input your content in the same way, but there are several additional features.
Type must equal Slider so your code knows what to draw. 

      `  "type": "slider",`

You must leave options blank.
     
  ` "options": [],`

tickOne and tickTwo are the ranges that your slider is to go between. You only change these if you change the range of your question.

 `       "tickOne": "0%",`

`        "tickTwo": "100%",`

Content is what you want your numbers to display as, e.g £/%/pence etc.
![](https://user-images.githubusercontent.com/22635434/36728969-79d8f494-1bba-11e8-8922-2470bab3e4c6.png)

`        "content": "%",`

The img is the svg you wish for your slider to appear as. So in the example, the slider is a little shoe. Like before, you must save this in your img folder and use the url in the config.

 `       "img": "img/boy_and_girl-05.svg"`


### The HTML

There are very few things you should need to change in the HTML. These include the title aand information that depends on how many questions you add to your quiz. 
If you add more than the current 5 questions, you must add extra forms. Follow the pattern that has already been implemented. (Remember, counting starts at zero so if you add a sixth question, it will be form5.

`      <form class="form" id="form4">`

On the last question, you don't want the code to display "Next button"
Therefore, you need to change this following line of code. The number will be the last form that you have included. (If you have 6 questions, you will change this to #form5).


`            if ("#form" + question == "#form4") {
              d3.select("#next-button").remove();
            }
          }`

    