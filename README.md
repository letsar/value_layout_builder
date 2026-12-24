# value_layout_builder

![A render object sends a value through the constraints to a builder][banner]

[![Pub version](https://img.shields.io/pub/v/value_layout_builder?color=2A9D8F)][pub] [![Likes](https://img.shields.io/pub/likes/value_layout_builder?color=2A9D8F)][pub] [![Downloads](https://img.shields.io/pub/dm/value_layout_builder?color=2A9D8F)][pub] [![Sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-E76F51)][sponsor]

**A `LayoutBuilder` that also receives a value computed during layout.** It is a building block for package authors and for anyone who writes render objects.

`LayoutBuilder` gives you the constraints of the parent. With this package, your own render object can send any value along with them: a scroll percentage, a number of hidden children, a progress...

It powers [flutter_sticky_header](https://pub.dev/packages/flutter_sticky_header), where a header knows how much of it is hidden, and [overflow_view](https://pub.dev/packages/overflow_view), where the indicator knows how many children are left.

## Installation

```shell
flutter pub add value_layout_builder
```

## Pick the right widget

| Widget | Constraints to send | Use it in |
| --- | --- | --- |
| `ValueLayoutBuilder<T>` | `BoxValueConstraints<T>` | A `RenderBox` |
| `SliverValueLayoutBuilder<T>` | `SliverValueConstraints<T>` | A `RenderSliver` |

## How to use it

In this example, a box tells its child how much of the available width it takes.

**1. Send the value.** In `performLayout`, wrap the constraints of the child with your value:

```dart
class RenderWidthRatio extends RenderProxyBox {
  @override
  void performLayout() {
    final ratio = constraints.maxWidth / 1000;
    child!.layout(
      BoxValueConstraints<double>(value: ratio, constraints: constraints),
      parentUsesSize: true,
    );
    size = child!.size;
  }
}
```

**2. Expose a builder.** Hide the `ValueLayoutBuilder` in your widget, so that its users only see a builder:

```dart
class WidthRatio extends SingleChildRenderObjectWidget {
  WidthRatio({
    super.key,
    required Widget Function(BuildContext context, double ratio) builder,
  }) : super(
          child: ValueLayoutBuilder<double>(
            builder: (context, constraints) =>
                builder(context, constraints.value),
          ),
        );

  @override
  RenderWidthRatio createRenderObject(BuildContext context) =>
      RenderWidthRatio();
}
```

**3. Use it.** The builder is called during layout, each time the value or the constraints change:

```dart
WidthRatio(
  builder: (context, ratio) => Text('${(ratio * 100).round()}%'),
)
```

A `ValueLayoutBuilder` only works below a render object that sends it a `BoxValueConstraints` of the same type.

See the [API reference][api] and the [example app][example] for more.

## Support this package

I'm [Romain](https://github.com/letsar), and I maintain this package in my free time. If it saves time for you or your company, you can [sponsor me on GitHub][sponsor] or [buy me a coffee][coffee]. It gives me more time to answer issues, review pull requests and keep up with new Flutter versions.

You may also like my other packages: [flutter_slidable](https://pub.dev/packages/flutter_slidable) (swipe actions for list items), [flutter_staggered_grid_view](https://pub.dev/packages/flutter_staggered_grid_view) (masonry, quilted and other grids), [flutter_sticky_header](https://pub.dev/packages/flutter_sticky_header) (sticky headers for slivers), [gap](https://pub.dev/packages/gap) (space between widgets), [overflow_view](https://pub.dev/packages/overflow_view) (show what fits, count the rest).

## Contributing

Found a bug or missing a feature? [Open an issue][issues]. [Pull requests][pulls] are welcome too. The [changelog][changelog] lists what is new in each version.

<!-- Links -->
[banner]: https://raw.githubusercontent.com/letsar/value_layout_builder/assets/banner.png
[pub]: https://pub.dev/packages/value_layout_builder
[api]: https://pub.dev/documentation/value_layout_builder/latest/
[example]: https://github.com/letsar/value_layout_builder/tree/master/example
[changelog]: https://github.com/letsar/value_layout_builder/blob/master/CHANGELOG.md
[issues]: https://github.com/letsar/value_layout_builder/issues
[pulls]: https://github.com/letsar/value_layout_builder/pulls
[sponsor]: https://github.com/sponsors/letsar
[coffee]: https://www.buymeacoffee.com/romainrastel
