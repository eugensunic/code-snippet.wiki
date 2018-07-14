
## object property values to array values
JS
````
 var a = [{ z: 'nesto', c: 'opet', d: 'retro' }, { u: '1', r: '2', i: '3' }];
  var array = [];
  for (var i in a) {
    for (var j in a[i]) {
      array.push((a[i])[j]);
    }
  }
````
ES6
````
  var a = [{ z: 'nesto', c: 'opet', d: 'retro' }, { u: '1', r: '2', i: '3' }];
  var b = a.reduce((acc, x) => [...acc, ...Object.values(x).map((y, i) => y)], []);
````
    