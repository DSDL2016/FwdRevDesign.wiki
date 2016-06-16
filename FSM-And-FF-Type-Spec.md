## FSM
```js
let fsm = {
 // 'state name (binary)' : [ {nextStateWhenInput0, output}, {nextStateWhenInput1, output}] 
    '00': [{next: '00', out: '0'}, {next: '01', out: '0'}],
    '01': [{next: '00', out: '0'}, {next: '10', out: '0'}],
    '10': [{next: '00', out: '0'}, {next: '11', out: '0'}],
    '11': [{next: '00', out: '0'}, {next: '01', out: '1'}]
};
```
**NOTE** : Javascript obeject doesn't guarantee property order *00 01 10 11*

## FF Type
```js
/* bitwise to state name in binary, where 
* d:D-ff, 
* j:JK-ff, 
* t:T-ff, 
* s:SR-ff 
*/
let ffType = "djts";
```