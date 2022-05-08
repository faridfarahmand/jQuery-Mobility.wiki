# What is jQuery 
If HTML and CSS provide structure and style in this analogy, JavaScript provides interactivity, allowing our stick figure to move. 
jQuery Mobile, on the other hand, provides a set of touch-friendly UI widgets to support animated page transitions. 

# What is the difference between JavaScript and jQuery? 
Let's talk about JavaScript first: 
**JavaScript** is a major scripting programming language that is used to make websites more responsive and interactive. It is one of the pivoted parts alongside HTML and CSS which are used to create web pages. If HTML & CSS decorates and designed the web pages so, Javascript makes the web pages dynamic(we can say it gives them life). JavaScript is a major client-side language. It’s not only confined to websites development but also used in many desktop and server programs ( Node.js is the best-known example) and Some databases, like MongoDB and CouchDB, also use JavaScript. Here is a simple example of how JavaScript works (you can run this code online using https://www.tutorialspoint.com/online_jquery_editor.php?


```
<!DOCTYPE html>
<html>
<body>
<p>A loop with a
		<mark>continue</mark> statement.
	</p>
	<p>loop will skip the iteration where k = 7.</p>
	<p id="maddy"></p>
	<script>
		var text = "";
		var k;
		for (k = 0; k < 10; k++) {
			if (k === 7) {
				continue;
			}
			text += "The number is " + k + "<br>";
		}
		document.getElementById("maddy").innerHTML = text;
	</script>
</body>
</html>
```

**jQuery** is a framework for javaScript which developed from JavaScript. It is the most popular JavaScript library invented by John Resign and was released in January 2006 at BarCamp NYC. It is a free, open-source library and It’s a fast, concise, and rich-featured JavaScript library and also has cross-browser compatibility. The purpose of jQuery is to make life easier for the masses so that they can easily develop websites and browser-based applications using javaScript. Here is a simple example of how jQuery works (you can run this code online using https://www.tutorialspoint.com/online_jquery_editor.php?

```
<!DOCTYPE html>
<html>
<head>
	<script 
             src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js">
	</script>
	<script>
		$(document).ready(function () {
			$("#hide").click(function () {
				$("h1").hide();
			});
			$("#show").click(function () {
				$("h1").show();
			});
		});
	</script>
</head>
<body>
	<h1>
		<mark>On clicking the "Hide_me" button, I will disappear. </mark>
	</h1>
	<button id="hide">Hide_me</button>
	<button id="show">Show_me</button>
</body>
</html>
```

**jQuery (or jQuery UI)** is a set of user interface components & features built on top of jQuery (i.e. it needs jQuery to work): buttons, dialog boxes, sliders, tabs, more advanced animations, drag/drop functionality. jQuery and jQueryUI are both designed to be added to your website if you want to add a particular feature, jQuery or jQueryUI might be able to help.

**jQuery Mobile**, on the other hand, is a full framework that is built on jQuery and jQuery UI foundation. It makes use of features of both jQuery and jQueryUI to provide both UI components and API features for building mobile-friendly sites. In addition, jQuery Mobile also offers various native features that are specially made for mobile devices. Here are three key advantages of jQuery Mobile: 
* jQuery Mobile is a framework for creating mobile web applications.
* jQuery Mobile works on all popular smartphones and tablets.
* jQuery Mobile uses HTML5 & CSS3 for laying out pages with minimal scripting.

Here is a simple example of how jQuery Mobile works (you can run this code online using https://www.tutorialspoint.com/online_jquery_editor.php? 

```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="http://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.css">
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="http://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.js"></script>


</head>
<body>

<div data-role="page" id="pageone">
  <div data-role="main" class="ui-content">
    <h2>Ordered List:</h2>
    <ol data-role="listview">
      <li><a href="#">List Item</a></li>
      <li><a href="#">List Item</a></li>
      <li><a href="#">List Item</a></li>
    </ol>
    <h2>Unordered List:</h2>
    <ul data-role="listview">
      <li><a href="#">List Item</a></li>
      <li><a href="#">List Item</a></li>
      <li><a href="#">List Item</a></li>
    </ul>
  </div>
</div> 

</body>
</html>
```

# Useful Tools 
There are a number of different tools that can be used to develop your first app. Here is a shortlist and their applications: 
* Draw.io can be used to mock up your application. 
* Chart.js is often used to plot a graph: https://www.w3schools.com/ai/ai_chartjs.asp 
* An online editor to check your jQuery code: https://www.tutorialspoint.com/online_jquery_editor.php 
* Code for different elements: https://demos.jquerymobile.com/1.4.5/selectmenu/#&ui-state=dialog 

# References 
Here are some references which have been used to develop the examples in this tutorial: 
* Learning about the basics of jQuery: https://learn.jquery.com/jquery-mobile/getting-started/
* Design your own theme in jQuery: https://themeroller.jquerymobile.com/ - here is a long list of available tools: https://careerfoundry.com/en/blog/ux-design/free-wireframing-tools/. 
* jQuery Interfaces: https://jqueryui.com/button/ 
* Learn about JavaScript structure: https://www.codecademy.com/learn/build-interactive-websites/modules/web-dev-interactive-websites/cheatsheet  

