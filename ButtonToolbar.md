ButtonToolbar Component
=======================

The [ButtonToolbar component](https://getbootstrap.com/docs/4.3/components/button-group/#button-toolbar) combines sets of [`ButtonGroup`](ButtonGroup) components together into a toolbar.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Button


Examples
--------

``` HTML
@using BlazorBootstrap.Components

<ButtonToolbar>
    <ButtonGroup MarginRight="Spacing.Two">
        <Button Color="NamedColor.Success">Button #1</Button>
        <Button Color="NamedColor.Danger">Button #2</Button>
        <Button Color="NamedColor.Info">Button #3</Button>
    </ButtonGroup>
    <ButtonGroup MarginRight="Spacing.Two">
        <Button Color="NamedColor.Success">Button #4</Button>
        <Button Color="NamedColor.Danger">Button #5</Button>
    </ButtonGroup>
    <ButtonGroup MarginRight="Spacing.Two">
        <Button Color="NamedColor.Success">Button #6</Button>
    </ButtonGroup>
</ButtonToolbar>
```
