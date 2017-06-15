*******************------Python------*******************
import sys
print (sys.executable)
print (sys.version)


class Employee:

	"""A sample Employee Class"""

	def __init__(self,first,last):
		self.first=first
		self.last=last

	@property
	def email(self):
		return '{}.{}@email.com'.format(self.first,self.last)

	@property
	def fullname(self):
		return '{} {}'.format(self.first,self.last)

emp_1= Employee('John','Smith')

print(emp_1.first)
print(emp_1.email)
print(emp_1.fullname)

***

import random
import sys
import os

class Person(object):
	__name=None
	__age=None
	__nationality=None

	def __init__(self, name, age, nationality):
		self.__name=name
		self.__age=age
		self.__nationality=nationality

	def get_name(self):
		return self.__name

	def get_age(self):
		return self.__age
	def get_nationality(self):
		return self.__nationality

class Student(Person):
	__grade=None
	__major=None

	def __init__ (self, name, age, nationality, grade, major):
		self.__grade=grade
		self.__major=major
		super(Student,self). __init__ (name,age, nationality)

	def get_grade(self):
		return self.__grade

	def get_major(self):
		return self.__major


Andy=Person('Andy', 16, 'Canadian')

print "The subject is called", Andy.get_name(),". He is", Andy.get_age(),"years old. He is", Andy.get_nationality(),"."

Sarah=Student('Sarah', 16, 'American', 11, 'Social Sciences')

print "The subject is called", Sarah.get_name(), ". She is", Sarah.get_age(), "years old. She is", Sarah.get_nationality(),". She is in grade", Sarah.get_grade(), ". Her major is", Sarah.get_major(),"."


****************------Regular Expressions------*****************

import re

f=open('Random_Characters.txt')

strToSearch=""

for line in f:
	strToSearch+=line

print(strToSearch)

patFinder1=re.compile('A7pBML')

findPat1=re.search(patFinder1,strToSearch)

print(findPat1.group())
print(findPat1.start())
print(findPat1.end())
print(findPat1.end())
print(findPat1.span())

findPat1=re.findall(patFinder1,strToSearch)

for i in findPat1:
	print(i)

splitFound=patFinder1.split(strToSearch)
print(splitFound)

subFound=patFinder1.sub('Real Text',strToSearch)
print(subFound)




***

123 Main St.

\d{1,5}
\s
\w+
\s
\w+
\.

'Jennifer\s\w+\s'



\d=any number
\D=anything but a number
\s=any space
\S=anything but a space
\w=any character
\W=anythin but a character
\.=any character except line break
\b=space that precedes or follows a complete word
?=0 or 1 repititions of preceding code
*=0 or more repititions of preceding code
{n}='n' repititions of preceding code
\d{5}=5 digits in a row
\d{1,5}=1 to 5 digits in a row
\$\d*\.\d{2}=searches for dollar amount like '$100.00'
\e=escape
\f=form feed
\n=newline
\r=carriage return
\t=tab
$=end of sentence
***Searching for mispelled words***

calend[ae]r

***lowercase letters***
[a-z]
***numbers***
[0-9]
***All capitals from A-F and lowercase from a-t and numbers from 0-4***
[A-Fa-t0-4]


*************------CSS3------****************

* {
	font-family: "Arial Black" Gadget, sans-serif;
}

div *{
	font-family: "Comic Sans MS", cursive, sans-serif;
}
/*class sitelink*/
.sitelink{
	font-family: Georgia,serif;
}

/*id tonyquote*/
#tonyquote{
	font-family:"Lucida Sans Unicode","Lucida Grande",sans-serif;
	color: black;
}

/*to change class 'sitelink' only inside parapgraphs*/
p.sitelink{
	font-family:"Palatino Linotype", "Book Antiqua", serif;
	color: black;
}

/*to change id 'tonyname' only inside spans*/
span#tonyname{
	font-family:"Times New Roman",Times,serif;
	color:blue;
}

/*target list items in ordered list in id tutorials*/
#tutorials ol li{
	color:purple;
}
/*target list items in unordered list in id tutorials*/
#tutorials ul li{
	color:green;
}

/*target paragraph inside h3 heading*/
h3+p{
	font-style:italic;
}

/*target link that follows h3 tag and in paragraph*/
h3+p>a{
	color:red;
}

/*target all parapgraphs that has a class*/
p[class]{
	background:gray;
}

/*target paragraphs that have id*/
p[id]{
	color:yellow;
}
/*target anything with alt 'nintendo'*/
*[alt~="nintendo"{
	background:orange;
	}]



/*add padding to top,right,bottom,left*/
#lorem{
	padding: 10px 10px 10 px 10px;
}
#lorem{
	padding:10px;
}
#lorem{
	padding-top:20px;
	padding-right:20px;
	padding-bottom:20px;
	padding-left:20px;
}

/*add margin to top,right,bottom,left*/
#lorem{
	margin: 10px, 10px, 10px, 10px;
}
#lorem{
	margin:10px;
}
#lorem{
	margin-top:20px;
	margin-right:20px;
	margin-bottom:20px;
	margin-left:20px;
}
/*border*/
#lorem{
border-top:5px solid #00308F;
border-bottom:5px dotted #00308F;
/*etc.*/
}
/*repeat-x for horizontal, repeat-y for vertical, no-repeat for no repeat*/
#lorem{
	background:#F2f3F4 url("Repeat.png") repeat;
}

#parent-div{
	background:#B2bEb5;
	border:0.1em solid black;
}

#default{
	background:#DBE9F4;
}

#centered{
	background:#89cff0;
	width:50%;
	margin:auto;
}

#centered-text{
	text-align:center;
}

/*absolute positioning*/
#top-left-pos{
	background-color:#89cff0;
	border:0.1em solid black;
	position: absolute;
	width:200px;
	height:100px;
	z-index:4;
}

#bottom-right-tl-parent{
	background-color:#dbe9f4;
	position: absolute;
	bottom:0px;
	right:0px;
}

#top-right-pos{
	background-color:#89cff0;
	border:0.1em solid black;
	position: absolute;
	width:200px;
	top:0px;
	right:0px;
}

/*fixed positioning, based on browser*/
#fixed-pos{
	position:fixed;
	top:0;
	left:0;
	width:100%;
	background:#dbe9f4;
	border:0.1em solid black;
	margin:0;
}

/*relative positioning*/
#relative-1{
	background-color:#dbe9f4;
	border:0.1em solid black;
	height: 100px;
}

#relative-2{
	position:relative;
	left:20px;
	top:30px;
	width:300px
	bacground-color:yellow;
	border:0.1em solid black;
}

img[src="LittleBrain.png"]{
	float:left;
	padding:10px;
}

/*clipping*/
div.little-brain-clip{
	position:absolute;
	width:100px;
	clip:rect(0px,50px,50px,0px);
}

div.little-brain-small{
	position:absolute;
	width:100px;
	height:50px;
}

div.overflow-visible{
	top:100px;
	overflow:visible;
}

