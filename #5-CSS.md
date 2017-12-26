# Text Formatting

Expressing a part of a sentence or a whole sentence by formatting the text has been observed in our daily readings either in the newspaper or journals or magazines etc. CSS has functions that let us play with the appearance of the text content on the web page. The below HTML when displayed on the webpage with out any modification would look as seen below and the subsequent modifications to the text will allow us gauge the difference in the characteristics.

```
<!DOCTYPE html>
<html>
    <head>
        
        <title> Text Styling &amp; Formatting </title>
        <link rel="stylesheet" type="text/css" href="style7.css">
    
    
    </head>
    
    <body>
        
        <h3> No Text Styling </h3>
        
        <p> Audience is cheering for Chesea football team.</p>
    
    </body>

</html>
```
Result:

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/Nostyle.png" width=400px height=200px>

***

### Formatting Scenario 1:

If we would like the entire text on the webpage to have a font size of 18 coupled with no bold/italicized text.

```
style7.css sheet: 

* {
    margin: 0px;
    padding: 0px;
    font-weight: normal;
    font-size: 18px;
}

```
Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/FormatScen1.png" width=400px height=200px>

***

### Formatting Scenario 2:

Alter font size and boldness of the letters. 

**Font Size:**

em is used as a measure of the current font size on the web page.In the below example we used the default font size of 18px so em will currently assume the 18px. Header is assigned 2em, which means 36px and paragraph has 1.5 em, which means 27px.  

**Font Weight:**

If you would like the letters to be bolder or lighter , we would use the Font weight option and assign the corresponding values. It has values from 100 to 900 , with a 100 increment that will increase the boldness of the letters. We could also specify values such as bolder, lighter, normal and inherit.



```
style7.css 

* {
    margin: 0px;
    padding: 0px;
    font-weight: normal;
    font-size: 18px;
}


h1,h2,h3,h4,h5,h6 {
    
    padding: 10px 0px;
    font-weight: bold;
    font-size: 2em;
    color: black;
}

p {
    padding: 10px 0px;
    font-size:1.5em;
     color: #364E86;
}
```

Result: 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/fontsizeweight.png" width=400px height=200px>

***

### Formatting Scenario 3:

Text Indenting: Indenting a text box to start from a specific position.
Text Transform: Convert the text into upper or lowercase
Letter spacing: Adjust the space between two letters.
Line height: Adjusting the line's height to a specified value.

```
style7.css

* {
    margin: 0px;
    padding: 0px;
    font-weight: normal;
    font-size: 18px;
}


h1,h2,h3,h4,h5,h6 {
    
    padding: 10px 0px;
    font-weight: bold;
    font-size: 2em;
    color: black;
    line-height: 5;
}

p {
    padding: 10px 0px;
    font-size:1.5em;
     color: #364E86;
    font-weight: 
}

```

Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/Formatscenario3.png" height=400px width=500px>






