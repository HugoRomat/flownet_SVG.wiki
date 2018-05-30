**flownet** is a JavaScript library for visualizing data using particles flow. With this library, you will be able to construct network visualisation with animated particles by matching data with the attribute of your network, ie the nodes, links and particles. This is the SVG version of flownet, it exist also a [webgl version.](https://github.com/HugoRomat/flownet_WEBGL)

## Resources

* [API](https://github.com/HugoRomat/flownet_SVG/blob/master/API.md)
* [Gallery](http://ilda.saclay.inria.fr/flownet/index.html)
* [Live example](http://ilda.saclay.inria.fr/flownet/usingFlownet.html)

## Basic principle of the SVG version

Flownet used [D3 library](https://github.com/d3/d3) to interact with DOM elements. A flownet graph is composed of three elements: the nodes, the links and the particles associated to each links. The **nodes** are simply represented by **SVGCircle** and the **link** are represented by a **SVGPath**.
Subtlety is about **particle flows**, particles are not individual entities but they are in fact represented by a single **SVGPath with a custom "stroke-dasharray"**. Individual entities are indeed more flexible and customisable but are very limited in term of utilisation du to the high number of particles and so the high number of transitions needed to animate them. The higher is the number of transitions the higher is the CPU usage. Using a custom SVGPath to group several particles helps to ensure that the performance is no longer affected by the number of particles but only by the number of links in the graph.

### Graph Example

### Particles creation

Particles can be created using different methods.
* First, either by combining **speed + frequency** properties, speed is in px/s and frequency is in Hz (1Hz = 1 paticle fired by second). Combination of both create segment in px (corresponding to space between two fired particles). Either by combining **speed + spacing** properties, segment talk before is now fixed and so independant form speed. For a better comprehension see the figure below.

* Then by adding a **pattern** property that place particles using a relative placement in the segment or by adding a **visual_pattern** property that create a custom group of particles that start at the begining of the segment. For a better comprehension see the figure below.

<img src="https://github.com/HugoRomat/flownet_SVG/blob/master/APIressources/computationalMethod/computeMethod.png" width="800" height="120">

### Animation

To animate particles flownet use a combination of **"stroke-dashoffset"** and **d3.transition()**. According to the given speed, a d3.transition() with a special computed duration is created. This transition is loop indefinitely and modify the stroke-dashoffset which as its name suggests adds a progressive shift over time that gives the impression of movement.
