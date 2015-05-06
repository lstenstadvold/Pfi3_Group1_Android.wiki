*How to map a wifi network to pin point location inside a building (using routers)*
[[http://stackoverflow.com/questions/524351/determining-your-location-using-only-wifi-signals]]

"Discarding the first 2 answers, where they need to use GPS and A-GPS in the first and a known WiFi network in the second, my answer is:

it sounds easy, but you need to do some homework first, a Survey.

you will need to measure up and create a oval shape (in a paper) with points and percentages of all wifi routers in the camp.
when, lets imagine that you compile 2 routers information, you are ready to go.
get the current wifi points and signal strengths from the user laptop/device and query the database using those values.
give the user their current location.
Example:

in the campus bar you measured that to be in that place you need to have around 55% strength of the signal provided from WiFi Router 1 and 25% of the WiFi Router 2.
To use all this in C#, you should start in this Code Project article to get the signal strengths. Then is just use those returned values with your data that you measured before when doing the first survey.

Hope it helps :) At least, that was what I would do in order to approach this problem."