# Casa Raywell Icons

Local Home Assistant frontend icon pack, using the `raywell:` namespace.

## Installation

In Settings → Marketplace, add `https://github.com/Butterflux/casa-raywell-icons` as a dashboard/plugin repository and install. Reload the browser. Use `raywell:bedside-lamp-left` or `raywell:bedside-lamp-right` in an icon field.

## Development

Editable 24×24 SVGs live in `icons/`. The JavaScript module registers filled outline geometry through `window.customIcons`, including the icon picker. Update the module whenever adding an SVG; automated conversion is not yet implemented. No runtime dependencies or network requests.

## Updates

Refresh repository information in Marketplace and install the available version. Reload the frontend after updating.

## Attribution

Bedside lamp geometry is adapted from Lucide (ISC), https://lucide.dev. See LICENSE.
