
### object property values to array values
JS
````
 var a = [{ z: 'again', c: 'word', d: 'some' }, { u: '1', r: '2', i: '3' }];
  var array = [];
  for (var i in a) {
    for (var j in a[i]) {
      array.push((a[i])[j]);
    }
  }
````
ES6
````
  var a = [{ z: 'again', c: 'word', d: 'some' }, { u: '1', r: '2', i: '3' }];
  var b = a.reduce((acc, x) => [...acc, ...Object.values(x).map((y, i) => y)], []);
````
 ### object property values to arrays inside an array

ES6
````
 var a = [{ z: 'nesto', c: 'opet', d: 'retro' }, { u: '1', r: '2', i: '3' }];
 var b = a.reduce((acc, x) => [...acc, Object.values(x).map((y, i) => y)], []);
````

JS
````
 for (let i in a) {
    let temp = [];
    for (let j in a[i]) {
      temp.push(a[i][j]);
    }
    array.push(temp);

  }
````
### sum all numbers in nested array
ES6
````
let a = [1, 2, 3, [1, 2, 3, 4]]
    .map(x => x)
    .reduce((acc1, y) => {
      if (Array.isArray(y)) {
        return acc1 + y.reduce((acc2, x) => acc2 + x);
      } else {
        return acc1 + y;
      }
    })
````
JS
````
  let a = [1, 2, 3, [1, 2, 3, 4]];

  function sumValues(array) {
    let counter = 0;
    for (let item of array) {
      if (Array.isArray(item)) {
        counter += sumValues(item);
      }
      else {
        counter += item;
      }
    }
    return counter;
  }
````
### convert from array to object of values
**input**: [1, 2, 3, 4, 5, 6]
**output**: {0: 1, 1: 2, 2: 3, 3: 4, 4: 5, 5: 6}

ES6
````
  var arr = [1, 2, 3, 4, 5, 6];
  const obj = arr.reduce((obj, cur, i) => ({...obj, [i]: cur}), {})
  console.log(obj)
````
JS
````
  var a = [1, 2, 3, 4, 5, 6];
  var obj = {};
  for (let i in a) {
     obj[i]=a[i];
  }

  console.log(obj);
````
### add elements in same level array

ES6
````
const array = [[1], [2], [3], [4]];
const reducer = (acc, cur, index) => {
  return parseInt(acc) + cur.reduce((acc2, cur2) => {
    return (acc2 + cur2), 0
  })
}

````