div.overflow-hidden{
	top:200px;
	overflow:hidden;
}

div.overflow-scroll{
	top:300px;
	overflow:scroll;
}



a:hover{
	color:blue;
}

a:active{
	color:red;
}

a:visited{
	color:#989898;
}

body{
	background:#5d8aa8;
}

div#wrapper{
	margin:0 auto;
	background:white;
	width:800px;
	height:1500px;
}

header{
	display:block;
	padding-bottom:10px;
}

#websiteLogo{
	padding:5px 0px 0px 5px;
}

#horzNav{
	display:block;
	padding:5px 20px 5px 0px;
	background-color: black;
}

#horzNav a{
	text-decoration: none;
	padding: 0px 0px 0px 20px;
}

#horzNav a:hover{
	color:#89cff0;
}

main{
	padding: 10px 10px 20px 20px;
	float: left;
	width:600px;
}

#sidebar{
	padding: 20px 10 px 0 px 10 px;
	float: right;
	width:150px;
	height:auto;
	background: #DBE9F4;
}

h2{
	font-size:1em;
}

#para-1{
	text-align:left;
	text-indent:2em;
	letter-spacing:0.5em;
	word-spacing:0.5em;
}

footer{
	clear:both;
	background:black;
	color:white;
	padding:10px;
}

/*url("pic.png")*/

#sidebar-list{
	list-style-type:upper-roman;
	list-style-position:inside;
}

/*insert content before paragraph*/
p#para-1:before{
	conent:"*";
}

/*insert content after paragraph*/
p#para-1:after{
	content:"@";
}

/*inserrts count within list*/
h3{
	font-size=0.9em;
	counter-increment:num;
}

h4{
	font-size:0.7em;
	counter-increment:sub 2;
}

h3:before{
	content:counter(num)" ";
}

h4:before:{
	content:counter(num)"."counter(sub)" ";
}

/*style individual elements with facado class*/
#para-2:first-letter{
	font-size:25pt;
}

#para-3:first-line{
	background-color:yellow;
}

span:first-child{
	background:orange;
}

p:last-child{
	background:#fae7b5;
}

span:nth-child(2){
	background:#ffe4c4;
}

h3:hover{
	background-color:orange;
}

#commonquote{
	cursor:pointer;
	url(samp.cur);
}

#para-4{
	outline:2px solid blue;
}

#para-5{
	border: 2px solid black;
}

dl#buttons{
	width:150px;
}

dt.site-button{
	text-align:center;
	margin-bottom:5px;
}

dt.site-button a{
display:block;
color:white;
text-decoration:none;
}

dt.site-button s:link{
	background:blue;
	border:5px solid blue;
}

dt.site-button a:hover{
	background:green;
	border:5px solid blue;
}

dl#kids-pics a img.hidden{
	visibility:hidden;
	position:absolute;
	left:110px;
	top:400px;
}
/*Yuo can use js to make a slideshow*/
dl#kids-pics a hover img.hidden{
	visibility:visible;
}

#word{
	text-decoration:underline;
	text-decoration:line-through;
	text-decoration:overline;
	text-decoration:lowercase;
	text-decoration:uppercase;
	/*capitalize makes only the first letter uppercase*/
	text-decoration:capitalize;
}

/*preserve whitespace*/
#whitespace-pre{
	white-space:pre;
}

/*collapse white space*/
#never-wrap{
	white-space:nowrap;
}

/*preserve white space*/
#preserve-wrap{
	white-space:pre-wrap;
}

#left-right{
	direction:ltr;
}

#right-left{
	direction:rtl;
}

/*Tables*/
table{
	width:600px;
	caption-side:top;
	text-align:center;
	border:2px solid black;
}

td{
	border:2px solid black;
}

table#fixed{
	table-layout:fixed;
}

table#spacing{
	border-spacing:10px 15px;
	empty-cells:hide;
	border-collapse:collapse;
}

/*divs*/
div#div1,div#div2,div#div3{
	height:100px;
	width:100px;
	margin:10px;
	border:3px solid black;
}

/*drop shadow:right,down,blur amount,shadow,colour*/
#div1{
	box-shadow:5px 5px 5px 2px gray;
}

/*inner shadow:right,down,blur amount,shadow, colour; inset makes inner shadow*/
#div2{
	box-shadow:5px 5px 5px 2px gray inset;
}

/*glow:0 0 makes no offset therefore glow:right,down,blur amount, shadow, colour*/
#div3{
	box-shadow:0 0 10px 5px yellow;
}

div#div4,div#div5{
	height:30px;
	width:30px;
	font:20pt Arial;
}

#div4{
	text-shadow: 2px 2px 3px gray;
}

#div5{
	text-shadow:0 0 3px yellow;
}

div#div6,div#div7,div#div8,div#div9,div#div10{
	height: 100px;
	width: 100px;
	float: left;
}

#div6{
	background:rgb(0,0,205);
}
/*50%*/
#div7{
	background:rgb(0,0,205);
	opacity:0.5;
}
/*50%*/
#div8{
	background:rgba(0,0,205,0.5);
}

#div9{
background:hsl(205,100%,50%);
}
/**/
#div10{
background:hsla(205,100%,50%,0.5);
}

div#div11,div#div12,div#div13{
	height:100px;
	width:100px;
	float:left;
	border:3px solid black;
	text-align:center;
}

#div11{
	border-radius:30px;
}

#div12{
	border-radius:50px;
}

#div13{
	border-top-right-radius:30px;
}

div#div14,div#div15{
	height:92px;
	width:80px;
	float:left;
	background-image:url(nttlogo.png);
}
/*horizontal,vertical*/
#div14{
	background-size:200% 200%;
}

#div15{
	background-size:50% 50%;
}

/*Browser Prefixes:
moz: Firefox
ms: IE
o: Opera
webkit: Chrome/Safari
*/

div#div1,div#div2,div#div3,div#div4{
	height:100px;
	width:100px;
	margin:10px;
	border:3px solid black;
}

#div1{
	background:-webkit-linear-gradient(45deg,red,yellow,blue);
}

#div2{
	background:-webkit-linear-gradient(left top,red 20%,yellow 30%,blue 60%);
}

#div3{
	background:-webkit-repeating-linear-gradient(left top,red 20%, yellow 30%, blue 60%);
}

#div4{
	background:-webkit-radial-gradient(red 20%, yellow 30%, blue 60%);
}

div#div5,div#div6,div#div7,div#div7,div#div8{
	height:100px;
	width:100px;
	margin:20px;
	border:3px solid black;
}

#div5:hover{
	-webkit-transform:scale(2);
}

#div6:hover{
	-webkit-transform:rotate(45deg);
}

#div7:hover{
	-webkit-transform:skew(20deg,10deg);
}

#div8:hover{
	-webkit-transform:translate(20px,20px);
}

div#div9{
	height:100px;
	width:100px;
	margin:20px;
	border:3px solid black;
	background:orange;
}

