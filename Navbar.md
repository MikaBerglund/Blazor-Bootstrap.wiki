Navbar Component
================

The [Navbar component](https://getbootstrap.com/docs/4.3/components/navbar/) is used to produce a responsive navigation header with built-in support for collapsing.

Inheritiance [BootstrapComponentBase](BootstrapComponentBase) -> Navbar


Live Demo
---------

See the `Navbar` component in action at https://blazorbootstrapdemo.z16.web.core.windows.net/navbars


Parameters
----------

|Name|Type|Description|
|----|----|-----------|
|BrandText|string|The text to use as the Brand text on the Navbar. The brand is the top-left element on the Navbar, which typically displays the name of the site or application.|
|BrandUrl|string|The link URL to use for the Brand text.|
|BrandTemplate|RenderFragment|Allows you to freely customize the Brand element on the Navbar.|
|CollapseBrand|bool|Specifies whether the Brand is included in the collapsing part of the Navbar. The default, `false`, leaves the Brand element outside of the collapsing part of the Navbar.|
|ColorScheme|[NavbarColor](NavbarColor)|Defines the colour scheme for your Navbar. Controls the colour of the text used in the Navbar. You also have to specify the background colour for the Navbar.|
|ExpandAt|[NavbarExpandBreakpoint](NavbarExpandBreakpoint)|Specifies the responsive breakpoint at which the Navbar will expand from a collapsed state.|
|Placement|[NavbarPlacement](NavbarPlacement)|Specifies the placement for the Navbar.|


Examples
--------

The following example shows the basic constructs of a `Navbar` component.

``` HTML

<Navbar BrandText="Site Name" BrandUrl="/">
    <NavbarNav>
        <NavItem Url="Page1" Text="Page 1" />
        <NavItem Url="Page1" Text="Page 2" />
    </NavbarNav>
</Navbar>
```

You can also specify multiple sections on the Navbar, and for instance align the last section to the right with the help of the [`Spacing`](Spacing) utility.

``` HTML

<Navbar BrandText="Navbar">
    <NavbarNav>
        <NavItem Url="Page1" Text="Page 1" />
        <NavItem Url="Page1" Text="Page 2" />
    </NavbarNav>
    <NavbarNav MarginLeft="Spacing.Auto">
        <NavItem Url="/help" Text="Help" />
    </NavbarNav>
</Navbar>
```

The `Navbar` component also supports dropdown menus.

``` HTML

<Navbar BrandText="Navbar">
    <NavbarNav>
        <NavItem Url="Page1" Text="Page 1" />
        <NavItem Url="Page1" Text="Page 2" />
    </NavbarNav>
    <NavbarNav MarginLeft="Spacing.Auto">
        <DropdownNavItem Text="User">
            <DropdownItem Text="Profile" />
            <DropdownItem Text="Settings" />
            <DropdownDivider />
            <DropdownItem Text="Log Out" />
        </DropdownNavItem>
    </NavbarNav>
</Navbar>
```
