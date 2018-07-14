## object property values to array values
````
var array = [];
      for (var i in a) {
        for (var j in a[i]) {
          array.push((a[i])[j]);
        }
      }
````
JS
    