## toFormat

The following enables the option of passing a format object as the first parameter to `toFormat`, and also of adding a format object to a BigNumber instance as a `format` property:

```js
BigNumber.prototype.toFormat = (function () {
  const toFormat = BigNumber.prototype.toFormat;
  return function (format, dp, rm) {
    if (format && typeof format == 'object' ||
      (rm = dp, dp = format, format = this.format)) {
      const defaultFormat = BigNumber.config().FORMAT;
      BigNumber.config({FORMAT: format});
      let result = toFormat.call(this, dp, rm);
      BigNumber.config({FORMAT: defaultFormat});
      return result;
    } 
    return toFormat.call(this, dp, rm);
  };
})();
```

Usage:

```javascript
const x = new BigNumber('123456789.123456789');

x.toFormat();                         // 123,456,789.123456789
x.toFormat(3);                        // 123,456,789.123
x.toFormat(3, BigNumber.ROUND_UP);    // 123,456,789.124

// Pass a format object to toFormat.
var fmt = {
  decimalSeparator: ':',
  groupSeparator: ' ',
  groupSize: 2
};
  
x.toFormat(fmt);                           // 1 23 45 67 89:123456789
x.toFormat(fmt, 3);                        // 1 23 45 67 89:123
x.toFormat(fmt, 3, BigNumber.ROUND_UP);    // 1 23 45 67 89:124

// Add a format object to a BigNumber instance.
x.format = {
  decimalSeparator: ',',
  groupSeparator: ':',
  groupSize: 3
};

x.toFormat();                         // 123:456:789,123456789
x.toFormat(3);                        // 123:456:789,123
x.toFormat(3, BigNumber.ROUND_UP);    // 123:456:789,124
```
