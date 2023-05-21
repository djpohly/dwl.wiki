### Description
This patch is a modified version of [vanitygaps][vanitygaps] that adds gaps around windows regardless of a layout.
This means you can apply any layout patch and the gaps will be work correctly with that layout without any modifications (as long as the layout does not add any gaps on its own).

This works by allowing a layout to place windows normally without gaps,
but then correcting windows positions and dimensions afterwards to add gaps around them.
To make it work, I had to modify `resize()` function,
and, as a side effect, this change fixed some flickering I experienced when using [snail][snail] layout.

[snail]: https://github.com/djpohly/dwl/wiki/snail
[vanitygaps]: https://github.com/djpohly/dwl/wiki/vanitygaps

### Download
- [2023-05-20](https://github.com/djpohly/dwl/compare/main...NikitaIvanovV:genericgaps.patch) generic gaps
- [2023-05-20](https://github.com/djpohly/dwl/compare/main...NikitaIvanovV:genericgaps-rule.patch) generic gaps + monitor rule to enable gaps on certail monitors by default

### Authors
- [Nikita Ivanov](https://github.com/NikitaIvanovV)
