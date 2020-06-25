# Lids are Location Ids
<!-- wp:paragraph -->
<p>This is a mechanism to store Locations in a calculable textual format , that does not need a server to reference.</p>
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
<p>Lets Say, my GPS tells me I am where the red dot is, I will devide the world into quadrants using Latitude and Longitude, with a cross section at 0,0. This is always the starting point. The common referent we all know, the Arival point at it were. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Then we decide, which quadrant am I in, but checking if I am above 0 latidute, and left or right of 0 Longitude. </p>
<!-- /wp:paragraph -->