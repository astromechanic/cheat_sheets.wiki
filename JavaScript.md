Some random stuff I learned while learning basic JavaScript.

Return a new string which is count times longer
```
str.repeat(count);
```

Open json with fetch
```
function fetchJSONFile(path, callback) {
    var httpRequest = new XMLHttpRequest();
    httpRequest.onreadystatechange = function() {
        if (httpRequest.readyState === 4) {
            if (httpRequest.status === 200) {
                var data = JSON.parse(httpRequest.responseText);
                if (callback) callback(data);
            }
        }
    };
    httpRequest.open('GET', path);
    httpRequest.send(); 
}
```

Convert letter to number: `String.charCodeAt()`
Method returns the Unicode of the character at a specified index (position) in a string.
`'a'.charCodeAt(0)` returns 97

Copy elements of one array into another using spread operator. The arr2 remains unchanged when arr1 is changed.
```
let arr1 = [1, 2, 3];
let arr2 = [...arr1];
```