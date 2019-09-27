Hash tables are super easy 

1) Make an array
2) create a method for distributing things across that array (hash them)
3) drop things into the array at their hash location
4) look things up in the array based on their hashed value

I don't really know what more you need for this? I guess an example of a hash for strings?

```
  hash(key) {
    return key.split('').reduce( (acc,val) => {
      return acc + val.charCodeAt(0)
    }, 0) * 599 % this.size;
  }
```