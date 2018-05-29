**flownet** is a JavaScript library for visualizing data using particles flow. With this library, you will be able to construct network visualisation with animated particles by matching data with the attribute of your network, ie the nodes, links and particles. This is the SVG version of flownet, it exist also a [webgl version.](https://github.com/HugoRomat/flownet_WEBGL)

## Resources

* [API](https://github.com/HugoRomat/flownet_SVG/blob/master/API.md)
* [Gallery]()
* [Live example]()

## Basic principle of the SVG version

A flownet graph is composed of three elements: the nodes, the links and the particles associated to each links. The nodes are simply represented by SVGCircle and the link are represented by a SVGPath.
Subtlety is about particle flows, particles are not individual entities but they are in fact represented by a single SVGPath with a custom "stroke-dasharray". Individual entities are indeed more flexible and customisable but are very limited in term of utilisation du to the high number of particles and so the high number of transitions needed to animate them. The higher is the number of transitions the higher is the CPU usage. Using a custom SVGPath to group several particles helps to ensure that the performance is no longer affected by the number of particles but only by the number of links in the graph.

### Graph Example

### Animation
