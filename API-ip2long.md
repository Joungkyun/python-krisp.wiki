## SYNOPSIS
```python
import krisp

(string) long2ip (longaddr);
```

***longaddr***
> 32 bit positive integer about IPv4 address

## DESCRTIPTION
returns dotted ip address about 32 bit positive integer.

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