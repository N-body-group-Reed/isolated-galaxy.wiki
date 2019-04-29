This page is a work-in-progress and is intended for _absolute beginners_.

Here it is attempted to synthesize the "Understanding Units" wiki on the N-bodyShop[1]
and M. Mapelli's N-body lectures website[2].

The importance of understanding code-units is great.  For example, if you 
change the code units parameter "dKpcUnit" in a ChaNGa parameter file 
there is the strong _possibility_ that you will not get any data.  This possibility
increases depending on how one is setting up their initial conditions.  If one uses
J. Herpich's excellent pyICs website[3] then it is advisable to NOT change the dKpcUnit value, 
because the Python code in pyICs assumes that one is using the default dKpcUnit in ChaNGa, and
this value is 1.

A synonym for code-unit is N-body unit?

Neither of those units are physical units with which most people reading  this
site are intimately familiar.

Putting aside the important -- and probably obvious to the practitioner -- question
of why code-units are necessary, Mapelli's first step is to start from the CGS value for
The Universal gravitational constant and set that number and units equal to three -- as far
as I can tell -- three unknowns in the following clever way.


G = Unit_length ^3 / (Unit_time ^2) (Unit_mass)

This equation makes sense, but it's difficult to understand its motivation and
where it is headed?

Equally understandable -- and unmotivated for the neophyte -- is that any of the unknowns on the right can be isolated
in terms of G.

The above equation, however, helps greatly to understand the following statement in The N-bodyShop Wiki on code-units
"Hence if you choose two out of the three possible dimensions, the third is always chosen for you."

Now, what does it mean to set G = 1? Equivalently, in what units is G equal to one? At first glance it seems
that there wouldn't be a unique answer to this question. We can avoid this question in a very interesting way by following
the N-bodyShop Wiki on code-units with the following quote

"The two dimensions that are specifiable in the parameter file [[for ChaNGa]] are mass in "dMSolUnit" and length in "dKpcUnit". "  Fantastic .  In the parameter file one defines Unit_mass and Unit_length.  Then it's clear -- from the equation above -- that one can calculate U_time whether G=1 (some units) or G = 6.67 x 10^(-8) cm^3/(g s^2).

Let's try to verify the N-bodyShop first example:
"A simple example is from the solar system: if the mass unit is 1 Solar mass ("dMSolUnit = 1") and the length unit is 1 AU ("dKpcUnit = 4.8481368e-09"), then the time unit is (1 year/ (2 pi)), since the Earth moves one radian in one time unit."

METHOD 1

Setting G =1 in Mapelli's eq. and U_L and U_M as well:

1 = 1^3/[((U_T)^2)(1)] --> U_T = 1 year (?).

METHOD 2

In MKS units, and in Mapelli's equation, set the physical mass of the Sun, the physical length of an AU, and calculate the time.  Result, roughly 10^7 seconds.

It seems that the two methods agree, but it's not yet clear what's going on with the 2 pi.

SECOND EXAMPLE

"Another example is convenient unit system for galactic dynamics: with a time unit of 1 gigayear and a length unit of 1 kiloparsec (dKpcUnit = 1), the mass unit is required to be 2.2222858e5 Solar Masses ("dMSolUnit = 2.2222858e5"). Conveniently, 1 kpc/gigayear = .9778 km/s."

In Mapelli's equation, set G equal to its value in MKS units.  Set U_length = 1 Kpc in meters. Set U_time =  1 Gyr in seconds.  Now calculate the U_mass in Kg.  Next divide the U_mass by the solar mass in Kg, and see what one obtains, i.e. a large number of solar masses corresponding to the N-bodyShop wiki. 

REFERENCES

[1] 
https://github.com/N-BodyShop/changa/wiki/Code-Units

[2]
http://web.pd.astro.it/mapelli/Nbody1.pdf -- pg. 32.

[3]
https://github.com/jakobherpich/pyICs/tree/master/pyICs