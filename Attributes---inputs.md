Element `<countries-map>` accepts the following attributes/inputs:

Attribute | Type | Default | Description
--- | --- | --- | ---
`data` | `CountriesData` | Required | Describes list of countries and their value and extra data (if any). See below description for interface [`CountriesData`](#interface-countriesdata).
`countryLabel` | `string` | `'Country'` | Caption label for country name.
`valueLabel` | `string` | `'Value'` | Caption label for country's value.
`showCaption` | `boolean` | `true` | Shows/hides caption.
`captionBelow` | `boolean` | `true` | Places caption below or above the map.
`minValue` | `number` | Optional | If stated, sets the base to be used as lowest value expected in the color scale (values below `minValue` will have same color).
`maxValue` | `number` | Optional | If stated, sets the base to be used as highest value expected in the color scale (values above `maxValue` will have same color).
`minColor` | `string` | `'white'` | Hex or named color representing the lowest value.
`maxColor` | `string` | `'red'` | Hex or named color representing the highest value.
`noDataColor` | `string` | `'#CFCFCF'` | Hex or named color for countries not included in data list.
`exceptionColor` | `string` | `'#FFEE58'` | Hex or named color for countries with value `null` or `undefined`.
`backgroundColor` | `string` | `'white'` | Hex or named color of the map background.

If `minValue`/`maxValue` are not stated, the lowest/highest values found in `data` are used.

The colors between `minColor` and `maxColor` are computed with CSS `color-mix()` in sRGB, so values with different opacities blend with premultiplied alpha.

> Attributes `apiKey`, `options` and `autoResize` only existed in v3 (Google GeoCharts based) and are no longer available.

## Interface `CountriesData`

This interface is a convenience for describing the object to be passed to `data` attribute.

The list should look like this:

```ts
mapData: CountriesData = {
  'ES': { 'value': 416 },
  'GB': { 'value': 94, 'extra': { 'foo': 'bar' } },
  'FR': { 'value': 255, 'extra': { 'baz': 41 } }
};
```

Keys are country codes (see [Countries](Countries)). Items in `extra`, if any, are shown in the caption when the country is selected.

Actual implementation:

```ts
interface CountriesData {
  [countryCode: string]: CountryData;
}
interface CountryData {
  value: number;
  extra?: CountryExtraData;
}
interface CountryExtraData {
  [key: string]: number | string;
}
```
