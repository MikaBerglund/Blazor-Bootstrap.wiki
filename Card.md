Card Component
--------------

The [Card component](https://getbootstrap.com/docs/4.4/components/card/) is a flexible container with lots of variants.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Card


Parameters
----------

|Name|Type|Description|
|---|---|---|
|BodyTemplate|RenderFragment|Allows you to customize the body of the Card. The body contains the `Title`, `Subtitle`, `Text` and `Links`.|
|Footer|string|Specifies a footer for the Card.|
|FooterTemplate|RenderFragment&lt;string&gt;|Allows you to customize the rendering of the footer. Consider also using the [`CardFooter`](CardFooter) component when customizing the footer.|
|Header|string|The header of the Card.|
|HeaderTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the header is rendered. The context of the template is a string contining the value specified in `Header`.|
|ImagePosition|[CardImagePosition](CardImagePosition)|Specifies how the image is positioned in the card.|
|ImageUrl|string|The URL, either absolute or relative, to the image to show in the Card. The image is automatically scaled to fit into the card.|
|ImageTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the image is rendered. The context of the template is a string containing the URL specified in `ImageUrl`. Also consider using the [CardImage](CardImage) component.|
|Links|IEnumerable&lt;[ILink](ILink)&gt;|A collection of links to show in the card. Each link can be customized by specifying a template on `LinkTemplate`.|
|LinkTemplate|RenderFragment&lt;[ILink](ILink)&gt;|Allows you to customize how links are displayed in the card. The context for the template is the [`ILink`](ILink) implementation that represents the link to display by the template.|
|LinkSectionTemplate|RenderFragment&lt;IEnumerable&lt;[ILink](ILink)&gt;&gt;|Allows you to customize how the links section is rendered in the Card.|
|Subtitle|string|The subtitle for the card.|
|SubtitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the subitle is rendered. The context for the template is a string containing the subtitle specified on the `Subtitle` property.|
|Text|string|Defines the text to be shown in the Card. Each line in the text will be rendered as a separate [`Paragraph`](Paragraph).|
|TextTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the text is rendered. The context for the template is a string containing the text specified in `Text`.|
|Title|string|The title of the Card.|
|TitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the title is rendered. The context for the template is a string containing the title specified in `Title`. Consider also using the [CardTitle](CardTitle) component.|


Child Components
----------------

The following components are typically used with a `Card`.

- [CardBody](CardBody)
- [CardFooter](CardFooter)
- [CardGroup](CardGroup)
- [CardHeader](CardHeader)
- [CardImage](CardImage)
- [CardLink](CardLink)
- [CardSubtitle](CardSubtitle)
- [CardText](CardText)
- [CardTitle](CardTitle)
