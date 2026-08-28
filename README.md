# OpenDisplay Studio Sensor Widget

A responsive OpenDisplay Studio widget for the current value of one Home
Assistant sensor. Select the entity once; its friendly name, state, unit,
Material Design icon, entity ID, and update time are supplied automatically.
The entity ID and the complete footer can be hidden independently in the
widget settings. The displayed time remains the entity's last change time.

The same `widget.liquid` file is used by the OpenDisplay Studio CLI preview,
Home Assistant integration preview, and final Renderer App image.

## Develop locally

Install and link the current OpenDisplay Studio CLI first:

```bash
git clone https://github.com/Misiu/OpenDisplay-Studio-CLI.git
cd OpenDisplay-Studio-CLI
npm install
npm run build
npm link
```

Then clone and serve this widget:

```bash
git clone https://github.com/Misiu/OpenDisplay-Studio-SensorWidget.git
cd OpenDisplay-Studio-SensorWidget
odstudio serve
```

The workbench opens at `http://127.0.0.1:7341`. Change the device, palette,
theme, orientation, font, text scale, grid, span, or fixture to exercise the
responsive layout. Saving `widget.liquid`, `widget.yml`, `preview.yml`, a
fixture, or an asset refreshes every preview automatically.

Available fixtures cover temperature, humidity, battery level, a long textual
state, and an unavailable entity.

## Build a package

```bash
odstudio publish
```

The distributable package is written to `dist/`. Development-only fixtures and
`preview.yml` are excluded.

## Package structure

```text
widget.yml          Widget manifest and Home Assistant selector
widget.liquid       Responsive TRMNL Framework template
provider.py         Package-owned Home Assistant data provider
translations/       Widget-owned localized state labels
fixtures/           Normalized development data for the CLI
preview.yml         Default CLI device, grid, spans, and fixture
DATA_CONTRACT.md     Provider-to-Liquid contract
```

The widget makes no network requests. Icons are rendered through the local MDI
font bundled with OpenDisplay Studio Renderer.
