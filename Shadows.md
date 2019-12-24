Shadows
=======

Bootstrap provides an easy way to add shadows to any HTML element. This is exposed by Blazor Bootstrap through the `Shadow` parameter on the [`BootstrapComponentBase`](BootstrapComponentBase) base class. This way, shadowing is available on all Blazor Bootstrap components.

The Shadow parameter is types as the [`ShadowSize`](https://github.com/MikaBerglund/Blazor-Bootstrap/blob/master/BlazorBootstrap.Components/ShadowSize.cs) enum type, which defines the following constants.

- `None`
- `Small`
- `Regular`
- `Large`

Read more about the [Bootstrap shadow utility](https://getbootstrap.com/docs/4.4/utilities/shadows/).
