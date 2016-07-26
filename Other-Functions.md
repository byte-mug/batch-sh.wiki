### `export`

Sometimes, it is necessary to export environment variables. The `export` function will do the job.

```
$MY_ENV = ("My Value")
export("MY_ENV")
# the 'env' program should print MY_ENV (among others)
env
```

### `glob`

Performs a [glob(3)](http://man7.org/linux/man-pages/man3/glob.3.html) and returns the resulting values.

```
gcc '-c' (glob('*.c'))
```

### `tglob`

Performs a [glob(3)](http://man7.org/linux/man-pages/man3/glob.3.html) and returns the resulting values as table/array.

```
local i,v
for i,v in ipairs(tglob())
    print(i,v)
end
```