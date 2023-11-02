The `ChartPopover` component defines the popover that will appear when the user selects a mark on the chart. `ChartPopover` must be used as a child of `Area`, `Bar`, `Line`, or `AxisAnnotation`. You should only have one popover defined per Chart visualization.

You can add interactive elements like buttons to the popover.

The `ChartPopover` uses the react-spectrum [Dialog](https://react-spectrum.adobe.com/react-spectrum/Dialog.html). Follow the react-spectrum [documentation](https://react-spectrum.adobe.com/react-spectrum/Dialog.html#content) to properly setup your dialog content.

```
<Chart data={data} >
    <Bar>
        <ChartPopover>
            {(datum, close) => (
                <Content>
                    <Text>Average: {datum.average}</Text>
                    <ActionButton onPress={close}>Close</ActionButton>
                </Content>
            )}
        </ChartPopover>
    </Bar>
</Chart>
```

### Props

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
      <td>(datum: Datum, close: () => void) => ReactElement</td>
      <td>–</td>
      <td>Sets what is displayed by the popover. Supplies the datum for the value(s) that is currently selected and a close event handler. Function should return a ReactElement which will be the content of the popover.</td>
    </tr>
    <tr>
      <td>width</td>
      <td>number</td>
      <td>250</td>
      <td>Sets the width of the popover in pixels.</td>
    </tr>
  </tbody>
</table>


