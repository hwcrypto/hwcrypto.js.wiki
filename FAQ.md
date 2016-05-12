# FAQ
### How to check the presence of signing capability

Currently the easiest way is to use the debug() method like below
````
<html>
<body>
     <script src="./hwcrypto.js"></script>

     <p id="p1"></p>

     <script>
          window.hwcrypto.debug().then(
                function(response) {
                     if (response.indexOf("No implementation") > -1) {
                          document.getElementById("p1").innerHTML = 
                          "Allkirjastamise plugin ei ole installitud/lubatud";
                     }
                },
                function (err) {
                     document.getElementById("p1").innerHTML = "Allkirjastamise plugin ei ole installitud/lubatud";
                }
          );
     </script>
</body>
</html>
````
See https://open-eid.github.io/hwcrypto.js/sign.html for a more comprehensive example of the library use.