## What is Particle Motion?

Particle motion is way to animate many different particles or points in space according to some rules. For example, if you were trying to model a fluid, you might break it down into particles which move together in the same way a fluid would (and you'd need to know fluid dynamics!). Particle models allow computers to model complex events like a disease spreading through a population (coronavirus! 😨 ) or even create a simple physics engine!

## Basic Setup

In order to set this up right, make sure to clone this repository onto your machine and create a canvas element. All graphics will be done here. Then, create a `refresh` function called every frame of the animation using `window.requestAnimationFrame(refresh)`. This should animate everything inside this function at 60 fps, meaning that your animations should be buttery-smooth (provided your computer is fast enough 🐇 ). Now initialize an array (this should be outside the `refresh` function.

Write:
```javascript
the_array_you_just_created = []
maximum_number_of_particles = some_number
CreateParticles(maximum_number_of_particles, the_array_you_just_created, ["property1", "property2", "etc"])
```

The properties at the end of the parameters are extra information that might be needed. For example, in the disease simulation, we might want to store a variable representing whether someone is infected or not.

## You got all that?

If you did, great! Move on to "Advanced Particle Motion" page. If not, don't worry! Check out the code from one of the examples and compare it to yours.