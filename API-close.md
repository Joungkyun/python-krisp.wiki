## SYNOPSIS

```python
import krisp;

(void) close (database)
```

***database***
> Return value of ***[[open|API-open]]*** method.

## DESCRIPTION

Close the krisp database handle.

## EXAMPLE

```python
import krisp;

err = [];
p = krisp.open ('', err)

if ( p == None ) :
    print ("Error: %s" % err[0])
    sys.exit (1)

krisp.close (p)
```

## SEE ALSO
[[close|API-close]], [[search|API-search]]