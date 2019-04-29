This page is a work-in-progress and is intended for _absolute beginners_.

Here it is attempted to synthesize the "Understanding Units" wiki on the N-bodyShop[1]
and M. Mapelli's N-body lectures website[2].

The importance of understanding code-units is great.  For example, if you 
change the code units parameter "dKpcUnit" in a ChaNGa parameter file 
there is the strong _possibility_ that you will not get any data.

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

"The two dimensions that are specifiable in the parameter file [[for ChaNGa]] are mass in "dMSolUnit" and length in "dKpcUnit". "  Fantastic .  In the parameter file one defines Unit_mass and Unit_length.  Then it's clear -- from the equation above -- that one can calculate U_time whether G=1 (some units) or G = 6.67 x 10^(-8) cm^3/(g s^3).


As an aside, similarly _scales_ for mass, length, and time in an N-body simulation could be defined from Unit_mass, Unit_length, and Unit_time




 


REFERENCES

[1] 
https://github.com/N-BodyShop/changa/wiki/Code-Units

[2]
http://web.pd.astro.it/mapelli/Nbody1.pdf -- pg. 32.