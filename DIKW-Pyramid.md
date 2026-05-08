From the spec:

Provide a scenario in which your system can operate. Consider what layers the system contributes to (I mean shouldn't this be all of them? Whatever

# Diagram of DIKW pyramid



# Sections
### Data

I'm guessing that this where we put the type of data we're going to be collecting / using. - I agree Jack

### Information

It looks like this is how we validate the data.

Jack
----
Kalman filter output lives here! We have taken the raw IMU numbers and turned them into "the wheel is currently at 45 degrees and rotating clockwise at 12 degrees per second".

### Knowledge

How can we apply the data / information to the system design / operation.

Jack 
----
This would be where the unity integration lives! Actually using the information to do something useful (like selection of video, or waves, or other such things)

### Wisdom

Why are we doing it the way we are? what sort of metadata can we get out of this?

Jack
----
 Museum staff looking at usage patterns to understand which stories visitors engage with most, how long sessions last, peak usage times, and using that to make resourcing or curatorial decisions about the exhibit. 
