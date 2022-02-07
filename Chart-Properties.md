# FLCharts Properties

| Property         | Functionality    |
| :--------------- | :--------------- |
| **`shouldScroll: Bool`** | Whether the chart should scroll. The chart will start scrolling once there is bar outside of the right bound. |
| **`showAverageLine: Bool`** | Whether to show the average line. |
| **`config: FLChartConfig`** | The configuration of the chart. |
| **`highlightingDelegate: ChartHighlightingDelegate`** | The highlight view delegate that observes different states of the view. |
| **`updateChart(data:)`** | Updates the values of the chart with new data. |
| **`cartesianPlane.yAxisPosition: YPosition`** | The position of the y axis. |
| **`cartesianPlane.showTicks: Bool`** | Whether to show the axes ticks. |
| **`cartesianPlane.showDashedLines: Bool`** | Whether to show the dash lines. |
| **`cartesianPlane.showAverageLine: Bool`** | Whether to show the average line. |
| **`cartesianPlane. showUnitsOfMeasure: Bool`** | Whether to show the axes unit of measure. |

## Bar Chart
| Property         | Functionality    |
| :--------------- | :--------------- |
| **`bar: ChartBar.Type`** | Defines the view of the bar. The builtin bars are: `FLPlainChartBar` and `FLMultipleValuesChartBar`. |
| **`highlightView: HighlightedView?`** | The highlight view to show when long tapping a bar. The builtin view is: `BarHighlightedView`. |
| **`config: FLBarConfig`** | The configuration of the bar. |

## Line Chart
| Property         | Functionality    |
| :--------------- | :--------------- |
| **`config: FLLineConfig`** | The configuration of the line. |

## Scatter
| Property         | Functionality    |
| :--------------- | :--------------- |
| **`dotDiameter: CGFloat`** | The diameter of a single dot. If multiple dots overlap, the diameter increases accordingly. |

## FLChartData
| Property         | Functionality    |
| :--------------- | :--------------- |
| **`xAxisUnitOfMeasure: String?`** | The unit of measure to apply to the x axis values. |
| **`yAxisUnitOfMeasure: String`** | The unit of measure to apply to the y axis values. |
| **`xAxisFormatter: Formatter?`** | The formatter to use for the x axis values. |
| **`yAxisFormatter: Formatter?`** | The formatter to use for the y axis values. |

## FLChartConfig
| Property         | Functionality    |
| :--------------- | :--------------- |
| **`granularityX: Int`** | The granularity of the X axis. |
| **`granularityY: CGFloat`** | The granularity of the Y axis. |
| **`tick: FLTickConfig`** | The configuration of the axes ticks. |
| **`axesLabels: FLAxesLabelConfig`** | The configuration of the axes labels. |
| **`axesLines: FLAxesLineConfig`** | The configuration of the axes lines. |
| **`dashedLines: FLDashedLineConfig`** | The configuration of the value dashed lines. |
| **`averageView: FLAverageViewConfig`** | The configuration of the average view. |
| **`axesLineWidth: CGFloat`** | The width of the axes lines and ticks. Overridable by configs. |
| **`axesColor: UIColor`** | The color of the axes lines and ticks. Overridable by configs. |