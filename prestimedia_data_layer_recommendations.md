Wstęp

## Measuring product impressions on listings
The following code measures the impression of a product in a listing.  
  
**Firing:** after displaying a brochur page when product is visible  
**Location:** every product page with visible products
```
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
[Zrzut ekranu 2023-12-19 155502](https://github.com/Bluerank-Sp-z-o-o/avon_documentation/assets/131984930/ee6fa427-fb0a-4c5b-b4ac-b7362448b2e0)

