# Physics

Space Moles need a game engine that can keep track of `N` number of moving objects in a 2D space. Objects behave like (rigid bodies)[https://en.wikipedia.org/wiki/Rigid_body_dynamics].

## Forces
A [force](https://en.wikipedia.org/wiki/Force) can have the following properties:

```
Force{
2DVec force - Direction and magnitude
TimeStamp start - When the force starts being applied
TimeStamp end
}
```

It might be feasible to define a force as a function of f(t) defined within a TimeSpan [start, end]. Requiring the function to be integrated over the time period. In that case force might be defined as follows:

```
Force {
2DVec force(int timeSinceStart) - Direction and magnitude
TimeStamp start - When the force starts being applied
TimeStamp end
}
```

## Objects

### Rigid bodies

Each object that is a rigid body behaves as expected under Newton's laws:

```
RigidBody {
applyForces([Force] forces) - Several forces can be qued.
getForces() -> [Force]
Double mass
2DVec Inertia
Bool embeded - A body can be embeded in another rigidbody.
}
```

### Massive bodies

There exist some object that are so massive that they project a gravitational field. These are typically moons and planets of the solar system. These will exort a gravitational pull on any object within a certain distance. These planets can be used for [gravity assist](https://en.wikipedia.org/wiki/Gravity_assist) resulting in increased acceleration.
Exactly what we need to know to model massive object is unclear.

* [Planet data](https://nssdc.gsfc.nasa.gov/planetary/factsheet/)
* [Ecliptic coordinate system](https://en.wikipedia.org/wiki/Ecliptic_coordinate_system)

```
MassiveBody {
Double mass
}
```

## Game Engine

The game engine keeps track of all rigid bodies and is the authority on their positions. Each position comes with uncertainty the only way
to know for sure where an object is by interacting with it.

The following rules apply between interactions of objects:
* Two objects can only interact if they are close enough.
* Interactions between close objects can still fail because their positions are uncertain.
* When close objects interact their positions become more certain.
* Some interactions require the objects to have matching velocity

This means that the only way to truly know the position of a body is by interacting with other bodies.

```
Position {
2DVec position
2DVec velocity
2DVec[2DVex] (covariance)[https://en.wikipedia.org/wiki/Covariance_matrix]
}
```

```
GameEngine {
getPosition(RigidBody body) -> Position
interact(RigidBody body, RigidBody body)
}
```