**World countries datamaps component for Angular**

`countries-map` is an Angular component you can place in your template and show a World Map chart with a color indicator attached to a value you define per-country.

> **This package does not depend on 3rd parties' maps.** Version v4 **does NOT depend on Google GeoCharts** but uses its own embedded SVG map.
>
> If you are still using v3 (which depends on Google GeoCharts), please check [ReadMe v3](https://github.com/jagomf/countries-map/blob/v3/README.md).

## Install

```bash
npm install --save countries-map
```

## Usage

Import `CountriesMapModule` in your `app.module.ts`:
```ts
import { CountriesMapModule } from 'countries-map';

@NgModule({
  ...
  imports: [
    ...
    CountriesMapModule,
  ],
})
export class AppModule { }
```

In your templates, use the `<countries-map>` component like this:
```html
<countries-map [data]="mapData"/>
```
and in the corresponding `.ts` file:
```ts
import { CountriesData } from 'countries-map';
...
public mapData: CountriesData = {
  'ES': { 'value': 416 },
  'GB': { 'value': 94 },
  'FR': { 'value': 255 }
};
```

### Typing

Typing the data input with [`CountriesData`](Attributes---inputs#interface-countriesdata) is not mandatory but it is highly recommendable because it will help you correctly define the object to pass to `<countries-map>`'s `[data]` attribute.

## Further reading

* [Attributes / inputs](Attributes---inputs)
* [Events](Events)
* [Styles](Styles)
* [Countries](Countries)

## Projects

Highlighted projects currently using countries-map:

* [Deflaggr](https://deflaggr.com): Collect world flags

Contact us if you want to get highlighted.
