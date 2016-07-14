## SYNOPSIS
```python
import krisp

(string) prefix2mask (cidr)
```

***cidr***
> Classless Inter-Domain Routing value ([CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing))

## DESCRTIPTION
returns dotted subnet mask about given [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

## EXAMPLE
```python
import krisp

start = '192.168.10.51'
end   = '192.168.10.121'
mask  = krisp.netmask (start, end)
cidr = krisp.mask2prefix (mask)
lmask = krisp.prefix2mask (cidr)

if ( maks == lmask )
    print "Yes\n";
else
    print "No\n";
```

## SEE ALSO
[[mask2prefix|API-mask2prefix]], [[netmask|API-netmask]], [[network|API-network]], [[network|API-network]]