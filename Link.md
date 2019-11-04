Link Component
==============

The Link component encapsulates the `<a>` element, and adds utilities for links that Bootstrap provides.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Alert


Parameters
----------
The `Link` component exposes the following public parameters.

|Name|Type|Description|
|----|----|-----------|
|IsStretched|bool|Specifies whether the link is a stretched link. A stretched link will make its containing block element clickable instead of just the link. To specify the containing block, set the `.position-relative` class on the element you want to be the link container.|


Examples
--------

A simple way of using the `Link` component. Any attribute that you define on the component, such as `href` and `target` below, will be added to the resulting `<a>` element.

``` HTML
@using BlazorBootstrap.Components

<Link href="https://github.com/MikaBerglund/Blazor-Bootstrap/wiki" target="_blank">
    Blazor Bootstrap Wiki
</Link>
```

Creating a stretched link in an Alert component, and defining that only one of the paragraphs in the alert are clickable. The use of the [`AlertLink`](AlertLink) component is just to provide matching link coloring inside of alerts.

``` HTML
<Alert Color="NamedColor.Info" AlertHeading="An alert with a streched link.">
    <Paragraph>
        This is the first paragraph, which is not clickable by the stretched link contained in the next paragraph.
    </Paragraph>
    <Paragraph IsStretchedLinkContainer="true">
        This paragraph contains a stretched link. Since the paragraph also is defined as the container for stretched links, the entire text in this paragraph is clickable, and not just <AlertLink IsStretched="true">this link</AlertLink>.
    </Paragraph>
</Alert>
```
