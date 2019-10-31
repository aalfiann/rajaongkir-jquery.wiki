Welcome to the `rajaongkir-jquery` wiki!

## Table of Contents
- [Example in HTML](#example-in-html)
- [RajaOngkir](#rajaongkir)
- [Province](#province)
- [City](#city)
- [Cost (starter and basic version)](#cost-starter-and-basic-version)
- [Cost (pro version)](#cost-pro-version)
- [Subdistrict](#subdistrict)
- [International Origin](#international-origin)
- [International Destination](#international-destination)
- [International Cost](#international-cost)
- [Currency](#currency)
- [Waybill](#waybill)

### Example in HTML
```html
<html>
  <head></head>
  <body>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/rajaongkir-jquery@1.1.1/src/rajaongkir.min.js"></script>
    <script>
      // You are able to change starter to basic or pro
      var rajaongkir = $().RajaOngkir('starter','<your_api_key>');
      
      // Get Cost
      rajaongkir.cost('501','114','1700','jne')
        .done(function(result) {
          console.log(result);
        })
        .fail(function(err) {
          console.log(err);
        });
    </script>
  </body>
</html>
```

> [Back to top]('#table-of-contents')

### RajaOngkir
To use this RajaOngkir jQuery plugin you need jQuery 3.x.x
```javascript
// starter
var rajaongkir = $().RajaOngkir('starter','<your_api_key>');
// basic
var rajaongkir = $().RajaOngkir('basic','<your_api_key>');
// pro
var rajaongkir = $().RajaOngkir('pro','<your_api_key>');
```
**Note:**
- You have to upgrade your account type to `basic` or `pro` to have all these features.
- Starter account type is having feature for `province`, `city` and `cost` only.

> [Back to top]('#table-of-contents')

### Province
`rajaongkir.province(provinceId)`  
- {string} provinceId - [`optional`]  
Jika ID propinsi kosong maka akan menampilkan semua propinsi di Indonesia. 
```javascript
rajaongkir.province()
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### City
`rajaongkir.city(cityId,provinceId)`  
- {string} cityId - [`optional`]
- {string} provinceId - [`optional`]  
Jika ID kota dan ID propinsi kosong, maka akan menampilkan semua kota/kabupaten di Indonesia. 
```javascript
rajaongkir.city()
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### Cost (starter and basic version)
`rajaongkir.cost(originId,destinationId,weight,courier)`  
- {string} originId - ID kota/kabupaten atau kecamatan asal
- {string} destinationId - ID kota/kabupaten atau kecamatan tujuan
- {string|int} weight - in gramm
- {string} courier - Kode kurir: jne, pos, tiki  

```javascript
rajaongkir.cost('501','114','1700','jne')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### Cost (pro version)
`rajaongkir.cost(originId,destinationId,weight,courier,originType,destinationType,length,width,height,diameter)`  
- {string} originId - ID kota/kabupaten atau kecamatan asal
- {string} destinationId - ID kota/kabupaten atau kecamatan tujuan
- {string|int} weight - in gramm
- {string} courier - Kode kurir: jne, pos, tiki, rpx, esl, pcp, pandu, wahana, sicepat, jnt, pahala, cahaya, sap, jet, indah, dse, slis, first, ncs, star, ninja, lion, idl, rex.
- {string} originType - Tipe origin: `city` atau `subdistrict`.
- {string} destinationType - Tipe destination: `city` atau `subdistrict`.
- {string} length - [`optional`] Dimensi panjang paket kiriman (cm)
- {string} width - [`optional`] Dimensi lebar paket kiriman (cm)
- {string} height - [`optional`] Dimensi tinggi paket kiriman (cm)
- {string} diameter - [`optional`] Dimensi diameter paket kiriman (cm)

```javascript
rajaongkir.cost('501','574','1700','jne','city','subdistrict')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### Subdistrict
`rajaongkir.subdistrict(cityId,subId)`
- {string} cityId - ID kota/kabupaten
- {string} subId - [`optional`] ID kecamatan

```javascript
rajaongkir.subdistrict('39')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### International Origin
`rajaongkir.internationalOrigin(cityId,provinceId)`
- {string} cityId - [`optional`] ID kota/kabupaten
- {string} provinceId - [`optional`] ID provinsi
```javascript
rajaongkir.internationalOrigin()
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### International Destination
`rajaongkir.internationalDestination(countryId)`
- {string} countryId - [`optional`] ID negara
```javascript
rajaongkir.internationalDestination('108')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### International Cost
`rajaongkir.internationalCost(originId,destinationId,weight,courier,length,width,height)`
- {string} originId - ID kota atau kabupaten asal
- {string} destinationId - ID negara tujuan
- {string|int} weight - Berat kiriman dalam gram
- {string} courier - Kode kurir: pos, tiki, jne, slis, expedito.
- {string} length - [`optional`] Dimensi panjang paket kiriman
- {string} width - [`optional`] Dimensi lebar paket kiriman
- {string} height - [`optional`] Dimensi tinggi paket kiriman
```javascript
rajaongkir.internationalCost('152','108',1400,'pos')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### Currency
`rajaongkir.currency()`
```javascript
rajaongkir.currency()
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')

### Waybill
`rajaongkir.waybill(courier,waybill)`
- {string} courier - Kode kurir: jne, pos, tiki, wahana, jnt, rpx, sap, sicepat, pcp, jet, dse, first, ninja, lion, idl, rex
- {string} waybill - Nomor Resi 
```javascript
rajaongkir.waybill('jne','SOCAG00183235715')
  .done(function(result,status,xhr) {
    console.log(result);
  })
  .fail(function(xhr,status,error) {
    console.log(xhr.responseText);
  });
```

> [Back to top]('#table-of-contents')