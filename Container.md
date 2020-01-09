Container Component
===================

The [`Container`](https://getbootstrap.com/docs/4.4/layout/overview/#containers) component is the foundation for many layout configurations in Bootstrap.


Parameters
----------
|Name|Type|Description|
|----|----|-----------|
|Type|[ContainerType](ContainerType)|The type of container.|


Related Components
------------------
The following components are typically used with the `Container` component.
- [Row](Row)
- [Col](Col)


Examples
--------
Code samples for different kinds of containers in Bootstrap. See [ContainerType](ContainerType) for details on different types.

### Basic Containers
Shows you how to create the two basic containers.

``` HTML
<Container>Fixed Width (default)</Container>
<Container Type="ContainerType.FixedWidth">Fixed Width</Container>
<Container Type="ContainerType.Fluid">Fluid</Container>

```

### Responsive Containers
Bootstrap also support responsive containers.

``` HTML
<Container Type="ContainerType.SM">SM</Container>
<Container Type="ContainerType.MD">MD</Container>
<Container Type="ContainerType.LG">LG</Container>
<Container Type="ContainerType.XL">XL</Container>

```
