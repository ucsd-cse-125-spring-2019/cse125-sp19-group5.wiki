# Creating Particle Emitters
Particles can be created on the **server** by creating a new `ParticleEmitter` instance:
```c++
auto myParticles = new ParticleSystem();
```
This will make a new particle system that everyone can see on the client.

![2019-05-25_13-46-49](https://user-images.githubusercontent.com/19870477/58374479-a9a7a600-7ef3-11e9-9677-1ce4fc2c0aad.gif)

# Particle Properties
The properties of the particle emitter can be changed with the following setters:

| Name  | Description |
| ------------- | ------------- |
| `setCreationSpeed(unsigned int)`  | How many particles to create  |
| `setInitialPos(vec3)`  | Where the origin of the particle emitter is  |
| `setInitialPosVariance(vec3)` | Maximum variation to add to position of new particles |
| `setInitialVel(vec3)` | Initial velocity vector for a particle |
| `setInitialVelVariance(vec3)` | Maximum variation to add to initial velocity vector |
| `setInitialLife(float)` | How long the particle lives in seconds |
| `setInitialLifeVariance(float)` | Maximum variation of particle life time in seconds |
| `setGravity(float)` | How much vertical acceleration - use negative to go down |
| `setAirDensity(float)` | Density of the air |
| `setDragCoeff(float)` | Drag coefficient for particles |
| `setParticleRadius(float)` | How big each particle is |
| `setTexture(string)` | The image for each particle - by default a white square |
| `setLifeTime(float)` | How long the particle emitter itself exists in seconds after its creation |

Changes to the particle emitter will automatically be synchronized with clients so they see the changes immediately. For example, with this code:
```c++
auto ps = new ParticleEmitter();
ps->setGravity(-15.0f);
ps->setCreationSpeed(500);
ps->setInitialVel(vec3(0, 10, 0));
ps->setTexture("Textures/gary.png");
```
we get the following particle system:

![2019-05-25_13-53-01](https://user-images.githubusercontent.com/19870477/58374520-731e5b00-7ef4-11e9-9b2a-ce97c3b0a490.gif)

# Deleting Particle Emitters
You can either delete your `ParticleEmitter` pointer or use `ParticleEmitter::setLifeTime(float seconds)` to set how long into the future the emitter should delete itself. Deleting `ParticleEmitter`s will automatically delete the particles on the client.