Card Component
--------------

The [Card component](https://getbootstrap.com/docs/4.3/components/card/) is a flexible container with lots of variants.


Parameters
----------

|Name|Type|Description|
|---|---|---|
|BodyTemplate|RenderFragment|Allows you to customize the body of the Card. The body contains the `Title`, `Subtitle`, `Text` and `Links`.|
|Footer|string||
|FooterTemplate|RenderFragment&lt;string&gt;||
|Header|||
|HeaderTemplate|||
|ImagePosition|||
|ImageUrl|||
|ImageTemplate|||
|Links|IEnumerable&lt;[ILink](ILink)&gt;|A collection of links to show in the card. Each link can be customized by specifying a template on `LinkTemplate`.|
|LinkTemplate|RenderFragment&lt;[ILink](ILink)&gt;|Allows you to customize how links are displayed in the card. The context for the template is the [`ILink`](ILink) implementation that represents the link to display by the template.|
|LinkSectionTemplate|||
|Subtitle|string|The subtitle for the card.|
|SubtitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the subitle is rendered. The context for the template is a string containing the subtitle specified on the `Subtitle` property.|
|Text|string|Defines the text to be shown in the Card. Each line in the text will be rendered as a separate `Paragraph`.|
|TextTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the text is rendered. The context for the template is a string containing the text specified in `Text`.|
|Title|string|The title of the Card.|
|TitleTemplate|RenderFragment&lt;string&gt;|Allows you to customize how the title is rendered. The context for the template is a string containing the title specified in `Title`.|


