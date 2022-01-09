# Tuning for Drifting

## Ratios

I will be pasting some of what I wrote in [[Drag Tuning|Drag-Tuning]], but most of this is new!

### Gear Ratios

Simply:

* Higher # = more torque / acceleration
* Lower # = higher top speed

To visualize, let's talk about gears in general. You have two gears. One has five teeth, and the other has 25. If the driver / input gear (where the power is being input) is the 25 tooth gear, and our 5 tooth gear is the driven gear (the gear being moved by the input gear), then our ratio is 1:5. For every one rotation of the input gear, we have five rotations on the output / driven gear. This is how torque is produced and is why you should start with 1:5 (for acceleration). 

<img src="http://intranet.stmgss.edu.hk/STUDENT/SUBJECTS/Design_Tech/html/gear%20ratio.gif" width="309" height="265">

(example of a 1:5 ratio ^)

Now on the opposite end, if our driver gear has five teeth and our driven gear has 25 teeth, then it would take five revolutions of the driver gear to rotate the driven gear once. This makes our ratio 5:1. 

![image](https://user-images.githubusercontent.com/70358442/147189368-17b9e0a4-cda2-4f56-9bc2-7f706b1c433a.png)

Here is an example of gear ratios in game (courtesy of GarlicBreadBeans#3334), let's apply what we know.

Think of the gears as the wheels being turned.

The reason an exponential curve will give fast acceleration with decreased top speed is because there are far more torque ratios / higher numbers than there are speed ratios. 

In the middle, we have a balance, where it cascades down pretty evenly. This in theory would give about equal acceleration and top speed.

Lastly, we have another exponential curve but opposite. This will give us a high top speed, but it will take much longer to accelerate to that top speed. It's not generally recommended to go lower than 1 on a ratio but it can be done.

### Okay, thats cool, but how can I apply this to drifting?

It is recommended to put the first one or two gears higher (torque ratio). The reasoning for this is you want a lot of power without having to run through all your gears. Basically, more power in less time. If you're taking too long to produce the needed torque to clear a corner, you're not going to be able to drift effectively. Other than that, gears don't matter nearly as much for drifting. Most people just follow a diagonal pattern downwards with the ratios (like the diagonal line in the screenshot but lower values).

**The biggest take away from gear ratios is knowing what the values mean, and remembering to keep tinkering with them. You'll eventually get there!**

### Differential Ratios

For drifting, you can usually keep differential ratios default. Note for the acceleration ratio: too high will cause stability issues, and too low will lack pickup. 

## Air Induction & Performance

This is where it starts getting subjective. I will start with my approach.

### My approach

What I have found best works for me is upgrading most of the parts to their highest options and some to the middle option. I've occasionally kept some parts stock, but experiment if you are unsure. I'll give a rundown of each part quickly, and how you would adjust your tune with them. 

A turbocharger is going to add significant horsepower in the form of boost. The way turbochargers work is they apply boost after a certain RPM, allowing the car to accelerate even further.

Your air intake is responsible for supplying fresh air to your intake manifold. TLDR: Cold air intakes can help a little with speed.

The intake manifold takes the air from your intake source and supplies it to the engine. Better intake manifold = more air supplied = more fuel burned = car go faster.

The flywheel is what provides power from your engine to your transmission. Better flywheel = power delivered more efficiently and more smoothly. In turn, this can make your car feel too fast or too light.

Camshafts put the rocker arms into motion, which open the piston valves.  To simplify: better camshaft = more hp / power.

Differentials. Limited slip is a design that distributes more power to a wheel than the other depending on which has more traction. This makes it much safer and easier to handle, and will increase traction and control in the event of losing traction / spinning out. Most sports cars come with limited slip and for good reason. Since the power is distributed smartly, it isn't wasted, and offers slight performance boosts sometimes. Open differentials on the other hand, sends more power to the wheel with the least resistance, which can make it much more difficult to control during traction loss. Limited slip is recommended here.

Drivetrain should ALWAYS be RWD, enough said.

I like to keep my brakes stock or street so I can use spacebar as a light handbrake, but it's really preference.

An upgraded clutch will shift smoother between gears. This can also increase performance by lessening the time it takes to shift.

According to the game, an upgraded transmission makes your gears longer, which is a little odd considering you can set your own ratios. I believe it raises your max RPM right now, I'm not sure and will ask for clarification.

## Tire Grip

So let me continue:

### My approach

Again, as I said before, upgrade most of the parts for higher performance. Next, what I do is select a grip around 0.6-0.8 usually. I personally drift without TCS as I find it too stiff with my approach. The purpose of having high performance and medium / low-ish grip is so that your car can easily break that traction with its power.

### Other approaches

Some people use very low grip (0.2-0.4) and turn TCS on. 

## Suspension

If your car is bouncing back and forth or jittering, turn up front and rear damping. Higher damping is generally recommended for drifting, so you have as little bounce / play as possible.

I personally like to keep my cars low for a lower center of gravity, but as long as you aren't a monster truck or squatted you should be fine.

Camber should be slightly negative or default. YOU DO NOT HAVE TO CLAP OUT YOUR CAR'S CAMBER. I see this so much with new players. Anywhere from 0-6 is fine. Unless you're going for a flashy 326POWER look, please use appropriate camber and keep in mind that most professional drifters don't run much camber!

Adjust the offset and make sure your wheels aren't sticking out because if they are I hate you. As a general rule of thumb I don't let the top of my wheel stick out farther than the fender does, and let the bottom portion stick out some. Good fitment looks amazing, so try to get as snug into the wheel well as possible.

## Springs

[This](https://youtu.be/hGZRairqHNI) video by Engineering Explained gives a breakdown of soft vs stiff springs, and what applications they should be used for.

Most people run default or near default springs for drifting, but as evident in this video, somewhat stiff springs may be beneficial. 

## Upgrades and Visuals

Cosmetic things like body panels and kits DO add weight to the car. As of 1/8/22, diffusers and splitters do not add any aero advantages, but that may change in the future. Bumper / panel deletes do reduce weight and may change the center of gravity of the car. Visuals shouldn't matter too much for drifting, but keep this all in mind!

# Conclusion

That's pretty much it. Thanks for reading and please star the repository if this helped you. Open an issue if you'd like to contribute or DM me at marshall#4949.