/*Transitionals
ease:increasing change
ease-in:increase at start
ease-out:decrease at end
ease-in-out:Increase at start, decrease at end
linear:Contant change
*/

#div9:hover{
	background:red;
	border-radius:20px;
	-webkit-transition:2s ease-in-out;
}

div#div10{
	height:100px;
	width:100px;
	margin:20px;
	border:3px solid black;
	background:red;
}

/*Animate by changing attributes over time
Define name, duration, delay and changes to make*/

div#div10{
	width:100px;
	height:100px;
	background-color:red;
	position:relative;
	-webkit-animation-name:example;
	-webkit-animation-duratio:4s;
	-webkit-animation-delay:2s;
	animation-name:example;
	animation-duration:4s;
	animation-delay:2s;
}

@-webkit-keyframes example{
	0% {background-color:red;left:0px;top:0px};
	25% {background-color:yellow;left:200px;top:0px};
	50% {background-color:blue;left:200px;top:-200px};
	75% {background-color:green;left:0px;top:-200px};
	100% {background-color:red;left:0px;top:0px};
}

@keyframes example{
	0% {background-color:red;left:0px;top:0px};
	25% {background-color:yellow;left:200px;top:0px};
	50% {background-color:blue;left:200px;top:-200px};
	75% {background-color:green;left:0px;top:-200px};
	100% {background-color:red;left:0px;top:0px};
}

div#lorem{
	height:150px;
	width:450px;
	border:2px solid black;
	overflow:hidden;
}

div#lorem{
	-webkit-columns:4;
}

div#lorem{
	-webkit-column-rule:2px dashed black;
}

#container{
	height:150px;
	width:450px;
	border:2px solid black;
}

#container{
	display:-webkit-box;
}

#div1{
	-webkit-box-flex:2;
}

#div2{
	-webkit-box-flex:2;
}

#div3{
	-webkit-box-flex:3;
}
******************------JavaScript------*********************
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="utf-8">
		<script src="jstut.js"></script>

		<style type="text/css">
			body {font-size: 1.6em;}
			.hidden {display: none;}
			.show {display: inline !important;}
			button {
				border: 2px solid black; background: #E5E4E2;
				font-size: 0.5em; font-weight: bold; color: black;
				padding: 0.8em 2em;
				margin-top: 0.4em;
			}
		</style>

	</head>
	<body>
<!--Prompt() and alert()
		<p id="sayHello">
			Hello
		</p>

		<script>

		var yourName = prompt("What is your name?");

		if (yourName !=null){
			document.getElementById("sayHello").innerHTML="Hello"+yourName;
		}
		else{
			alert("Please enter a name next time");
		}

		</script>
		-->
<!--toFixed()
		<script>
		
		var balance=1563.87;
		document.write("Monthly Payment : ", (balance / 12).toFixed(2), "<br />");

		</script>
		-->
<!--Post/Pre-Increment Operators
		<script>
			var randNum=5
			document.write("randNum++ = ", randNum++, "<br />");
			document.write("--randNum = ", --randNum, "<br />");
		</script>
		-->
<!--Some math functions
		<script>
			document.write("Math.E=",Math.E, "<br />");
			document.write("Math.PI=",Math.PI, "<br />");
			document.write("Math.abs(-8)=",Math.abs(-8), "<br />");
			document.write("Math.cbrt(1000)=",Math.cbrt(1000), "<br />");
			document.write("Math.ceil(6.45)=",Math.ceil(6.45), "<br />");
			document.write("Math.floor(6.45)=",Math.floor(6.45), "<br />");
			document.write("Math.round(6.45)=",Math.round(6.45), "<br />");
			document.write("Math.log(10)=",Math.log(10), "<br />");
			document.write("Math.log10(10)=",Math.log10(10), "<br />");
			document.write("Math.max(10,5)=",Math.max(10,5), "<br />");
			document.write("Math.min(10,5)=",Math.min(10,5), "<br />");
			document.write("Math.pow(4,2)=",Math.pow(4,2), "<br />");
			document.write("Math.sqrt(1000)=",Math.sqrt(1000), "<br />");
			document.write("Math.cos(0)=",Math.cos(0),"<br />");

		</script>
		-->
<!--Random numbers
		<script>
		document.write("Random number (1-10)=",Math.floor((Math.random()*10)+1),"<br />");

		</script>
		-->
<!--Convert string numbers to actual numbers
		<script>
			document.write("Converted String : ", Number("3.14"), "<br />");
			document.write("Convert Int :" parseInt("5"), "<br />");
		</script>
		-->
<!--indexOf(),slice(),substr(),replace(),charAt()
		<script>
			var randStr= "A long "+"strng that "+"goes on and on";
			document.write("String Length ",randStr.length+"<br />");
			document.write("Index for \"goes\":", randStr.indexOf("goes"),"<br />");
			document.write(randStr.slice(19,23)+"<br />");
			document.write(randStr.slice(19)+"<br />");
			document.write(randStr.substr(19,4),"<br />");
			document.write(randStr.replace("and on", "forever")+"<br />");
			document.write("at Index 2:",randStr.charAt(2)+"<br />");
		</script>
		-->
<!--split(),trim(),toUpperCase(),toLowerCase()
		<script>
			var str="A long "+"string that "+"goes on and on"
			var strArray=str.split(" ");
			str=str.trim();
			document.write(str.toUpperCase()+"<br />");
			document.write(str.toLowerCase()+"<br />");
		</script>
		-->
<!--styling in js
		<script>
			var str="Random String";

			document.write("Big:",str.big(),"<br />");
			document.write("Bold:",str.bold(),"<br />");
			document.write("Font Color:",str.fontcolor(),"<br />");
			document.write("Font Size:",str.fontsize(),"<br />");
			document.write("Italics:",str.italics(),"<br />");
			document.write("Google:",str.link("http://google.com"),"<br />");
			document.write("Small:",str.small(),"<br />");
			document.write("Strike:",str.strike(),"<br />");
			document.write("Sub:",str.sub(),"<br />");
			document.write("Sup:",str.sup(),"<br />");
			
		</script>
		-->
<!-- '==' is for validating value, '===' is for validating value and type-->
<!--switches
		<script>
			var age=5;
			
			switch(age){}
			case 5:
				break;
			case 6:
				document.write("Go to Kindergarten"+"<br /">);
				break;
			default:
				document.write("Stay in school kids"+"<br />");
			}
		</script>
		-->
<!--conditionals
		<script>
			var age=5;
			var canIVote=(age>=18)? true:false;
			document.write(canIVote);
		</script>
		-->
<!--loops

		<script>
		var i=1;
		
		while (i<=10){
			document.write(i+"<br />");
			i++;
		}

		do{
			var guess =prompt("Guess a number bwetween 1 and 20");
		}while(guess != 15)
		alert("You guessed it!");

		for(j=0;j<=20;j++){
			if((j%2)===0){
				continue
			}
			if(j===15){
				break;
			}
			document.write(j+"<br />");
		}
		
		var customer={naem:"Bob Thomas",address:"123 Main",balance:50,50};
		for (k in customer){
			document.write(customer[k]+"<br />");
		}

		</script>
		-->
