## RELEASE CANDIDATE

BigNumber is currently in rc. This means that the component, behavior, and API are all subject to change. To use, you will need to import from @adobe/react-spectrum-charts/rc. If your app is bundled with parcel, check out the [troubleshooting guide](https://github.com/adobe/react-spectrum-charts/wiki/Troubleshooting-Guide) for details on how to setup your package.json so it will accept this style of import.

```
import { Chart, ChartProps } from '@adobe/react-spectrum-charts';
import { BigNumber } from '@adobe/react-spectrum-charts/rc';
```

# Big Number

The `BigNumber` component is designed to display a large numeric value, often used in dashboards or reports to quickly showcase key metrics. It allows for formatting options, and data aggregation methods, and can display icons and sparklines for additional context.

## Data aggregation

The `BigNumber` component provides several aggregation methods, such as `sum`, `avg`, or `last`, to compute the metric value displayed. This is useful when you are passing in multiple data points for the same key and need to condense the information into a single, representative figure. 

A static point can also be added to the chart within the `BigNumber`. The position of the point will be based on the aggregation method.

## Formatting options

The number displayed in BigNumber can be formatted using d3-format specifiers. The component also supports icon integration and orientation customization, allowing for a tailored display of information.

## Examples

### Horizontal

```
<Chart data={data}>
    <BigNumber dataKey="x" orientation="horizontal" label="Visitors" />
</Chart>
```

![horizontal](https://github.com/user-attachments/assets/b7c812b0-f427-436e-af28-79f9b978e33a)

### Vertical

```
<Chart data={data}>
    <BigNumber dataKey="x" orientation="vertical" label="Visitors" />
</Chart>
```

![vertical](https://github.com/user-attachments/assets/990f9995-31b9-4e0c-9924-5a9173826a54)

### With Icon

```
<Chart data={data}>
    <BigNumber dataKey="x" orientation="horizontal" label="Visitors" icon={<User data-testid="icon-user" />}/>
</Chart>
```

![Horizontal Icon](https://github.com/user-attachments/assets/e12b4bc6-9d98-4a99-a32c-22db5f2f9fa2)

### Sparkline

```
<Chart data={data}>
        <BigNumber dataKey="x" orientation="horizontal" label="Visitors" icon={<User data-testid="icon-user">}>
            <Line dimension="x" metric="y" scaleType="linear" />
        </BigNumber>
</Chart>
```

![Sparkline](https://github.com/user-attachments/assets/ceab3fe8-1dea-4fc0-9e5e-8f90d00fac6f)

### Percent Format

```
<Chart data={data}>
        <BigNumber dataKey="x" orientation="horizontal" label="Capacity" numberType="percentage" />
</Chart>
```

![Percent](https://github.com/user-attachments/assets/f3610d22-0a8e-4fa1-bb41-0fe445253ba9)

### Currency Number Format

```
<Chart data={data}>
        <BigNumber dataKey="x" orientation="horizontal" label="Ad Spend" numberFormat="$,.2f" />
</Chart>
```

![Currency](https://github.com/user-attachments/assets/3817bbe3-a24d-4416-bbb1-da9380632f7a)


## Props

<table>
    <thead>
        <tr>
            <th>label</th>
            <th>string</th>
            <th>-</th>
            <th>A label to include within the `BigNumber` contents.</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>children</td>
            <td>Line[]</td>
            <td>–</td>
            <td>The line component to use as a sparkline within the Big Number. Line components within BigNumber will automatically include a static point. The point position is determined by the `method` prop.</td>
        </tr>
        <tr>
            <td>orientation</td>
            <td>('vertical' | 'horizontal')</td>
            <td>-</td>
            <td>Display the BigNumber contents in either a vertical or horizontal orientation.</td>
        </tr>
        <tr>
            <td>dataKey</td>
            <td>string</td>
            <td>-</td>
            <td>The key in the data used to aggregate the data and produce the number value.</td>
        </tr>
        <tr>
            <td>numberFormat</td>
            <td>string</td>
            <td>''</td>
            <td>The locale to use when formatting the number value. Locales are based on the </br>
Vega locale implementation: https://vega.github.io/vega/docs/api/locale/.
        </tr>
        <tr>
            <td>numberType</td>
            <td>('linear' | 'percentage')</td>
            <td>'linear'</td>
            <td>Determines whether the number value should be formatted as a percent or linear value.</td>
        </tr>
        <tr>
            <td>method</td>
            <td>('sum' | 'average' | 'last')</td>
            <td>'last'</td>
            <td>The aggregation method used to calculate the BigNumber value based on the value of the `dataKey` key in each datum.</td>
        </tr>
        <tr>
            <td>icon</td>
            <td>ReactElement<
	IconProps | IconPropsWithoutChildren,
	JSXElementConstructor<IconProps | IconPropsWithoutChildren>
></td>
            <td>-</td>
            <td>A `spectrum` icon component that will display within the `BigNumber` contents.</td>
        </tr>
   </tbody>
</table>
