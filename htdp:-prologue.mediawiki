<h3>Introduction to Dr Racket<\h3>

<h4>Dr Racket as an IDE:</h4>
<ul>
  <li>Top half is definitions area and bottom half is interactions area </li>
  <li>Instructions to compute are entered in the definitions area while outputs of computation are displayed in the interactions area </li>
<\ul>

<br/>

<h4>Writing programs in Dr Racket:</h4>
<ul>
  <li>Programs consists of expressions. In the context expressions begin with a ( and end with )<\li> 
  <li>Each set of parenthesis consists of an operator followed by one or more operands.</li>
  <li>Operators may be numbers, text, boolean values, images or other expressions.</li>
<ul>
  <li> Operators with numerical operands (or expressions that return numbers) include: </li>
    <ul>    
      <li>+, -, /, *</li>
      <li>number->string</li>
      <li>>, <, =</li>
    </ul>

  <li>Operators with string (text) operands (or expressions that return strings) include: </li> 
    <ul>
      <li>string-append, string-length, string->number</li>
    </ul>
  <li>Operators with boolean (#true, #false) operands (or expressions that return booleans) include:</li>
  <ul>
    <li>and, or, not</li>
  </ul>
  <li>Operators with image operands (or expressions that return images) include:</li>
  <ul>
    <li>image-height, image-width</li>
  </ul>
</ul>

<br/>
<h4>Images:</h4>
<ul>
  <li>Expressions can be used to generate images, e.g. (circle 10 "solid" "red") will create an solid red circle with a diameter of 10, (rectangle 10 15 "outline" "blue") will create an empty rectangle with a blue outline and a width of 10 and a height of 15</li>
  <li>Images can be composed using the operation overlay e.g. (overlay x y) will overlay the image x on the image y</li>
  <li>A grid can be constructed using the operation empty-scene e.g. (empty-scene x y) will produce a grid with an width of x and a height of y. The origin will sit at the top left hand corner of the grid</li>
</ul>