<!--Arrays
		<script>
			var tomSmith=["Tom Smith", "123 Main", 120.50];
			document.write("1st Index",tomSmith[0],"<br />");

			tomSmith[3]="tSmith@aol.com";

			tomSmith.splice(2,1,"Pittsburgh","PA");

			tomSmith.splice(4,1);

			document.write("Array:",tomSmith.valueOf(),"<br />");
			document.write("Array:",tomSmith.join(", "),"<br />");
			delete tomSmith[3];

			tomSmith.sort();

			var numbers=[4,3,9,1,20,43];

			numbers.sort(function(x,y){return x-y});

			document.write("Num Array:",numbers.toString(),"<br />");

			var combinedArray=numbers.concat(tomSmith);

			tomSith.pop();
			tomSmith.push("555-1212","US");
			tomSmith.shift();
			tomSmith.unshift("Tom Smith");

			for (i-0;i<tomSmith.length;i++){
				document.write(tomSmith[i], "<r />");
			}
			
		</script>
		-->
<!--Functions
		<script>
		function inArray(arrayToCheck,value){
			for (i=0;i<arrayToCheck.length;i++){
				if(arrayToCheck[i]===value){
					return true;
				}
			}
			return false;
		}
		var randArray=[1,2,3,4,5];
		document.write("In Array:", inArray(randArray,4),"<br />");
		document.write("In Array:", inArray(randArray,6),"<br />");

		function times2(num){
			var var2=2;
			return num*var2;
		}

		function times3(num){
			return num*3;
		}

		function multiply(func,num){
			return func(num);
		}

		document.write("3*15=",multiply(times3,15),"<br />");

		var triple=function(num){
			return num*3
		}

		document.write("3*45=",multiply(triple,45),"<br />");

		function getSum(){
			var sum=0;
			for(i=0;i<arguments.length;i++){
				sum+=arguments[i];
			}
		}
		document.write("Sum=",getSum(1,2,3,4,5,6),"<br />");

		function t2(theArray){
			var newArray=[];
			for(i=0;i<theArray.length;i++){
				newArray.push(theArray[i]*2);
			}
			return newArray;
		}
		document.write("Array Double=",t2([1,2,3,4,5]).toString(),"<br />");

		function factorial(num){
			if(num<=1){
				return 1;
			}
			else{
				return num*factorial(num-1);
			}
		}
		document.write("Factorial of 4=",factorial(4),"<br />");
		</script>
		-->
<!--Event handling: http://www.w3schools.com/jsref/dom_obj_event.asp
		<script>
			function openAlert(mess){
				alert(mess);
			}

		</script>
		<a href="JavaScript:void(0)" onClick="openalert('Hello')">
			Say Hello
			</a><br />
		<a href="JavaScript:void(0)" onClick="alert('Hi')">
			Say Something
			</a><br />

		<a href="JavaScript:void(0)"
		onmouseover="this.style.color='red';"
		onmouseout="this.style.color='blue'"
		ondblclick="this.text='You Double clicked me'"
		onmousedown="this.text='Dont\'t Press to hard'"
		onmouseup="this.text='Thank you'">
		Make me Red
		</a><br />

		<input type="text" id="randInput"
		onChange="var dataEntered=document.getElementById('randInput').value;
		alert('User Typed'+dataEntered)">

		<form action='#' id="sampForm">
		<input id='charInput' type="text">
		<p id="keyData">
		Key Data Here
		</p>

		<input type="submit" value="Submit">
		<input type="reset" value="Reset">
		</form><br />

		<img src="ntt-logo.png" id=logo>

		<button id="logoButton">
		Get Logo
		</button>

		<button id="clearInputs">
			Clear Inputs
		</button>

		<input id="mouseInput" type="text" size="30"><br />

		Mouse X: <input type="text" id="mouseX"><br />
		Mouse Y: <input type="text" id="mouseY"><br />

		<script>
			function getChar(event){
				if(event.which ==null){
					return String.fromCharCode(event.keyCode);
				}
				else if(event.which !=0 && event.charCode!=0){
					return String.fromCharCode(event.which);
				}
				else{
					return null;
				}
			}

			document.getElementById('charInput').onkeypress=function(event){
				var char=getChar(event||window.event)
				if(!char) return false;

				document.getElementById('keyData').innerHTML=char+" was clicked";
				return true;
			}

			document.getElementById('charInput').onfocus=function(event){
				document.getElementById('keyData').innerHTML="Input Gained Focus";
			}
			document.getElementById('charInput').onselect=function(event){
				document.getElementById('keyData').innerHTML="Text Selected";
			}
			document.getElementById('logoButton').onclick=function(event){
				document.getElementById('logo').className="show";
			}
			document.getElementById('logo').onmouseover=function(event){
				document.getElementById('logo').src="ntt-logo-horz.png";
				document.getElementById('mouseInput').value="Mouse"
			}
			document.getElementById('logo').onmouseout=function(event){
				document.getElementById('logo').src="ntt-logo.png";
				document.getElementById('mouseInput').value="Mouse Left Image";
			}
			document.body.onmousemove=function(e){
				e=e||window.event;
				var pageX=e.pageX;
				var pageY=e.pageY;

				if (pageX===undefined){
					pageX=e.clientX+document.body.scrollLeft+document.documentElement.scrollLeft;
					pageY=e.clientY+document.body.scrollTop+document.documentElement.scrollTop;
				}
				document.getElementById('mouseX').value=pageX;
				document.getElementById('mouseY').value=pageY;
			}
			document.getElementById('clearInputs').onClick=function(event){
				var inputElements=document.getElementsByTagName('input');

				for (var i=0;i<inputElements.length;i++){
					if(inputElements[i].type=="text"){
						inputElements.value[i]="";
					}
				}
			}


		</script>
		-->
<!--Element Styling
		<div id="sampDiv">
		Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed nec urna vel nisi laoreet ullamcorper eu a nunc. Nunc tortor urna, tempor in feugiat at, iaculis eu dui. Vestibulum vulputate quis nisl in convallis. Cras accumsan eu turpis eget scelerisque. In varius risus at dolor luctus, maximus imperdiet sem malesuada. Aliquam a tincidunt odio. Sed efficitur mauris ex, quis faucibus erat dapibus eu. Nam malesuada id risus sit amet mollis. Morbi id mattis sem, quis imperdiet erat. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Suspendisse tempor eu neque cursus blandit. Nullam ultrices sem vitae arcu cursus pharetra. Phasellus blandit nunc mi, efficitur euismod mauris hendrerit a.
		</div>

		<button id="chgBkColor">
			Background Color
		</button>

		<button id="chgBkImg">
			Background Image
		</button>

		<button id="chgBorderStyle">
			Border Style
		</button>

		<button id="chgBorderWidth">
			Border Width
		</button>

		<button id="chgBorderColor">
			Border Color
		</button>



		<script>
			document.getElementById('chgBkColor').onclick=function(event){
				document.getElementById('sampDiv').style.backgroundColor="#EFDECD";
			}

			document.getElementById('chgBkImg').onclick=function(event){
				document.getElementById('sampDiv').style.backgroundImage="url('repeatBkgrnd.png')";
			}
			document.getElementById('chgBorderStyle').onclick=function(event){
				document.getElementById('sampDiv').style.borderStyle="solid";
			}
			document.getElementById('chgBorderWidth').onclick=function(event){
				document.getElementById('sampDiv').style.borderWidth="thick";
			}
			document.getElementById('chgBorderColor').onclick=function(event){
				document.getElementById('sampDiv').style.borderColor="blue";
			}

		</script>
		-->
