Alert Component
==============

The [Alert component](https://getbootstrap.com/docs/4.3/components/alerts/) is used to provide feedback messages, typically in response to user actions.

Inheritiance [ColoredBootstrapComponentBase](ColoredBootstrapComponentBase) -> Alert


Parameters
----------
The `Alert` component exposes the following public parameters.

|Name|Type|Description|
|----|----|-----------|
|IsDismissible|bool|Specifies whether the alert can be dismissed. If set to `true`, a close icon will be added to the alert's top-right corner.|
|FadeOnDismiss|bool|Specifies whether to fade the alert when dismissed. Has no affect on alerts that are not dismissible.|


Methods
-------

|||
|---|---|
|`public async Task DismissAsync()`|Dismisses the `Alert` component. Requires that the `IsDismissible` property is set to `true`. If not, the method will throw an `InvalidOperationException` exception.|


Examples
-------
Below are a few examples of how to use the `Alert` component.

### Basic Usage
A very simple way of using the `Alert` component.

``` HTML
@using BlazorBootstrap.Components

<Alert Color="NamedColor.Success">
    This is a simple alert that displays a success message.
</Alert>
```

The below sample produces the same output, but explicitly uses the `<ChildContent>` template parameter to specify the child content of the `Alert`.

``` HTML
<Alert Color="NamedColor.Success">
    <ChildContent>
        This is a simple alert that displays a success message.
    </ChildContent>
</Alert>
```


### Dismissible Alerts
Just with one property you can set the Alert component to be dismissible, and control the behaviour with another property.

``` HTML
<Alert Color="NamedColor.Success" IsDismissible="true" FadeOnDismiss="true">
    This is a simple alert that displays a success message.
</Alert>
```


### Custom Dismissal
An alert can also be dismissed from custom code, like from the click of a button. This requires that you capture the reference to the `Alert` component you want to dismiss, and use that reference to call the `DismissAsync()` method on the `Alert`.

``` HTML
@code { private Alert myAlert; }
<Alert Color="NamedColor.Success" IsDismissible="true" FadeOnDismiss="true" @ref="myAlert">
    This is a simple alert that displays a success message.
</Alert>

<Button OnClick="async () => await myAlert.DismissAsync()">Dismiss</Button>
```


### Headings and Links
This is a more advanced example of how to use headings and links with the `Alert` component. This sample also uses the [`AlertLink`](AlertLink) component.

``` HTML
<Alert Color="NamedColor.Info">
    <AlertHeading>Please Note!</AlertHeading>
    <ChildContent>
        This is the body of the alert with a few links.
        <ul>
            <li><AlertLink href="https://github.com/MikaBerglund/Blazor-Bootstrap" target="_blank">Blazor Bootstrap</AlertLink></li>
            <li><AlertLink href="https://github.com/MikaBerglund/Blazor-Bootstrap/wiki" target="_blank">Blazor Bootstrap Wiki</AlertLink></li>
        </ul>
    </ChildContent>
</Alert>
```

> Please note! If you use one of the template parameters, such as the `<AlertHeading>` in the sample above, then you must also explicitly use the `<ChildContent>` parameter to add the contents for the alert.