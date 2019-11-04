ButtonGroup Component
=====================

The [ButtonGroup component](https://getbootstrap.com/docs/4.3/components/button-group/) is used to group buttons together. Buttons in the same group are joined together.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Button


Examples
--------

``` HTML
@using BlazorBootstrap.Components

<ButtonGroup>
    <Button Color="NamedColor.Success">Button #1</Button>
    <Button Color="NamedColor.Danger">Button #2</Button>
    <Button Color="NamedColor.Info">Button #3</Button>
</ButtonGroup>
```