## SYNOPSIS

```python
import krisp

(string) mod_version (void)
(string) mod_uversion (void)
```

## DESCRIPTION

***mod_version*** method returns version of this modules. ***mod_uversion*** method returns numeric version of this modules.

## EXAMPLE

```python
import krisp;

print ("krisp module version  : %s (%s)" % (krisp.mod_version (), krisp.__version__))
print ("krisp module uversion : %s" % krisp.mod_uversion ())
```

## SEE ALSO
[[version|API-version]]