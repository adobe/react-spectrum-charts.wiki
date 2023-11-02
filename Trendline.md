The `Trendline` component is used to add average lines, regression (trend) lines as well as moving average lines to a cartesean based plot like `Area`, `Bar` or `Line`. `Trendline` will add a single line of the provided variant to each series in the chart. Styling of the `Trendline` is inherited from the mark that it is attached to but it is possible to override these values with static values (for example: change the line type so all moving averages are dashed lines).

`Trendline`s do not get added to the legend. Only the parent marks get added to the legend.

## Examples

### Average line on a bar chart

```
<Chart data={data} >
    <Bar>
        <Trendline method="average" color="gray-500"  />
    </Bar>
</Chart>
```

### Rolling 7 day average on a line chart

```
<Chart data={data} >
    <Line>
        <Trendline method="movingAverage" rollingWindow={7} lineType="dashed" />
    </Line>
</Chart>
```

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
            <td>children</td>
            <td>ChartTooltip</td>
            <td>–</td>
            <td>Tooltip to be display when hovering over the trendline.</td>
        </tr>
        <tr>
            <td>color</td>
            <td>SpectrumColor | CssColor</td>
            <td>–</td>
            <td>The line color of the trendline. If undefined, will default to the color of the series that it represents.</td>
        </tr>
        <tr>
            <td>dimensionRange</td>
            <td>[number | null, number | null]</td>
            <td>[null, null]</td>
            <td>The dimension range that the statistical tranform should be calculated and drawn for. If the start or end values are null, then the dimension range will not be bounded.</td>
        </tr>
        <tr>
            <td>displayOnHover</td>
            <td>boolean</td>
            <td>false</td>
            <td>Whether the trendline should only be visible when hovering over the parent line.</td>
        </tr>
        <tr>
            <td>highlightRawPoint</td>
            <td>boolean</td>
            <td>false</td>
            <td>If there is a tooltip on this trendline, then this will highlight the raw point in addition to the hovered trendline point.</td>
        </tr>
        <tr>
            <td>lineType</td>
            <td>'solid' | 'dashed' | 'dotted' | 'dotDash' | 'shortDash' | 'longDash' | 'twoDash' | number[]</td>
            <td>'solid'</td>
            <td>The line type of the trend line.</td>
        </tr>
        <tr>
            <td>lineWidth</td>
            <td>'XS' | 'S' | 'M' | 'L' | 'XL' | number</td>
            <td>'M'</td>
            <td>The line width of the trend line.</td>
        </tr>
        <tr>
            <td>method</td>
            <td>'average' | 'exponential' | 'linear' | 'logarithmic' | `movingAverage-${number}` | `polynomial-${number}` | 'power' | 'quadratic';'</td>
            <td>'linear'</td>
            <td>The type of statistical transform that will be calculated.</td>
        </tr>
        <tr>
            <td>name</td>
            <td>string</td>
            <td>–</td>
            <td>Trendline name. Useful for if you need to traverse the chart object to find the trendline (ex. for testing).</td>
        </tr>
        <tr>
            <td>opacity</td>
            <td>number</td>
            <td>–</td>
            <td>If provided, sets the opacity of the trendlines.</td>
        </tr>
        <tr>
            <td>rollingWindow</td>
            <td>number</td>
            <td>7</td>
            <td>If the method is set to moving average, rollingWindow sets the width of the moving window used. So for a 7 day rolling average, pass in day grnularity data, set the method to 'movingAverage' and set the rollingWindow to 7.</td>
        </tr>
    </tbody>
</table>