<!--Manipulating the DOM *** going multiple forward in history: history.go(x) and going back multiple in history: history.go(x) where x is multiple number
		<div id="sampDiv2">

		<p>
		Lorem ipsum dolor sit amet, 
		<em>
		consectetur adipiscing 
		</em>
		elit. Sed nec urna vel nisi laoreet ullamcorper eu a nunc. Nunc tortor urna, tempor in feugiat at, iaculis eu dui. Vestibulum vulputate quis nisl in convallis. Cras accumsan eu turpis eget scelerisque. In varius risus at dolor luctus, maximus imperdiet sem malesuada. Aliquam a tincidunt odio.
		</p>
		<p>
		Sed efficitur mauris ex, quis faucibus erat dapibus eu. Nam malesuada id risus sit amet mollis. Morbi id mattis sem, quis imperdiet erat. Pellentesque habitant morbi 
		<b>
		tristique senectus et netus
		</b>
		et malesuada fames ac turpis egestas. Suspendisse tempor eu neque cursus blandit. Nullam
		<em>
		ultrices sem
		</em> 
		vitae arcu cursus pharetra. 
		<b>
		Phasellus blandit nunc mi, 
		</b>
		efficitur euismod mauris hendrerit a.
		</p>

		</div>

		<img src="ntt-logo.png" id="logo2" alt="NTT Logo" height="180" width="180"><br />

		<button id="goToGoogle">
			Go To Google
		</button>

		<button id="forwardPage">
			Forward Page
		</button>

		<button id="backPage">
			Back Page
		</button>

		<button id="reload">
			Reload Page
		</button>

		<script>

		document.write("Current URL:",window.location.href,"<br />");
		document.write("Current HOST:",window.location.hostname,"<br />");
		document.write("Current Path:",window.location.pathname,"<br />");

		document.getElementById('GoToGoogle').onclick=function(event){
			window.location.href="http://google.con"
		}
		document.getElementById('forwardPage').onclick=function(event){
			history.forward();
		}
		document.getElementById('backPage').onclick=function(event){
			history.back();
		}
		document.getElementById('reload').onclick=function(event){
			window.location.reload(true);
		}

		var pElements=document.getElementsByTagName('p');
		pElements[1].style.backgroundColor='#EFDECD';
		document.childNodes[1].style.backgroundColor='#FAEBD7';
		var sampDiv2=document.getElementById('sampDiv2');
		sampDiv2.childNodes[0].style.backgroundColor="F0FFFF";
		sampDiv2.childNodes[0].childNodes[1].style.backgroundColor="#BFAFB2";
		document.write("Node Type:",sampDiv2.childNodes[0].childNodes[0].nodeType,"<br />");
		document.write("Node Name:",sampDiv2.childNodes[0].childNodes[1].nodeName,"<br />");

		var nttLogo2=document.getElementById('logo2');
		document.write("Logo has alt:", nttLogo1.hasAttribute("alt")"<br />");
		nttLogo2.setAttribute("alt","NTT Logo2");
		document.write("Logo has alt:", nttLogo1.getAttribute("alt","<br />");
		var attribList=document.getElementById('logo2').attributes;
		for (i=0;i<attribList.length;i++){
			document.write("Attribute",i,":",attribList[i].nodeName,":",attribList[i],NodeValue,"<br />");
		}

		var paragraph3=document.createElement("p");
		paragraph3.setAttribute("id","paragraph3");
		paragraph3.innerHTML="Blah Blah Blah";
		sampDiv2.appendChild(paragraph3);
			sampDiv2.insertBefore(paragraph3,sampDiv2.childNodes[0]);
		</script>
		-->
<!--OOP
		<script>
			var cust1={
				name:"John Smith",
				street:"123 Main",
				City:"Pittsburgh",
				state:"PA",
				email:"jsmith@aol.com",
				balance:120.50,
				payDownBal: function(amtPaid){
					this.balance-=amtPaid;
				},
				addToBal: function(amtCharged){
					this.balance +=amtCharged;
				},
			};

			document.write("Customer Name:",cust1.name,"<br />");
			cust1.street="215 Main";
			document.write("Customer Street:", cust1.street, "<br />");
			cust1.country="US"
			document.write("Customer Country:",cust1.country,"<br />");
			delete cust1.country;
			for(var prop in cust1){
				if(cust1.hasOwnProperty(prop)){
					document.write(prop,"<br />");
				}
			}
			document.write("name in cust1:","name" in cust1,"<br />");
			function getInfo(cust){
				return cust1.name+"lives at"+cust1.street;
			}
			document.write(getInfo(cust1),"<br />");
			cust1.payDownBal(20.50);
			cust1.addtoBal(10.00);
			document.write(getInfo(cust1),"<br />");

			function Customer(name,street,city,state,email,balance){
				this.name=name;
				this.street=street;
				this.city=city;
				this.state=state;
				this.email=email;
				this.balance=balance;
				this.payDownBal=function(amtPaid){
					this.balance-=amtPaid;
				};
				this.addToBal=function(amtCharged){
					this.balance+=amtCharged;
				};
			}

			var cust2=new Customer("Sally Smith", "234 Main", "Pittsburgh", "PA", "ssmith@aol.com",0.00);
			cust2.addToBal(15.50);
			Customer.prototype.isCreditAvail=true;
			Customer.prototype.toString=function(){
				return this.name+"lives at"+this.street;
			};
			document.write(cust2.toString());

		</script>
		-->
<!--Form Validation
		
			<div>
			Enter your name:
			<input id="name" name="name" type="text" size="30" onblur="isTheFieldEmpty(thid,document.getElementById('name_help'))" />
			<span id="name_help"></span>
			</div>

			<script>
			function editNodeText(regex,input,helpId,helpMessage){
				if(!regex.test(input)){
					if(helpId !=null)
						while (helpId.childNodes[0]){
							help.removeChild(helpId.childNodes[0]);
						}
				}
				else{
					if(helpId !=null){
						while(helpId.childNodes[0]){
							helpId.removeChild(helpId.childNodes[0]);
						}
					}
				}
			}
			function isTheFieldEmpty(inputField,helpID){
				returneditNodeText(/^[A-Za-z\.\'\-]{1,15}\s?[A-Za-z\.\'\-]{1,15}\?[A-Za-z\.\'\-]{1,15}/,inputField.value,helpId,"Please enter a valid name");
			}
			</script>
			-->
<!--Exception Handling
		<div>
			Enter your name:
			<input id="name" name="name" type="text" size="30" onblur="isTheFieldEmpty(thid,document.getElementById('name_help'))" />
			<span id="name_help"></span>
		</div>
		<script>
			var custArray=["Tom","Bob","Sally","Sue"];

			var getCust=function(index){
				if (index>custArray.length){
					throw new RangeError("Index must be>=0 and <="+custArray.length);
				}
				else{
					return custArray[index];
				}
			}

			try{
				document.write("Customer:",getCust(5),"<br />");
			}
			catch(ex){
				if (ex instanceof RangeError){
					document.write(ex.message+"<br />")
				}
			}
		</script>
		-->
	</body>
</html>

**************------HTML5------******************
<!DOCTYPE HTML>

<!-- domain name/address for hosting web servers-->
<!--uniform resource locator-->
http://newthinktank.com/html/html5.htm

<html lang="en">

<head>

<meta charset="UTF-8"/>
<!--
Comment:"redirect.html" is location that user is being redirected to. content is time of refresh
<meta http-equiv="refresh" content="3; url=redirect.html"/>
-->
<!--Description max 200 characters-->
<meta name="description" content="Learn everything you want about HTML5 in this video tutorial. Tags, conent sections, embedding media and more will be covered."/>

<!--Keywords max 1000 characters-->
<meta name="keywords" content="html5 canvas, html5 tutorial, html5 doctype, html5 tags, html5 video, learn html5"/>

<!--if index search engine indexes page, if noindex search engine does not index page, if follow search engine indexes hyperlinks, if nofollow search engine does not index hyperlinks, if archive search engine archives page, if noarchive search engine does not archive page-->
<meta name="robots" content="index,follow"/>

<!--links out to script-->
<script scr="randomcolorchange.js">
</script>

<!--Define default location for links on page, define before you provide any other link tags-->
<base href="http://localhost/html/"/>

<link rel="stylesheet" href="styles.css"/>

<link rel="icon" href="favicon.ico"/>

<title>
	HTML5 Tutorial
</title>

</head>



<body onload="alert('Hello')">
	
	<!--divs and spam preferred for styling not structure-->
	<div id="wrapper">
		<!--If user does not have js enabled-->
		<noscript>
			Please Enable JavaScript
		</noscript>

		<!--Define importance of elements using htags-->
		<h1>
			Change with click
		</h1>

		<!--structure with paragraph tags, break adds one line, paragraph adds two lines-->
		<p>
			jfkjndfkjf<br>vkjfdkjskjsdjknsd
		</p>

		<!--creates line between text-->
		<hr>

		<!--indents text-->
		<blockquote>
		</blockquote>

		<!--define where information came from-->
		<blockquote cite="http://epicquotes.org/view.php?id=151">
			Never, under any circumstances, take a sleeping pill and a laxative on the same night.
		</blockquote>

		<!--define where information came from-->
		<q cite="http://www.brainyquote.com/quotes/quotes/h/hennyyoung128883.html">
			If at first you don't succeed..
		</q>

		<!--paste information including white space-->
		<pre>
			ejkvekejrem     fkfkfk k fkrk4444   kkfkf
		</pre>

		<pre>
			<!--pastes code without executing it-->
			<code>
			function init(){
				var <var>h1tags</var>=document.getElementsByTagName("h1");
				<var>h1tags[0]</var>.onclick=changeColor
			}
			</code>
		</pre>
	</div>

	<div id="wrapper2">
		<!--If user does not have js enabled-->
		<noscript>
			Please Enable JavaScript
		</noscript>

		<!--Define importance of elements using htags-->
		<h1>
			Change with click
		</h1>
		
		<a name="pageTop">
			Top of Page
		</a>

		<a href="html5.html#pageBottom">
			Bottom of Page
		</a>


		<img id="danceImg" src="http://www.gifbin.com/bin/102009/1255606809_acrobatic_dance_fail.gif"
		width="237" height="178" alt="Dance Fail">
		<br>

		<b>
			Bold :B old Font
		</b>
		<br>
		<strong>
			Strong
		</strong>
		<em>
			Emphasis
		</em>
		<br>
		<i>
			italic>
		</i>
		<br>
		<small>
			Small
		</small>
		<br>
		<ins>
			Insert
		</ins>
		<br>
		<!--strikethrough-->
		<del>
			Delete
		</del>
		<br>
		<!--Sample programming output-->
		<samp>
			Sample Programming Output
		</samp>
		<br>
		<!--title pops up if mouse hovers over abbrv.-->
		This is an abbreviation <abbr title="abbreviation">abbrv.</abbr><br>
		<!--Italicizes word being defined and posts definition-->
		<dfn>Definition: </dfn> the formal statement of the meaning or significance of a word<br>
		<!--title pops up if the word is hovered over-->
		<dfn title="the formal statement of the meaning or significance of a word">
			Definition
		</dfn>
		<br>
		<!--Define keyboard input-->
		<kbd>
			Enter something here
		</kbd>

		<!--character entities-->
		<!--http://dev.w3.org/html5/html-author/charref-->
 		<!--displays character-->
		&cent;
		&pound;
		&yen;
		&copy;
		&reg;
		&deg;
		&frac14;
		&frac12;		
		&sup2;

		<!--alternate way to print superscript and subscirpt-->
		4<sup>2</sup><br>
		CO<sub>2</sub><br>

		<!--direction for characters-->

		<!--right to left=rtl-->
		<bdo dir="rtl">Words</bdo>

		<!--for pronunciation-->
		<ruby>
			Hello
			<rt>
				hello
			</rt>
		</ruby>

		<!--hyperlinks-->
		<a href="http://youtube.com" title="Youtube">
			Youtube
		</a>
		<!--(19:41) Refer to stylesheet in css to change colour of text etc.-->

		<!--html5.html is the file name-->
		<a href="html5.html#pageTop">
			Top of Page
		</a>

		<a id="pageBottom">
			Bottom
		</a>

		<a href="mailto:derekbanas@aol.com">
			Send an email
		</a>

		<!--dynamic functions (23:00)-->

		<!--hotspot links in images-->
		<img src="http://localhost/html5/imagemap.png" alt="imagemap example" width="600" height="125" usemap="#map"/>

		<!--See GIMP to download for free-->

		<!--imbed files like gif, png, jpeg, docs, etc.-->
		<object data="SmallBusinessPresentation.pdf" type="application/pdf" width="750" height ="400">
		</object>
		<param anem="autoplay" value="true">
		<param name="controller" value="true">

		<!--external resources in iframe-->
		<iframe width="560" height="315" src="http://youtube.com" allowfullscreen="">
		</iframe>

		<embed src="http:www.itma.vt.edu/tech/flash.swf"
			pluginspage="http://www.macromedia.com/shockwave/download/"
			type="application/x-shockwave-flash" width="300 height="120" loop="false"
			quality"=high>

			<!--works with video too-->
			<audio controls autoplay loop preload>
				<source src= "comingtotake.wav" type="audio/wav">
					Browser doesn't support the audio tag
			</audio>

		</embed>

		<!--sructure-->
		<header>
			<a href="address">
				<img id="id" alt="New logo"
				src="address"/>
			</a>
			<h1>
				Words
			</h1>
		</header>

		<nav id="horzNav">

			<p>
				<a href="google.com">
					Google
				</a>
				<a href="youtube.com">
					Youtube
				</a>
				<a href="yahoo.com">
					Yahoo
				</a>
			</p>
		</nav>

		<main id="content">

			<section>

				<h2>
					fun  fact
				</h2>

				<article>

					<h3>
						Fun tomato fact

					</h3>

					<aside>
						Hello
					</aside>

				</article>

				<article>
					<h3>
						Types of lists
					</h3>

					<ul id="uoListTypes">
						<li>
							Unordered
						</li>
						<li>
							Ordered
						</li>
						<li>
							Definition
						</li>
					</ul>
					<ol id="oList Types">
						<li>
							Harry Potter
							<ol id="oListIndent">
								<li>
									and the sorcerer's stone
								</li>
								<li>
									and the half blood prince
								</li>
							</ol>
						</li>
						<li>
							The very hungry caterpillar
						</li>
					</ol>

					<dl>
						<dt>
							<dfn>
								Definition
							</dfn>
						</dt>
							<dd>
								the act of definining
							</dd>
					</dl>
				</article>
			</section>

			<section>
				<article>
					<h3>
						Tables
					</h3>
					<table id="tableData">
						<caption>
							Baseball
						</caption>

						<thead>

							<tr>
								<td colspan="4">
									Best Baseball Players
								</tf>
							</tr>
						</thead>
						<tfoot>
							<tr>
								<td colspan"4">
									* Hall of Fame
								</td>
							</tr>
						</tfoot>

						<tbody>
							<tr>
								<td>
									Name
								</td>
								<td>
									Average
								</td>
								<td>
									RBIs
								</td>
								<td>
									HomeRuns
								<td>
							</tr>

					</table>
				</article>
			</section>


			<form method="GET" action="phpscript.php">

				Your Name: <input type="text" name="name" size="50" maxlength="50">
				<br>

				Your Password: <input type="password" name="name"><br>

				<input type="hidden" name="browser" id="browser">

				<input type="file" name="upload">

				<input type="image" alt="logo" src="address"

				<!--dropdown-->
				Favourite Number:
				<select name="favNum">
					<option value="PI">
						Pi (3.14)
					</option>
					<option value="EulersNumber">
						Euler's Number (2.718)
					</option>
				</select>
				
				Favourite Hero:
				<select name="favHero">
					<optgroup label="Marvel">
						<option value="spiderman">
							Spiderman
						</option>
						<option>
							Wolverine
						</option>
					</optgroup>
					<optgroup label="DC">
						<option value="flash">
							Flash
						</option>
						<option value="batman">
							Batman
						</option>
					</optgroup>

				Your History:<br>
				<textarea name="history" rows="20" cols="50">
					Just random words
				</textarea>

				<fieldset>

					<legend>
						Hobbies
					</legend>

					Prgoramming <input type="checkbox" name="cbprogramming" value="Programming">

					Running <input type="checkbox" name="cbrunning" value="Running">
				</fieldset>

				<fieldset>
					<legend>
						Top Skill
					</legend>

					<!--to make only one box cjecked at a time use same name-->
					<!--check by defautl using checked-->
					Running <input type="radio" name="skill" value="Running" checked>

					Programming <input type="radio" name="skill" value="Programming">
				</fieldset>

				<input type="submit" name="submit" value="Submit">

				<input type="reset" value="Reset">

			</form>

	</div>

	<div id="wrapper3">

		<p id="notify">
		</p>

		<input type="text" id="yourName" size="50">
		<button onClick="setName()">
			Store
		</button>
		<button onClick="getName()">
			Get
		</button>
		<button onClick="removeName()">
			Remove
		</button>

	</div>

</body>

</html>


**********************------PHP------**************************
****
<html>
	<body>
		<form action="phptut2.php" method="post">

			<table border="0">

				<tr>
				    <td>Name</td>
				    <td align="center"><input type="text" name="username" size="30" /></td>
				</tr>

				<tr>
				    <td>Address</td>
				    <td align="center"><input type="text" name="streetaddress" size="30" /></td>
				</tr>

				<tr>
				    <td>City</td>
				    <td align="center"><input type="text" name="cityaddress" size="30"  /></td>
				</tr>

				<tr>
				<td colspan="2" align="center"><input type="submit" value="Submit"/></td>
				</tr>

			</table>
		</form>

	</body>

</html>


<html>

	<head>
		<title>
			Information Gathered
		</title>
	</head>

	<body>

	<?php

		#prints information
		echo "<p> Data processed</>";

		#date and time
		date_default_timezone_set('UTC');

		/*Echos date
			h: 12h format
			H: 24h format
			i: minutes
			s: seconds
			u: Microseconds
			a: lowercase am or pm
			l: full text for the day
			F: full text for the month
			J: day of the month
			S: suffix for the day st, nd, rd, etc
			Y: 4 digit year
		*/

		echo date('h:i:s:u a, l F jS Y e');

		$usersName=$_POST['username'];
		$streetAddress=$_POST['streetaddress'];
		$cityAddress=$_POST['cityaddress'];

		#default value of null

		echo "</br>" . $usersName . "</br>";
		echo $streetAddress . "</br>";
		echo $cityAddress . "</br>";

		#here doc syntax...multiple lines...make sure there's no white space before the terminating EOD
		$str=<<<EOD
		The customer's name is $usersName and they live atddress in $cityAddress </br>
EOD;
		echo $str;

		define('PI',3.1415926);

		echo "The value of PI is " . PI . "</br>";

		#arithmetic
		echo "5+2=" . (5+2) . "</br>";
		echo "5-2=" . (5-2) . "</br>";
		echo "5*2=" . (5*2) . "</br>";
		#returns 2.5
		echo "5/2=" . (5/2) . "</br>";
		#returns 2
		echo "5/2=" . (integer)(5/2) . "</br>";
		echo "5%2=" . (5%2) . "</br>";

		$randNum=5;

		echo $randNum +=10 . "</br>";

		echo "++randNum = " .++$randNum . "</br>";
		echo "randNum++ = " .$randNum++ . "</br>";

		$refToNum=&$randNum;

		$randNum=100;

		#double quotes gives value, single quotes gives contained string
		echo '$refToNum = ' . $refToNum . "</br>";

		#=== for type and value,== for value only

		$numOfOranges=4;
		$numOfBananas=36;

		if(($numOfOranges>25)&&($numOfBananas>30)){
			echo '25% Discount' . "</br>";
		}
		else if(($numOfOranges>30)||($numOfBananas>35)){
			echo '15% Dicount' . "</br>";
		}
		else if (!(($numOfOranges<5))||($numOfBananas<5)){
			echo '5% Discount' . "</br>";
		}
		else {
			echo 'No Discount For You' . "</br>";
		}

		$Num1=15;
		$Num2=10;

		$biggestNum=(15>10)?15:10;

		echo '$biggestNum = ' . $biggestNum . "</br>";

		switch($usersName){
			case "Derek":
				echo "Hello Derek </br>";
				break;
			case "Sally":
				echo "Hello Sally </br>";
				break;
			default:
				echo "Hello Valued Customer </br>";
				break;
		}

		$num = 0;
		while($num<20){
			echo ++$num . ', ';
		}

		for ($num=1; $num<=20; $num++){
			echo $num;
			if ($num !=20){
				echo ", ";
			}
			else {
				break;
			}
		}

		$bestFriends = array('Joy', 'Willow', 'Ivy');

		echo 'My Wife' . $bestFriends[0] . "</br>";

		$bestFriends[4] = 'Steve';

		foreach($bestFriends as $friend){
			echo $friend . ', ';
		}

		$customer=array('Name'=>$usersName,'Street'=>$streetAddress,'City'=>$cityAddress);

		foreach ($customer as $key => $value){
			echo $key . ' : ' . $value . "</br>";
		}

		$bestFirends=$bestFriends+$customer;

		#=== compares type, value and order of arrays

		$customers = array(array('Derek', '123 Main', '15212'),
							array('Sally', '124 Main', '15212'),
							array('Bob','125 Main','15212'));

		for ($row=0; $rpw < 3; $row++){
			for ($col=0; $col<3; $col++){
				echo $customers[$row][$col] . ', ';
			}
			echo "</br>";
		}

		$randString="Random String";

		#print information with formatting: printf
		#echo vs. printf:
		echo "The randString is $randString </br>";
		printf("The randomString is %s</br>", $randString);

		$decimalNum=2.3456;

		printf("decimal num%.2f </br>", $decimalNum);
		/* Conversion codes
			b: integer to binary
			c: integer to character
			d: integer to decimal
			f: double to float
			o: integer to octal
			s: string to string
			x: integer to hexadecimal
		*/

		echo strtoupper($randString) . "</br>";
		echo strtolower($randString) . "</br>";
		echo ucfirst($randString) . "</br>";

		$arrayForString = explode(' ',$randString, 2);
		$stringtoArray= implode(' ',$arrayForString);

		$partOfString = substr("Random String", 0 6);

		echo $partOfString;

		$man="Man";
		$manhole="Manhole";

		#strign comparison: returns digit difference between first and second
		echo strcmp($man,$manhole);

		#ignores case
		echo strcasecmp($man,$manhole);

		#finds second in first
		echo "The String " . strstr($randString, "String");

		#finds position of second in first
		echo "The String " . strpos($randString, "String");

		#replace strings
		$newString= str_replace("String","Stuff",$randString);

		echo $randString;

		function addNumbers($n1,$n2){
			return $n1+$n2;
		}

		echo "3+4= " . addNumbers(3,4);

		







	?>




	</body>
</html>
****

<html>
	<head>
		<title>
		<?php echo "PHP Object Oriented Programming";?>
		</title>
	</head>
	<body>
		<?php

			class Animal implements Singable{
				protected $name;
				protected $favourite_food;
				protected $sound;
				protected $id;

				public static $number_of_animals=0;

				const PI="3.14159";

				function getName(){
					return $this->name;
				}

				function __construct(){
					$this->id=rand(100,1000000);

					echo $this->id . " has been assigned <br />";

					Animal::$number_of_animals++; 
				}

				public function __destruct(){
					echo $this->name . "has been destroyed <br />";
				}

				function __get($name){
					echo "Ask for " . $name . "<br />";
					return $this->$name;
				}

				function __set($name,$value){
					switch($name){
						case "name":
							$this->name=$value;
							break;
						case "favourite_food":
							$this->favourite_food=$value;
							break;
						case "sound":
							$this->sound=$value;
							break;
						default:
						echo $name . "Not Found";

					}

					echo "Set " . $name . " to " .$value . "<br >/";
				}

				function run(){
					echo $thi->name . " runs<br />";
				}		

				final function what_is_good(){
					echo "Running is good <br />";
				}		

				function __toString(){
					return $this->name . " says " . $this->sound . " give me some " . $this->favourite_food . "my id is " . $this->id . " total animals= " . Animal::$number_of_animals "<br /><br />";
				}
				function sing(){
					echo $this->name . " sings 'bow wow wow' <br />";
				}

				static function add_these($num1,$num2){
					return ($num1,+$num2) . "<br />";
				}
			}



			class Dog extends Animal implements Singable{
				function run(){
					echo $this->name . " runs like crazy<br />";
				}

				function sing(){
					echo $this->name . " sings 'Grrr grrr grrr grrr <br />";
				}
			}

			interface Singable{
				public function sing(){

				}
			}
			$animal_one = new Animal();
			$animal_one->name="Spot";
			$animal_one->favourite_food="Meat";
			$animal_one->sound="Ruff";

			echo $animal_one->name . " says " . $animal_one->sound . " give me some " . $animal_one->favourite_food . "my id is " . $animal_one->id . " total animals= " . Animal::$number_of_animals "<br /><br />";
			echo "Favourite Number " . Animal::PI . "<br />";

			$animal_two = new Dog();
			$animal_two->name="Grover";
			$animal_two->favourite_food="Mushrooms";
			$animal_two->sound="Grrr";

			echo $animal_two->name . " says " . $animal_two->sound . " give me some " . $animal_two->favourite_food . "my id is " . $animal_two->id . " total animals= " . Dog::$number_of_animals "<br /><br />";
			echo "Favourite Number " . Dog::PI . "<br />";

			$animal_one->run();
			$animal_two->run();

			$animal_one->what_is_good();
			$animal_two->what_is_good();

			$animal_one->sing();
			$animal_one->sing();

			function make_them_sing(Singable $singing_animal){
				$singing_animal->sing();
			}

			make_them_sing($animal_one);
			make_them_sing($animal_two);

			echo "<br />";

			function sing_animal(Animal $singing_animal){
				$singing_animal->sing();
			}

			sing_animal($animal_one);
			sing_animal($animal_two);

			echo "<rb />";

			echo "3+5= " . Animal::add_these(3,5);

			$is_it_an_animal = ($animal_two instanceof Animal) ? "True":"False";
			echo " It is " . $is_it_an_animal . ' that $animal _two is an Animal<br />';

			$animal_clone= clone $animal_one;

			

		?>
	</body>
</html>