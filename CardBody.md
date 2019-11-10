CardBody Component
==================

The `CardBody` component is primarily used by the [`Card`](Card) component to render the body of a Card. You can also use it when customizing your Card components.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> CardBody


Parameters
----------
|Name|Type|Description|
|---|---|---|
|IsImageOverlay|bool|Specifies whether the card body is overlayed over an image. Set this to `true` if the [`Card.ImagePosition`](Card) is set to [`CardImagePosition.Overlay`](CardImagePosition).|
|Links|IEnumerable&lt;[ILink](ILink)&gt;|A collection of links to render on the card.|
|LinkTemplate|RenderFragment&lt;[ILink](ILink)&gt;|Allows you to customize how a link is rendered on the card. The context of the template is an [ILink](ILink) instance representing the link to render.|
|LinkSectionTemplate|RenderFragment&lt;IEnumerable&lt;[ILink](ILink)&gt;&gt;|Allows you to completely customize the section on the card that displays the links. The context of the template is the collection of links to render.|
|Subtitle|string|The subtitle of the card.|
|SubtitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the subtitle is rendered. The context of the parameter is a string representing the subtitle to render.|
|Text|string|Defines the text to be shown in the Card. Each line in the text will be rendered as a separate [`Paragraph`](Paragraph).|
|TextTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the text is rendered. The context for the template is a string containing the text specified in `Text`.|
|Title|string|The title of the card.|
|TitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the title is rendered. The context of the parameter is a string that specifies the title to render.|
|Parent|[CardBase](Card)|Used internally to read the parameters to show in the CardBody component from the parent Card component.|
