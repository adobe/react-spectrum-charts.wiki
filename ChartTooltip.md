The `ChartTooltip` component is used to setup hover tooltips for data on the chart. `ChartTooltip` must be used as a child of another component such as `Bar`, `Area`, `Line` or `Trendline`.

Tooltips should only use plain html without any interactive elements. It's not possible to click on any elements of a tooltip. If you need interactive elements like buttons, those should be added to the `ChartPopover`.

## Examples

```
<Chart data={data} >
    <Bar>
        <ChartTooltip>
            {datum => <div>Average: {datum.average}<div>}
        </ChartTooltip>
    </Bar>
</Chart>
```

### Tooltip disabled for some data
```
const data = [
  /* Tooltip _will not_ be shown when disableTooltip is truthy */
  { value: 10, disableTooltip: true },
  { value: 20, disableTooltip: 'a string' },
  /* Tooltip _will_ be shown when disableTooltip is not truthy */
  { value: 30, disableTooltip: false },
  { value: 40  },
];

<Chart data={data} >
    <Bar>
        <ChartTooltip excludeDataKey="disableTooltip">
            {datum => <div>Value: {datum.value}<div>}
        </ChartTooltip>
    </Bar>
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
      <td>children*</td>
      <td>(datum: Datum) => ReactElement</td>
      <td>–</td>
      <td>Sets what is displayed by the tooltip. Supplies the datum for the value(s) that is currently hovered and expects a ReactElement to be returned.</td>
    </tr>
    <tr>
      <td>excludeDataKey</td>
      <td>string</td>
      <td>–</td>
      <td>When present, points in the chart data where the value for `excludeDataKey` is truthy will not be interactable and will not display a tooltip.</td>
    </tr>
  </tbody>
</table>
