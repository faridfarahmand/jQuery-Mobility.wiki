# What is jQuery 
If HTML and CSS provide structure and style in this analogy, JavaScript provides interactivity, allowing our stick figure to move. 
jQuery Mobile, on the other hand, provides a set of touch-friendly UI widgets to support animated page transitions. 

# What is the difference between JavaScript and jQuery? 
Let's talk about JavaScript first: 
**JavaScript** is a major scripting programming language that is used to make websites more responsive and interactive. It is one of the pivoted parts alongside HTML and CSS which are used to create web pages. If HTML & CSS decorates and designed the web pages so, Javascript makes the web pages dynamic(we can say it gives them life). JavaScript is a major client-side language. It’s not only confined to websites development but also used in many desktop and server programs ( Node.js is the best-known example) and Some databases, like MongoDB and CouchDB, also use JavaScript.
`<!DOCTYPE html>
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
`

# Useful Tools 
There are a number of different tools that can be used to develop your first app. Here is a shortlist and their applications: 
* Draw.io can be used to mock up your application. 
* Chart.js is often used to plot a graph: https://www.w3schools.com/ai/ai_chartjs.asp 
* An online editor to check your jQuery code: https://www.tutorialspoint.com/online_jquery_editor.php 

# References 
Here are some references which have been used to develop the examples in this tutorial: 
* Learning about the basics of jQuery: https://learn.jquery.com/jquery-mobile/getting-started/
* Design your own theme in jQuery: https://themeroller.jquerymobile.com/ - here is a long list of available tools: https://careerfoundry.com/en/blog/ux-design/free-wireframing-tools/. 
* jQuery Interfaces: https://jqueryui.com/button/ 
* Learn about JavaScript structure: https://www.codecademy.com/learn/build-interactive-websites/modules/web-dev-interactive-websites/cheatsheet  

