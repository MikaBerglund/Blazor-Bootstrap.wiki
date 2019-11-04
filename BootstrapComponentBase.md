BootstrapComponentBase Class
============================

The `BootstrapComponentBase` class is the base class for all Bootstrap components in **Blazor Bootstrap**.

Inheritance: [ComponentBase](https://docs.microsoft.com/en-gb/dotnet/api/microsoft.aspnetcore.components.componentbase) -> BootstrapComponentBase


Parameters
----------
This class exposes the following public parameter properties.

|Name|Type|Description|
|----|----|-----------|
|Attributes|[IDictionary<string, object>](https://docs.microsoft.com/en-gb/dotnet/api/system.collections.generic.idictionary-2)|A dictionary that will contain all attributes not matched by named attributes defined on this component or any component derivided from this component.|
|BackgroundColor|[NamedColor?](NamedColor)|The background color for the component.|
|BorderColor|[NamedColor?](NamedColor)|The border color for the component.|
|TextColor|[NamedColor?](NamedColor)|The text color for the component.|
|Margin|[Spacing?](Spacing)|The margin on all sides of the component.|
|MarginTop|[Spacing?](Spacing)|The top margin of the component.|
|MarginRight|[Spacing?](Spacing)|The right margin of the component.|
|MarginBottom|[Spacing?](Spacing)|The bottom margin of the component.|
|MarginLeft|[Spacing?](Spacing)|The left margin of the component.|
|MarginX|[Spacing?](Spacing)|The left and right margin of the component.|
|MarginY|[Spacing?](Spacing)|The top and bottom margin of the component.|
|Padding|[Spacing?](Spacing)|The padding on all sides of the component.|
|PaddingTop|[Spacing?](Spacing)|The top padding of the component.|
|PaddingRight|[Spacing?](Spacing)|The right padding of the component.|
|PaddingBottom|[Spacing?](Spacing)|The bottom padding of the component.|
|PaddingLeft|[Spacing?](Spacing)|The left padding of the component.|
|PaddingX|[Spacing?](Spacing)|The left and right padding of the component.|
|PaddingY|[Spacing?](Spacing)|The top and bottom padding of the component.|
|Shadow|[ShadowSize?](Shadows)|Different shadow sizes for the component.|
|IsStretchedLinkContainer|bool|Specifies whether the component is a container for stretched links. If this component contains a [`Link`](Link) child component with the `IsStretched` property set to `true`, then this entire container is clickable, and not just the child link.|


Template Parameters
-------------------
This class exposes the following template parameters.

|Name|Type|Description|
|----|----|-----------|
|ChildContent|[RenderFragment](https://docs.microsoft.com/en-gb/dotnet/api/microsoft.aspnetcore.components.renderfragment)|Enables child content for the component.|
