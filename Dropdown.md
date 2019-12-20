Dropdown Component
==================

The [Dropdown component](https://getbootstrap.com/docs/4.3/components/dropdowns/) is a contextual overlay that displays a list of links and other elements. The `Dropdown` can be toggled.

Inheritance [BootstrapComponentBase](BootstrapComponentBase) -> Dropdown


Live Demo
---------

See the `Dropdown` component in action at https://blazorbootstrapdemo.z16.web.core.windows.net/dropdowns


Child Components
----------------

The following components are typically used with a `Dropdown` component.

- [`DropdownDivider`](DropdownDivider)
- [`DropdownItem`](DropdownItem)
- [`DropdownMenu`](DropdownMenu)
- [`DropdownToggleButton`](DropdownToggleButton)
- [`DropdownToggleLink`](DropdownToggleLink)


Examples
--------

The sample below shows how to build a dropdown menu with a text toggle.

``` HTML

<Dropdown>
    <DropdownToggleLink>Toggle menu</DropdownToggleLink>

    <DropdownMenu>
        <DropdownItem Text="Active" IsActive="true" />
        <DropdownItem Text="Disabled" IsDisabled="true" />
        <DropdownItem Text="Normal" />
        <DropdownDivider />
        <DropdownItem Text="Item #1" OnClick="(e) => {
            // Your event handler code goes here.

        }" />
    </DropdownMenu>
</Dropdown>
```


The following sample shows how to use a button to toggle the dropdown menu.

``` HTML

<Dropdown>
    <DropdownToggleButton>Toggle</DropdownToggleButton>

    <DropdownMenu>
        <DropdownItem Text="Item #1" />
        
    </DropdownMenu>
</Dropdown>
```