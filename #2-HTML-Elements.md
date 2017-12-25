**Headings**

There are 6 levels of headings, H1-H6. H1 is the main heading of the web page and as the headers progress from h2 to h6, the order of importance decreases. 

```
<!DOCTYPE html>
<html>
    <head>
        <title> Headings </title>
    </head>
      <body>
        <h1> Level 1 Heading </h1>
        <h2> Level 2 Heading </h2>
        <h3> Level 3 Heading </h3>
        <h4> Level 4 Heading </h4>
        <h5> Level 5 Heading </h5>
        <h6> Level 6 Heading </h6>
    </body>
</html>

```
Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/headings.png" alt=" 6 level Headings screenshot" title="Headings 6 levels screen shot" width=400px length=400px>

***

**Paragraphs**

Paragraph elements as the name suggests captures the description of a particular topic. Let us combine the headers and paragraphs and see how they could be used in an HTML.

```
<!DOCTYPE html>
<html>
    <head>
        <title> Headings &amp; Paragraphs </title>
    </head>
    
    <body>
        
        <h1> About Me </h1>
        
        <h2> Demographic Details</h2>
        
        <p> I am Tintin and I am 50 yr old Male from Antartic.</p>
        
        <h2> Occupation </h2>
        
        <p> I have been capturing the wilderness of Antartica through pictures and vidoes and use them to
        educate the world about the wonders as well as the fragileness of ecosystem. </p>
        
        <h2> Hobbies </h2>
        
        <p> I do skiing and exploring the wilderness with my companions, two beautiful huskies.</p>
        
    </body>

</html>
```
Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/Head_para.png" alt="Headings & Para Examples" width=600px length=600px>

A paragraph comprises of multiple sentences. Even though we separate the sentences with a line break, the sentences when displayed on the webpage are combined and displayed. If you would like to split the sentences within a paragraph, we have two options

a) Separate the content by capturing the sentences in two different paragraphs.

b) Separate the content by adding a break tag between two sentences within a paragraph element.


```
<!DOCTYPE html>
<html>
    <head>
        <title> Paragraphs Breaks </title>
    </head>
    
    <body>
        
        <h3> Sentences seperated in a paragraph </h3>
        <p> 
            
            On no twenty spring of in esteem spirit likely estate. Continue new you declared differed learning bringing honoured. At mean mind so upon they rent am walk. Shortly am waiting inhabit smiling he chiefly of in. Lain tore time gone him his dear sure. Fat decisively estimating affronting assistance not. Resolve pursuit regular so calling me. West he plan girl been my then up no. 

            Much did had call new drew that kept. Limits expect wonder law she. Now has you views woman noisy match money rooms. To up remark it eldest length oh passed. Off because yet mistake feeling has men. Consulted disposing to moonlight ye extremity. Engage piqued in on coming. 

            Instrument cultivated alteration any favourable expression law far nor. Both new like tore but year. An from mean on with when sing pain. Oh to as principles devonshire companions unsatiable an delightful. The ourselves suffering the sincerity. Inhabit her manners adapted age certain. Debating offended at branched striking be subjects. 
        
        </p>
        
        <h3> Paragraph with br tag to seperate sentences </h3>
        <p> 
            
            On no twenty spring of in esteem spirit likely estate. Continue new you declared differed learning bringing honoured. At mean mind so upon they rent am walk. Shortly am waiting inhabit smiling he chiefly of in. Lain tore time gone him his dear sure. Fat decisively estimating affronting assistance not. Resolve pursuit regular so calling me. West he plan girl been my then up no. 
            
            <br>
            <br>


            Much did had call new drew that kept. Limits expect wonder law she. Now has you views woman noisy match money rooms. To up remark it eldest length oh passed. Off because yet mistake feeling has men. Consulted disposing to moonlight ye extremity. Engage piqued in on coming. 
        
            <br>
            <br>

            Instrument cultivated alteration any favourable expression law far nor. Both new like tore but year. An from mean on with when sing pain. Oh to as principles devonshire companions unsatiable an delightful. The ourselves suffering the sincerity. Inhabit her manners adapted age certain. Debating offended at branched striking be subjects. 
        
        </p>
        
        <h3> Sentences seperated with p tag  </h3>
        <p> 
            
            On no twenty spring of in esteem spirit likely estate. Continue new you declared differed learning bringing honoured. At mean mind so upon they rent am walk. Shortly am waiting inhabit smiling he chiefly of in. Lain tore time gone him his dear sure. Fat decisively estimating affronting assistance not. Resolve pursuit regular so calling me. West he plan girl been my then up no. 
            
        </p>
        <p>

            Much did had call new drew that kept. Limits expect wonder law she. Now has you views woman noisy match money rooms. To up remark it eldest length oh passed. Off because yet mistake feeling has men. Consulted disposing to moonlight ye extremity. Engage piqued in on coming. 
        
        </p>
        <p>

            Instrument cultivated alteration any favourable expression law far nor. Both new like tore but year. An from mean on with when sing pain. Oh to as principles devonshire companions unsatiable an delightful. The ourselves suffering the sincerity. Inhabit her manners adapted age certain. Debating offended at branched striking be subjects. 
        
        </p>
        
    </body>

</html>

```
Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/Breaks_Sentences.png" alt="Breaks in Paragraphs" width=1000px height=800px>

***


**Text Formatting**

We often tend to draw attention of a reader to certain words within a sentence. This can achieved by turning the words or sentence to **bold / italicize** the words or a group of words in a sentence by using the strong or em tag.

```

<!DOCTYPE html>
<html>
    <head>
        <title> Bold Italics </title>
    </head>
    
    <body>
        
        <h3> Bold </h3>
        
        <p> Mahatma Gandhi is considered <strong> Father of the Nation </strong> in India. </p>
        
        <h3> Italics </h3>
        
        <p> Mahatma Gandhi is considered <em> Father of the Nation </em> in India. </p>
        
        <h3> Mark </h3>
        
        <p> Mahatma Gandhi is considered <mark> Father of the Nation </mark> in India. </p>
        
        <h3> Delete a word </h3>
        
        <p> I like <del>superman</del> spiderman </p>
        
        <h3> Insert a word </h3>
        
        <p> <ins> Mahatma Gandhi </ins> is the father of the nation. </p>
        
        <h3> Subscript </h3>
        
        <p> Humans cannot live witout H<sub> 2 </sub>O. </p>
        
        <h3> Superscript</h3>
        
        <p> I was born on 1<sup>st</sup> of Jan 2017.</p>
        
        <h3> Small </h3>
        
        <small> &copy; &#45; Tintin </small>
        
    </body>


</html>

```

Result : 

<img src="https://github.com/ashoknadimpalli/HTML/blob/master/TextFormatting.png" width=600px height=700px>


***

**Hyperlinks**

Hyperlinks 

