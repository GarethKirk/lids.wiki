<!-- wp:paragraph -->
<p>Have you ever needed a way of aggrigating map data, or points on a mat using latitude and longitude?  This mechanism solves the problem of having to define a grid matrix database and still lets you aggregate it up.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This is a mechanism to store Locations in a calculable textual format , that does not need a pre-defined grid table reference.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Traditionally one woudl create a grid and number them so everyone knows what the address is. This is a different way, but oh so useful, as it these are aggrigable IDS. What that means is The ID length itself, workds much like a numebers decimal place.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The key concept to this unque method, is that you are not storing a location number (i.e. not an looked up address), but the path to a location at different levels. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Let me use an analogy, back in the day, before mobiles, if a visitor from onother city is coming to your house and you are giving directions to your house. You would not give your post code or address but you would derect thenm from a commonly known identifiable point of location. You would first go through your refernces of what you thought would be commonly known objects, or centers within the city.  "Do you know the church on the corner with the big clock, or where the statue is with the two geraffs, or obviously the trainstation they may be arriving in". From that known point you begin to describe the direcition they must take.  </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This approach is similar, lets say we use a quadrant (2x2) box, this is the quickest and gives reasonable granularity, if you needed a shortder address you can use a 6x6 grid, and number them a-z0-9 giving you 36 blocks. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In this example I will use the  (2x2) quadrant approach, and will label them a,b,c,d from left to right, top to bottom. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Lets Say, my GPS tells me I am where the red dot is which is 55.01 latitude and -3.02 lonitude, I will devide the world into quadrants, using Latitude and Longitude, with a cross section at 0,0. This is always the starting point. The common referent we all know, the Arival point at it were. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Then from there we decide, which quadrant am I in, but my points latitude is greator or equal to 0, and my point longitude is less than and equal to 0. if so I am a, else check b, c and d using a similar method. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This will giv us the first lettter... in this case letter <strong>a</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":236,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.litterlogger.org/wp-content/uploads/quadrant-1.jpg" alt="" class="wp-image-236"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Next wo go to the next level, and redraw a new imaginary cross section, halving the quadrant each time, now within the quadrant of a, we move the cross section from 0,0 to up and left (lalf the width) which is (45 lat, -90 lng)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>We do this, for as many times as you want... but now deviding the width by 2 each time and decide in which direction do move. In this example I see I am top, right, so the next letter is <strong>b</strong>. I then devide the width, and point the pointer. check, devide, move; check, device, move.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Repeating this I get the next letter <strong>d</strong>, as the point is in the lower right quadrant, and again lower right, so d again.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":237,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.litterlogger.org/wp-content/uploads/quadrantexample_4layers.jpg" alt="" class="wp-image-237"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>So the resulting word, at lenght 4, is <strong>abdd</strong>. </p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2><strong>Why is this powerful</strong>?</h2>
<!-- /wp:heading -->

<!-- wp:list {"ordered":true} -->
<ol><li>This is easily calulated</li><li>No reference to customised proprietry database</li><li>This is aggregable, so you just need to choose your word length in the database to get a grouped number of points. </li><li>This is done by 1 measure, that can be easily index and thus super fast.</li><li>The lenght of the word is up to you,  and thus it can be to the 50th letter (or more) , which would be a quadrant width of  roughly 35.5342422154  nanomenter, at the equator. On a 2x2 grid, 30 letters is more than engough, on a 6x6 grid, 6 letters is about right. However you can decide how big your qudrants will be. </li></ol>
<!-- /wp:list -->

<!-- wp:heading -->
<h2><strong>Limitation</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Guesssing relative points in a neighbouring cell, in another quadrant(i.e. outside your path) is not possible at all times: </strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The deviding mechansim (which allows for grouping), for example near the 0,0 markers, allows neighbouring markesr to have completely different words, </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Soltion</strong> 1: ofourse you can calulate easily what the neighbor cells are at the level you want, quickly and easily.  Which means you still dont have to go back to a paid database or service.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":238,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.litterlogger.org/wp-content/uploads/quadrantexample_4layersCompare.png" alt="Word Compare" class="wp-image-238"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Starting witht the first letter a  or b, creates a significantly different word. it could mean that cells, at equator, or greenwich meridian line could be relativly close or meters apart  but have completely different words. i.e. two points such as  (0.1 lat ,0.1 lng ) and (0.1 lat, -0.1 lng) could be adddd... and bcccc,...  so althought they are physically close to each other, the could be "worlds" apart in word terms.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Future Devleopment</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Please go to github, to find out more about what more you can do with LIDS and help us make an open source mechanism to calculate every address anywhere.</p>
<!-- /wp:paragraph -->