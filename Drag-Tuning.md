# Tuning for Drag Racing

## Ratios

### Gear Ratios

One of the most crucial parts of a tune are the gear ratios. First, you need to understand how they work. 

I will be simplifying it here:

* Higher # = more torque / acceleration
* Lower # = higher top speed

You want to start off with 1:5 usually, and gradually decrease. There are different methods for doing so.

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

**The biggest take away from gear ratios is knowing what the values mean, and remembering to keep tinkering with them. You'll eventually get there!**

### Differential Ratios

~~I won't go super in depth here, most of the time you will be fine with chucking acceleration on five, and deceleration to its default value or zero.~~

Update: as of 1/8/22, 0 acceleration seems to be the best for most cars. 

## Air Induction

### Turbo

> Twin

### Air Intake

> Cold Air Intake

### Intake Manifold

> Race

## Performance

Max out everything, make sure your drivetrain is AWD.

## Tire Grip

Tire grip is pretty controversial, some people believe higher is better, others use the least possible.

Personally I try to go as low as possible as to where I can use it without TCS and still control the car somewhat (not run into walls). It really depends on your tune, some cars are just fine with using TCS and low grip, and others seem to do well with high grip. Experiment. 

## Suspension

Not much here except:

If your car is bouncing back and forth or jittering, turn up front and rear damping.

I personally like to keep my drag cars low for a lower center of gravity, but as long as you aren't a monster truck or squatted you should be fine.

Camber is odd, some people have reported that some positive (2+) camber in the front gives them better times, and others just run slight negative, or no camber at all. Just don't max it out please for the love of god it looks horrendous.  

Adjust the offset and make sure your wheels aren't sticking out because if they are I hate you.

## Springs

Springs haven't conclusively proven to do anything, but one approach is stiffer front springs than the rear for launching. For ex: 18000 front, 8000 rear; 19000 front, 9000 rear. I can't 100% say that this helps, but some people have said it does. Test it out.

## Upgrades and Visuals

Cosmetic things like body panels and kits DO add weight to the car. As of 1/8/22, diffusers and splitters do not add any aero advantages, but that may change in the future. If you are going for the fastest possible, keep it minimal. Something that may be worth it is doing bumper deletes, as they reduce the weight of the car.

# Conclusion

That's pretty much it. Thanks for reading and please star the repository if this helped you. Open an issue if you'd like to contribute or DM me at marshall#4949.
