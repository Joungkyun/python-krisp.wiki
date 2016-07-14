## SYNOPSIS
```python
import krisp

(unsigned int) ip2long (ipv4);
```

***ipv4***
> IPv4 address

## DESCRTIPTION
returns 32bit positive integer about given IPv4 address.

## EXAMPLE
```python
import krisp

ip = '192.168.0.1'
long = krisp.ip2long (ip)
print ()
print ('IP -> LONG : %s -> %u' % (ip, long))
print ('LONG -> IP : %u -> %s' % (long, krisp.long2ip (long)))
```

## SEE ALSO
[[long2ip|API-long2ip]]