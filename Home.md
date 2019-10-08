Welcome to the `rajaongkir-jquery` wiki!

## Table of Contents
- [Example in HTML](#example-in-html)


### Example in HTML
```html
<html>
  <head></head>
  <body>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/rajaongkir-jquery@1.0.0/src/rajaongkir.min.js"></script>
    <script>
      // You are able to change starter to basic or pro
      var rajaongkir = $().rajaongkir('starter','<your_api_key>');
      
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