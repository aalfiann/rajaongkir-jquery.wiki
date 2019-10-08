Welcome to the `rajaongkir-jquery` wiki!

## Table of Contents
- [Example in HTML](#example-in-html)
- [Province](#province)
- [City](#city)


### Example in HTML
```html
<html>
  <head></head>
  <body>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/rajaongkir-jquery@1.1.0/src/rajaongkir.min.js"></script>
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

### Province
`rajaongkir.province(provinceId)`  
- {string} provinceId - [optional]  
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

### City
`rajaongkir.city(cityId,provinceId)`  
- {string} cityId - [optional]
- {string} provinceId - [optional]  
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