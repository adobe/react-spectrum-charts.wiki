The `Donut` component is used to display donut charts. There are two variants of a donut chart, `stacked` and `boolean`.

## Data aggregation

Unlike many other chart types, `Donut` only draws a single mark (arc) for a given series. This means that if you pass in multiple data points for the same series, donut will aggregate them together, summing their metric values.

### Stacked variant

A `stacked` donut will sum the metric value by series.

```
const data = [
	{ browser: 'Chrome', visitors: 50, operatingSystem: 'Windows' },
	{ browser: 'Chrome', visitors: 34, operatingSystem: 'Mac' },
	{ browser: 'Chrome', visitors: 23, operatingSystem: 'Linux' },
	{ browser: 'Firefox', visitors: 32, operatingSystem: 'Windows' },
	{ browser: 'Firefox', visitors: 38, operatingSystem: 'Mac' },
	{ browser: 'Firefox', visitors: 15, operatingSystem: 'Linux' },
	{ browser: 'Safari', visitors: 0, operatingSystem: 'Windows' },
	{ browser: 'Safari', visitors: 4, operatingSystem: 'Mac' },
	{ browser: 'Safari', visitors: 17, operatingSystem: 'Linux' },
];

return (<Chart data={data}>
    <Donut color="operatingSystem" metric="visitors">
        <Metric title="Visitons" format="shortNumber">
    </Donut>
    <Legend title="Operating system" />
</Chart>)
```

For this example, the series being plotted is `operatingSystem` and there are multiple data points for each `operatingSystem`. Chart will aggregate the data, summing `visitors` by `operatingSystem`

Result:

```
data = [
	{ visitors: 82, operatingSystem: 'Windows' },
	{ visitors: 72, operatingSystem: 'Mac' },
	{ visitors: 55, operatingSystem: 'Linux' },
];
```

### Boolean variant

A `boolean` donut will sum all data points by metric value. Scale mappings like `color` and `opacity` don't have any effect since `Boolean` charts only support one series.

```
const data = [
	{ operatingSystem: 'Mac', annualGrowth: 0.2 },
	{ operatingSystem: 'Windows', annualGrowth: 0.11 },
	{ operatingSystem: 'Linux', annualGrowth: 0.3 },
];

return (<Chart data={data}>
    <Donut variant="boolean" metric="annualGrowth">
        <Metric title="Annual Growth" format="percentage">
    </Donut>
</Chart>)
```

For this example, all data points with `annualGrowth` defined will be summed together.

Result:

```
data = [{annualGrowth: 0.61}];
```

## Donut legend

The legend for a `Donut` can be displayed the traditional way, positioned next to the chart (`left`, `right`, `top`, or `bottom`). `Donut` also supports positioning the legend directly on the chart. For this, use `position="direct"` on the `Legend`. For other chart type, `direct` will be ignored and the legend will be positioned to the `right` instead.

![donutlegend](https://github.com/adobe/react-spectrum-charts/assets/29240999/185acb27-f47d-4e47-bbda-31fd383ebf80)

## Examples

### Donut

```
<Chart data={data}>
    <Donut color="operatingSystem" metric="visitors">
        <Metric title="Visitons" format="shortNumber">
    </Donut>
    <Legend title="Operating system" />
</Chart>
```

![donut](https://github.com/adobe/react-spectrum-charts/assets/29240999/18a88077-29a3-4cab-b87c-cb26e160f254)


### Boolean donut

```
<Chart data=[{'completionRate': 0.68}]>
    <Donut variant="boolean" booleanFill="positive" metric="completionRate">
        <Metric title="Completion rate" format="percentage">
    </Donut>
</Chart>
<Chart data=[{'bounceRate': 0.83}]>
    <Donut variant="boolean" booleanFill="negative" metric="bounceRate">
        <Metric title="Bounce rate" format="percentage">
    </Donut>
</Chart>
```

![booleandonut](https://github.com/adobe/react-spectrum-charts/assets/29240999/6ce4b41e-e55e-45bf-a9eb-0e1df66c9021)

### Direct labels

```
<Chart data={data}>
    <Donut series="operatingSystem" metric="visitors">
        <Metric title="Visitons" format="shortNumber">
    </Donut>
    <Legend position="direct" />
</Chart>
```

![donutdirectlabels](https://github.com/adobe/react-spectrum-charts/assets/29240999/903ba2a0-c193-4461-82e2-10bc7ee6066f)

## Props

<table>
    <thead>
        <tr>
            <th>name</th>
            <th>type</th>
            <th>default</th>
            <th>description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>booleanFill</td>
            <td>neutral | positive | negative</td>
            <td>neutral</td>
            <td>Sets the color of a boolean donut. 'neutral' uses the first color in the color scale, 'positive' uses green and 'negative' uses red.<br/>NOTE: this prop is ignored for variants other than 'boolean'.</td>
        </tr>
        <tr>
            <td>children</td>
            <td>ChartTooltip | ChartPopover | Metric*</td>
            <td>–</td>
            <td>Metric is required.</td>
        </tr>
        <tr>
            <td>color</td>
            <td>string</td>
            <td>'series'</td>
            <td>The key in the data that defines what color that arc of the donut will be. This is not a color value itself but rather the key in the data that will map to the colors scale.
            <br/>
            For example: A donut chart that has a different color for each operating system, `color` would be set to the name of the key in the data that defines which operating system it is (color="operatingSystem").</td>
        </tr>
        <tr>
            <td>maxSeries</td>
            <td>number</td>
            <td>5</td>
            <td>Maximum number of series in the donut. Everything beyond `maxSeries` will be aggregated together, plotted as gray and labeled as "Other". "Other" will always be plotted at the end of the donut.</td>
        </tr>
        <tr>
            <td>name</td>
            <td>string</td>
            <td>–</td>
            <td>Donut name. Useful for if you need to traverse the chart object to find this donut.</td>
        </tr>
        <tr>
            <td>opacity</td>
            <td>number (0-1)</td>
            <td>1</td>
            <td>Sets donut opacity. There are other properties that may modify the opacity on interaction. For example, if a tooltip exists, the opacity of the other arcs will go to 0.5 on hover.</td>
        </tr>
        <tr>
            <td>metric</td>
            <td>string</td>
            <td>'value'</td>
            <td>The key in the data that is used for the length of the arc.</td>
        </tr>
        <tr>
            <td>variant</td>
            <td>'stacked' | 'boolean'</td>
            <td>'stacked'</td>
            <td>The default is a 'stacked' donut. This will create a single ring where all data is aggregated by series and then sorted descending by metric value.<br/>A 'boolean' donut aggregates all data together and then plots the compliment (1-total) on top of the total.</td>
        </tr>
   </tbody>
</table>
