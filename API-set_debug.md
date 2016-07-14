## SYNOPSIS

```python
import krisp;

(void) set_debug (handle, bool)
```

***handle***
> value of ***[[open|API-open]]*** method.

***bool***
> Default value is 1. Set 1, search method is printed debug messages to standard out. If you want to no debug messages, set 0.
>
>If this method has not been called, Default value will be meaningless.

## DESCRIPTION

Print libkrisp debug messages to standard out.

## EXAMPLE

```python
import krisp;

err = [];
p = krisp.open ('', err)
krisp.set_debug (p, 1);

if ( p == None ) :
    print ("Error: %s" % err[0])
    sys.exit (1)

err = [];
# return member
# { ip, start, end, netmask, network, broadcast, icode, iname , ccode, cname }
r = krisp.search (p, "naver.com", err);
if not r :
    print ("Error: %s" % err[0])

print ('%s(%15s) [%15s - %-15s] %2s %s' % (krisp.ip2long (r.ip), r.ip, r.start, r.end, r.ccode, r.icode))

del r
del err

krisp.close (p)
```

## SEE ALSO
[[close|API-close]], [[set_debug|API-set_debug]], [[set_mtime_interval|API-set_mtime_interval]]