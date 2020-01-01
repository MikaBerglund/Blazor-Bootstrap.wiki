Button Component
----------------

The [Button component](https://getbootstrap.com/docs/4.4/components/buttons/) in Bootstrap is probably one of the most vertsatile component, since it is used for so many things, from forms and dialogs to custom navigation etc.

See also [`ButtonGroup`](ButtonGroup) and [`ButtonToolbar`](ButtonToolbar) for variations on grouping `Button` components.

Inheritiance [ColoredBootstrapComponentBase](ColoredBootstrapComponentBase) -> Button


Parameters
----------

|Name|Type|Description|
|----|----|-----------|
|IsActive|bool|Specifies if the button is active. An active button is visually slightly different from in inactive button. An inactive button must *not* be confused with a disabled button.|
|IsBlockLevel|bool|Specifies if the button is a block-level button.|
|IsDisabled|bool|Specifies if the button is disabled.|
|IsOutline|bool|Specifies if the button is just outlined and not filled with the configured color.|
|IsSubmit|bool|Specifies if the button is a submit button. A submit button is the default button on a form.|
|Size|[ButtonSize?](ButtonSize)|Specifies the size of the button. The default size is `ButtonSize.Normal`.|


Events
------

|Name|Description|
|----|-----------|
|Clicked|Fires when the button is clicked.|


Examples
--------

### Basic Usage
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

### Handling Clicks
Handling click events in a button.

``` HTML
@code {
    int count = 0;

    private void OnCountClick(MouseEventArgs args)
    {
        count++;
    }
}
<Button Color="NamedColor.Dark" IsOutline="true" Clicked="this.OnCountClick">
    Count:
    <Badge Color="NamedColor.Primary">@count</Badge>
</Button>

```
