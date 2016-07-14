## SYNOPSIS

```python
import krisp;

(object) search_ex (handle, host, table[, error])
```

***handle***
> value of ***[[open|API-open]]*** method.

***host***
> Searching host or IP address

***error*** (optional)
> Set this variable, if occures error on open method, allocates error messages on this variable.

## DESCRIPTION

Returns network information about given host that includes netowork informations, nation informations and isp informations.

Basically, this mehtod search at ***krisp*** table. If you want to search at other table, you can use ***[[search_ex|API-search_ex]]*** method.

## RETURN VALUE

On failure, return ***None***.

This method returns follow attributes.

 * ***ip*** - given ip address
 * ***start*** - start ip address of range that include given ip
 * ***end*** - end ip address of range that include given ip
 * ***netmask*** - network mask of range that include given ip
 * ***network*** - network address of range that include given ip
 * ***broadcast*** - broadcast address of range that include given ip
 * ***icode*** - ISP code of given ip address
 * ***iname*** - ISP name of given ip address
 * ***ccode*** - Country code (2 letters) of given ip address. For example, 'US', 'KO', and so on.
 * ***cname*** - Country name of given ip address

## EXAMPLE

```python
import krisp;

err = [];
p = krisp.open ('', err)

if ( p == None ) :
    print ("Error: %s" % err[0])
    sys.exit (1)

search_host = [ 'naver.com', 'daum.net', 'nexon.com' ]

for host in search_host :
    # init error message variable
    print ('%-10s : ' % host, end=""),

    err = []
    r = krisp.search (p, host, err)
    if not r :
        print (err[0])
        continue

    # return member
    # { ip, start, end, netmask, network, broadcast, icode, iname , ccode, cname }
    print ('%s(%15s) [%15s - %-15s] %2s %s' % (krisp.ip2long (r.ip), r.ip, r.start, r.end, r.ccode, r.icode))

    del r
    del err

krisp.close (p)
```

## SEE ALSO
[[open|API-open]], [[set_debug|API-set_debug]], [[search|API-search]], [[close|API-close]]