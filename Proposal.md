# Background

PhysBox is a newtonian physics sandbox with which users can create objects which will interact with each other based on gravity and/or electromagnetism, and derived forces such as friction. These will be approximations, but the project will aim to emulate real-life behavior and motion patterns based on the basic equations of physics. 

![PhysBox](https://github.com/SymmetricInDesign/PhysBox/blob/main/wireframe.png "PhysBox")

# Functionality
* Users will be able to create and delete objects with specific properties (mass, charge, friction coefficients, etc.).
* Users will be able to activate and deactivate various forces which will manipulate objects based on their properties.
* There will be an initial state when loading the simulation which will allow users to quickly demo the best functionality of the project without having to build their own simulation first.
* Bonus - Users can manipulate the timescale
* Bonus - Various different tabs with different types of simulations. I will be starting with an earth ground simulation, but this can be expanded to simulate movement on the moon and other bodies or interstellar space, or to simulate galactic-scale interactions with basic versions of black holes, etc.

# Development Timeline
* **Monday** - Finish project setup, get familiar with paper.js and/or vanilla canvas. Put HTML/CSS skeleton in place.
* **Tuesday** - Implement basic functionality. Be able to create simple objects and assign their properties. Implement earth gravity force and resulting motion. Add gravity toggle. Add momentum and inelastic collisions.
* **Wednesday** - Implement electromagnetic force and (if time allows) friction. Make sure distance scales are working properly. Be able to turn off gravity to isolate this force.
* **Thursday** - Finalize interface styling. make things look good. Write documentation and on-page instructions. Finish up core functionality.
* **Friday** - Final deployment

* **BONUS** - Add timescale support
* **BONUS** - Add elasticity property to facilitate more realistic collisions.
* **BONUS** - Add different simulation settings and/or types. Moon vs. Earth, interstellar space, etc. 
* **BONUS** - Add full electric and magnetic field support, possibly implement full electric currents to generate magnetic fields.

# Technologies
* paper.js - Used to render, manipulate, and remove objects on the html canvas. Can be used to draw vector graphics if needed
* Canvas API
* Webpack and Babel - packaging for distribution
* npm - package and dependency management