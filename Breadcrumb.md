Breadcrumb Component
--------------------

The [Breadcrumb component](https://getbootstrap.com/docs/4.4/components/breadcrumb/) visualizes the current page in a navigational hierarchy.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Breadcrumb


Live Demo
---------

See the `Breadcrumb` component in action at https://blazorbootstrapdemo.z16.web.core.windows.net/breadcrumbs


Parameters
----------

|Name|Type|Description|
|---|---|---|
|Items|IEnumerable&lt;[ILink](ILink)&gt;|A collection of the items to show in the Breadcrumb component.|
|ItemTemplate|RenderFragment&lt;[ILink](ILink)&gt;|The template to use to display each link with. If not specified, a default template is used.|


Examples
--------

The simplest way of using the `Breadcrumb` component.

``` HTML
@using BlazorBootstrap.Components
@using System.Collections.Generic

@code {
    List<BreadcrumbItem> items = new List<BreadcrumbItem>() {
        new BreadcrumbItem() { Text = "Home", Link = "/", Description = "The home page of the site." },
        new BreadcrumbItem() { Text = "Section #1", Link = "/section-1", Description = "The first section." },
        new BreadcrumbItem() { Text = "This page", IsActive=true, Description = "Your current page" }
    };
}

<Breadcrumb Items="this.items" />
```

Customizing the items displayed using the `ItemTemplate` template parameter. We're using the same items as in the description above. For details on how to work with templated components, refer to the [Microsoft documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/components?#templated-components).

``` HTML
<Breadcrumb Items="this.items">
    <ItemTemplate>
        @if (!string.IsNullOrEmpty(context.Link))
        {
            <Button Color="NamedColor.Light" Shadow="ShadowSize.Regular" Link="@context.Link" IsLink="true">@context.Text</Button>
        }
        else
        {
            <Span title="@context.Description">@context.Text</Span>
        }
    </ItemTemplate>
</Breadcrumb>
```