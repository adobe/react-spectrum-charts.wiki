# Guide For using Animations in Charts

### Usage
Animations have been implemented for **bar, line and area charts.**
These animations include animation from zero on initialization and rendering, as well as transitions outlining changes in the _data_ property that are similar enough to what the previous data was before, as well as opacity animations.

Animations are declared on a **chart-by-chart basis** with the **animations** prop. Animations are **enabled** by default.

![animations prop](https://github.com/adobe/react-spectrum-charts/assets/77422282/c2ba341b-729e-4a8d-ae72-bfb7721a75e8)

<br></br>

### Transitional Animations

In order for transitions between data to be animated, the two datasets **must** be fully equal in terms of their _dimension scale_ (this is usually the x-axis, but can be explicitly defined as a chart prop). If they aren't similar enough, animation happens from zero.

<br></br>

![Animation](https://github.com/adobe/react-spectrum-charts/assets/77422282/ab0124b6-1fcf-4577-ad6f-951291632fa5)

![DataTransition](https://github.com/adobe/react-spectrum-charts/assets/77422282/afb85d3d-2c9c-46c6-a7ed-815db4a3a262)

<br></br>

### Chart Opacity

**Opacity animations** are implemented by default. If hover properties are defined, initially hovering over a section of the graph will cause the others' opacity to fade out. Hovering over sections within the graph will not cause the animation to retrigger, but moving outside of the hover area and back in will reanimate opacity. This is also enabled for legend configurations with hover enabled. 

<br></br>

![LegendHover](https://github.com/adobe/react-spectrum-charts/assets/77422282/211c9de4-ad05-429b-96aa-abe2b26036e2)

![OpacityHover](https://github.com/adobe/react-spectrum-charts/assets/77422282/6b461621-c766-46a7-8a82-6fe4b2c734e0)

![TrendlineLegendAndHover](https://github.com/adobe/react-spectrum-charts/assets/77422282/0d3c9866-8aaa-463e-808e-7f5d2c9412bc)

### Limitations

Currently, the highlight and tooltip are disabled while transitional animations are finishing. There is a small limitation in that if you are already hovering over a point when the animation is completing, you must move to another point and then back for the highlighted data to appear. Here is an example: 

![DisabledTooltipAndHighlight](https://github.com/adobe/react-spectrum-charts/assets/77422282/9b80b304-54f0-4383-9f03-dc2621598676)


