Button Component
----------------

The [Button component](https://getbootstrap.com/docs/4.3/components/buttons/) in Bootstrap is probably one of the most vertsatile component, since it is used for so many things, from forms and dialogs to custom navigation etc.

See also [`ButtonGroup`](ButtonGroup) and [`ButtonToolbar`](ButtonToolbar) for variations on grouping `Button` components.

Inheritiance [ColoredBootstrapComponentBase](ColoredBootstrapComponentBase) -> Button


Parameters
----------

|Name|Type|Description|
|----|----|-----------|
|IsActive|bool|Specifies if the button is active. An active button is visually slightly different from in inactive button. An inactive button must *not* be confused with a disabled button.|
|IsBlockLevel|bool|Specifies if the button is a block-level button.|
|IsDisabled|bool|Specifies if the button is disabled.|
|IsLink|bool|Specifies if the button is visually displayed as a link instead of a button.|
|IsOutline|bool|Specifies if the button is just outlined and not filled with the configured color.|
|IsSubmit|bool|Specifies if the button is a submit button. A submit button is the default button on a form.|
|Link|string|Makes the button into a link (`<a>` element) and specifies the given link as the `href` attribute value.|
|Size|[ButtonSize?](ButtonSize)|Specifies the size of the button. The default size is `ButtonSize.Normal`.|


Events
------

|Name|Argument Type|Description|
|----|-------------|-----------|
|OnClick|MouseEventArgs|Fires when the button is clicked.|


Examples
--------

Basic usage examples of different kinds of buttons.

``` HTML
@using BlazorBootstrap.Components

<Button Color="NamedColor.Primary">Primary</Button>
<Button Color="NamedColor.Secondary">Secondary</Button>
<Button Color="NamedColor.Success">Success</Button>
<Button Color="NamedColor.Danger">Danger</Button>
<Button Color="NamedColor.Warning">Warning</Button>
<Button Color="NamedColor.Info">Info</Button>
<Button Color="NamedColor.Light">Light</Button>
<Button Color="NamedColor.Dark">Dark</Button>
<Button IsLink="true" Link="http://github.com">Link</Button>
```

Handling click events in a button.

``` HTML
@code {
    int count = 0;

    private void OnCountClick(MouseEventArgs args)
    {
        count++;
    }
}
<Button Color="NamedColor.Dark" IsOutline="true" @onclick="this.OnCountClick">Count: <Badge Color="NamedColor.Primary">@count</Badge></Button>
```
