## Borders

Borders can be either a solid line, dotted lines, dashed lines or double lines. The below example articulates the various scenarios.

```
HTML 

<!DOCTYPE html>
<html>
    <head>
        <title> Borders </title>
        <link rel="stylesheet" type="text/css" href="style8.css">
    </head>
    <body>
        
        <div id="box1" class="border">
        
            <p> This is a Box1. </p>
        
        </div>
        
        <div id="box2" class="border">
        
            <p> This is a Box2. </p>
        
        </div>
        
        <div id="box3" class="border">
        
            <p> This is a Box3. </p>
        
        </div>
        
        <div id="box4" class="border">
        
            <p> This is a Box4. </p>
        
        </div>
    
    </body>



</html>

CSS 

.border {
    
    background: #452F74;
    color:beige;
    text-align: center;
    padding: 40px;
    margin: 0px 0px 20px;
    width: 300px;
}

#box1 { border: solid 5px yellow;}
#box2 { border: dotted 5px yellow;}
#box3 { border: dashed 5px yellow;}
#box4 { border: double 10px yellow;}

```
Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/Borders.png" width=400px height=600px>


***

