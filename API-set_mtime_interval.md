## SYNOPSIS

```python
import krisp;

(void) set_mtime_interval (handle, sec)
```

***handle***
> value of ***[[open|API-open]]*** method.

***sec***
> Peroid of database modified time check. If you set 0, [libkrisp](https://github.com/Joungkyun/libkrisp) don’t check changes of database.

## DESCRIPTION

From ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** 3.1.0, ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** is periodically to detect database changes. If ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** detects database changes, internally to close database and will open database again.

***[libkrisp](https://github.com/Joungkyun/libkrisp)*** checks change of database per 3600 seconds. This method is enabled to change check-peroid of database.

## EXAMPLE

```python
import krisp;

err = [];
p = krisp.open ('', err)
krisp.set_mtime_interval (p, 3600);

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