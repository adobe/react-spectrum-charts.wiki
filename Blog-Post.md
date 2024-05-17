# Build Powerful and Compelling Charts in your React App with Ease

We are excited to introduce React Spectrum Charts, an intuitive charting library that empowers you to build impactful data visualizations.

[[/images/penguins.png|Scatter plot of penguin beak dimensions by species and body mass]]

## Key Features

- Intuitive: Developer experience comes first in the API design. The declarative API removes the need to understand advanced data visualization concepts. The code reads just like you would explain the chart to someone else.

- Configurable: The component-based building blocks enable you to build the chart that solves your use case. The modular design makes it easy to compose complex visualizations with simple, easy to understand code.

- Stunning: [Adobe's Spectrum design system](https://spectrum.adobe.com/) leverages data visualization research, user testing, and best practices to create charts that are equal parts form and function.

- International: Support for 30+ date/number locales so that your users can view their data in the format that they would expect.

## Motivation

Data visualizations are a versatile tool that empower us to digest data in a way that nothing else can. Well-executed data visualizations can enhance the experience and engagement of your app by helping your users connect with the data and draw actionable insights. Unfortunately, implementing an effective visualization in web development is far from trivial.

The most prolific charting library in web is [D3.js](https://d3js.org/) created by Mike Bostock. It is an incredibly powerful library but, it is also low-level. Working with D3.js is involved and requires you to have some understanding of the grammar of graphics. D3.js is also unopinionated and open ended so implementing an effective chart requires you to understand charting best practices.

There are many higher-level libraries (most of which are powered by D3.js) that abstract out some of the complexities mentioned above. Some of the popular ones are [Chart.js](https://www.chartjs.org/), [Highcharts](https://www.highcharts.com/), [Recharts](https://recharts.org/) and [Vega](https://vega.github.io/vega/). These are great libraries that simplify the chart building process.

For Adobe Analytics, we found Vega to be a good balance of abstraction and control. However, developing a production-ready visualization typically required 1000+ lines of code. These visualizations were also not portable and still required the developer to understand the grammar of graphics and visualization best practices. No one on the team wanted to touch the visualization code after it was released.

To solve these challenges, we built React Spectrum Charts.

## Why use React Spectrum Charts

### Declarative API

The primary focus of React Spectrum Charts is a clean and simple, declarative API. Complex visualization concepts and terms have been abstracted out.

The API reads like how you would explain the chart to someone. For example, let’s say that you would like a Bar Chart that plots the number of users (`users` in your data) by operating system (`operatingSystem` in your data). The code for this in React Spectrum Charts would be as follows:

```
<Chart data={data}>
    <Bar dimension="users" metric="operatingSystem" />
</Chart>
```

[[/images/basicBar.png|Simple bar chart that plots users by operating system]]

This is a great start but let's say you would also like x and y axes on the chart. Simply add a couple and axis components:

```
<Chart data={data}>
    <Axis position="left" title="Users" />
    <Axis position="bottom" title="Operating System" />
    <Bar dimension="users" metric="operatingSystem" />
</Chart>
```

[[/images/fancyBar.png|Bar chart that plots users by operating system with axes]]

### Abstract what you don't care about, control what you do

In the above example, there was no need to setup scales, calculate bandwidths or position text. All of that is handled by the library so that you don't have to. This does not mean that you have lost all control or that the library can only handle simple visualizations. Adobe Product Analytics uses React Spectrum Charts for all of its visualizations, many of which are highly advanced (check out the examples section of [our storybook](https://opensource.adobe.com/react-spectrum-charts/?path=/docs/rsc-chart-examples--docs)).

We think through every aspect of the API thoroughly to give you just the right amount of control you need while not requiring you to configure things you shouldn't have to worry about.

### Charting best practices at the foundation

A well-executed data visualization looks deceptively simple. Decades of research across the data visualization community have gone into figuring out the most effective ways to tell stories with data using visualizations. React Spectrum Charts is built on the foundation of this research and best practices thanks to the Spectrum design system. This means you can use the library with confidence that you are delivering an optimal data visualization experience to your users.

## What is available

We started out by building the most common chart types and fundamental chart building blocks. Some examples are:

### Chart Types

- Area
- Bar
- Donut (Pie)
- Line
- Scatter

### Supplementary Components

- Annotation
- Axis
- Legend
- Popover
- Title
- Tooltip
- Trendline

For the full list of supported components, check out [our documentation](https://github.com/adobe/react-spectrum-charts/wiki)!

This is just the starting point, and we are regularly adding more components and features.

## Try it out!

React Spectrum Charts is open source and ready for you to use! You can use our [codesandbox template](https://codesandbox.io/p/sandbox/ts-react-spectrum-charts-dgrd62) to try out the library now. Check out [our documentation](https://github.com/adobe/react-spectrum-charts/wiki) and [our storybook](https://opensource.adobe.com/react-spectrum-charts) to learn more.

We are excited to see what you build with React Spectrum Charts!

## References

1. React Spectrum Charts Github – https://github.com/adobe/react-spectrum-charts
2. React Spectrum Charts Documentation – https://github.com/adobe/react-spectrum-charts/wiki
3. React Spectrum Charts Storybook – https://opensource.adobe.com/react-spectrum-charts
4. React Spectrum Charts Codesandbox Template – https://codesandbox.io/p/sandbox/ts-react-spectrum-charts-dgrd62
5. Spectrum Design Website - https://spectrum.adobe.com/
