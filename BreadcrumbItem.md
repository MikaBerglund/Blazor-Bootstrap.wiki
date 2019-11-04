BreadcrumbItem Class
====================

The `BreadcrumbItem` class is used by the `Breadcrumb` component to define the items to display in the breadcrumb.

Properties
----------

|Name|Type|Description|
|----|----|-----------|
|Description|string|The description for the item. By default, this is used as tooltip for each item.|
|Index|int|The zero-based index for the item. The [`Breadcrumb`](Breadcrumb) component takes care of numbering the items when enumering them while rendering.|
|IsActive|bool|Specifies whether the item is displayed as active.|
|Link|string|The link to use for the item. If no link is specified, a simple `<span>` element is used to display the item by default.|
|Text|string|The text to display in the item.|
