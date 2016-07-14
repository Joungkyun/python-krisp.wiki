## SYNOPSIS
```python
import krisp

(string) mask2prefix (mask)
```

***mask***
> dotted network mask

## DESCRTIPTION
returns [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) value about given network mask.

## EXAMPLE
```python
import krisp

start = '192.168.10.51'
end   = '192.168.10.121'
mask  = krisp.netmask (start, end)
cidr = krisp.mask2prefix (mask)
print ('RANGE      : %s - %s => mask %s (/%d)' % (start, end, mask, cidr))
print ('             network  : %s' % krisp.network (start, mask))
print ('             broadcast: %s' % krisp.broadcast (start, mask))
```

## SEE ALSO
[[prefix2mask|API-prefix2mask]], [[netmask|API-netmask]], [[network|API-network]], [[network|API-network]]