An element is an object block inside the interface. It is defined inside a sections' `elements` value array.

All elements follow the following encapsulation syntax:
```javascript
....
elements:[
            {
               ElementType1:{
                  ....property name/value-pairs....
               }
            },
            {
               ElementType2:{
                  ....property name/value-pairs....
               }
            },
]
....
```
An element is a JSON object with a single name/value-pair. The pair's name represents the element type, and the value is a JSON object with an arbitrary number of name/value-pairs representing the element's properties.

Below is a list of all current recognized elements.

**NOTE:** For presentational purposes, the outer braces of the element JSON object in the examples are omitted, but still required.

### STitleBar

