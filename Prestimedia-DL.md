Wstęp

## Measuring product impressions on listings
The following code measures the impression of a product in a listing.  
  
**Firing:** after displaying a brochur page when product is visible  
**Location:** every product page with visible products
```js
dataLayer.push({  
event: "dlReadyImpressions",  
  ecommerce: {  
    currencyCode: "PLN",
    impressions: [
      {
        id: "07484",
        list: "Page 10",
        position: 0,
        dimension10: "selling",
        dimension11: "PL",
        dimension14: "CE",
        dimension17: "CORE",
        dimension26: "Public",
        dimension34: "Local",
        dimension41: "Page 10",
        dimension46: "NO",
        dimension50: "IMB",
        dimension20: "11",
        dimension23: "C11",
        dimension44: "default",
        dimension61: "VTOM unavailable"
      },
      {
      //another product (we provide information on all subsequent visible products in the listings) 
       }
      ]},
      })
```
[image_example](https://github.com/Bluerank-Sp-z-o-o/avon_documentation/assets/131984930/ee6fa427-fb0a-4c5b-b4ac-b7362448b2e0)

## Clicking on a specific product from the listing
The following code measures a click on a product link displayed in a broshure  
  
**Firing:** click  
**Location:** listing
```js
dataLayer.push({
  event: "dlClickReady",
  ecommerce: {
    currencyCode: "PLN",
    click: {
      actionField: {list: "Page 10", action: "click"},
      products: [
        {
          id: "07484",
          list: "Page 10",
          position: 1,
          name: "Zestaw upominkowy Anew z wit. C",
          price: 119.99,
          dimension10: "selling",
          dimension11: "PL",
          dimension14: "CE",
          dimension17: "CORE",
          dimension26: "Public",
          dimension34: "Local",
          dimension41: "Page 10",
          dimension46: "NO",
          dimension50: "IMB",
          dimension20: "11",
          dimension23: "C11",
          dimension44: "default",
          dimension61: "VTOM unavailable"
        }
      ]
    }
  },
  gtm.uniqueEventId: 21351
})
```
