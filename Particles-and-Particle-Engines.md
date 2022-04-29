## Creation of Particle System
How to create a Particle Engine is quite simple, the syntax goes as follows:

```
ParticleSystem* n2dAddParticleSystem(const std::string& assetName, Vec2Int size, const std::string& systemName, 
        int32 maxParticles, float particleRadius, unsigned char layer);
```

So to create a simple system:
```
// Create a particle system which uses the Asset Manager asset "particle" (Refer to CHEATSHEET for Asset Manager help)
// which has a size of 16x16 and we will call the system (for later reference) "jetfire". We will 
// only allow 6 particles at max and have a particle collision size of 4 and we'll draw the particles on 
// the 2nd Draw Layer

ParticleSystem* myPSystem = n2dAddParticleSystem("particle", Vec2Int(16, 16), "jetfire", 6, 4, 2);
```

## Creation of Particles

As of now there are only two ways to emit particles: simply create at position with a velocity or create at position with a burst angle range (ex: 80, 100 would burst mostly upwards with a 20 degree deviation).

The syntax for these are:
```particleSystem->BurstParticles(...)```
```n2dBurstParticles(...)```

One thing to note is the argument passed in: customFilter. This argument means that the particles will NOT collide with anything unless told to using contactFiltering which is only half implemented at this moment.

_This will be updated as the Particle Systems mature._

