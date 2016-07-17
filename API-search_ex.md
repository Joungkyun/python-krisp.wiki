## SYNOPSIS

```python
import krisp;

(object) search_ex (handle, host, table[, error])
```

***handle***
> value of ***[[open|API-open]]*** method.

***host***
> Searching host or IP address

***table***
> Searching other table on krisp database

***error*** (optional)
> Set this variable, if occures error on open method, allocates error messages on this variable.

## DESCRIPTION

If you want to search your table that makes by you in krisp database, you can use this method.

Search on given table and returns network information about given host that includes network information, country information and ISP information.

## RETURN VALUE

On failure, return ***None***.

This method returns follow attributes.

 * ***ip*** - given ip address
 * ***start*** - start ip address of range that include given ip
 * ***end*** - end ip address of range that include given ip
 * ***netmask*** - network mask of range that include given ip
 * ***network*** - network address of range that include given ip
 * ***broadcast*** - broadcast address of range that include given ip
 * ***dummy*** - user define data (array)
 * ***size*** - array size of dummy attribute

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
    r = krisp.search (p, host, 'krisp', err)
    if not r :
        print (err[0])
        continue

    print ('%lu(%15s) [%15s - %-15s] %2s %s' % (krisp.ip2long (r.ip), r.ip, r.start, r.end, r.dummy[0], r.dummy[2]))
    del r
    del err

krisp.close (p)
```

## SEE ALSO
[[open|API-open]], [[set_debug|API-set_debug]], [[search|API-search]], [[close|API-close]]