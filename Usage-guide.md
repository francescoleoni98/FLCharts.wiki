# Usage guide

## Chart
```swift
let monthsData = [BarData(name: "jan", values: [33]), [...]]

let data = ChartData(title: "Consumptions",
                     barData: monthsData,
                     unitOfMeasure: "scm")

let chart = FLBarChart(data: data,
                       bar: CustomChartBar.self,
                       highlightView: CustomHighlightedView())
```

## Card

```swift
let card = FLCard(chart: chart,
                  style: .rounded)

card.showAverage = false
```

## Bar

To create a custom bar create a `class` that inherits from `ChartBar`.

```swift
public final class CustomChartBar: UIView, ChartBar {
    
    public var config: ChartConfig?

    public func configureViews() { 
        [...]
    }

    public func configureBar(for barHeight: CGFloat, barData: BarData) {
        [...]
    }
}
```

## Highlighted view

To create a custom highlighted view create a `class` that inherits from `HighlightedView`.

```swift
public final class CustomHighlightedView: UIView, HighlightedView {

    public var dataValue: String?
    
    private let dataValueLabel = UILabel()

    override init(frame: CGRect) {
        super.init(frame: frame)
        [configure views]
    }

    public func update(with value: String?) {
        [...]
    }
}
```

## Configurations

```swift
let barConfig = FLBarConfig(colors: [.red, .blue, .green],
                            radius: .capsule,
                            spacing: 10)
                            
let axesLabelConfig = FLAxisLabelConfig(color: .black,
                                        font: .preferredFont(forTextStyle: .body))

let config = ChartConfig(bar: barConfig,
                         axesLabels: axesLabelConfig)
                         
chart.config.dashedLines.color = .darkGray
```