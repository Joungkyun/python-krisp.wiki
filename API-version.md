## SYNOPSIS

```python
import krisp

(string) version (void)
(string) uversion (void)
```

## DESCRIPTION
***version*** method returns version of ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** that linked. ***uversion*** method returns numeric version of ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** that linked.

## EXAMPLE

```python
import krisp;

print ("libkrisp version      : %s" % krisp.version ())
print ("libkrisp uversion     : %s" % krisp.uversion ())
```

## SEE ALSO
[[mod_version|API-mod_version]]