```javascript
/*
 * Return a new BigNumber whose value is the sum of the arguments.
 *
 * arguments {number|string|BigNumber}
 */
BigNumber.sum = function () {
  return Array.prototype.slice.call(arguments).reduce(
    (sum, num) => sum.plus(num), new BigNumber(0)
  );
};
```

Usage:

```javascript
let total = BigNumber.sum(100, '200', new BigNumber(300));
total.toString();    // '600'
```

Contributed by [youfoundron](https://github.com/youfoundron).