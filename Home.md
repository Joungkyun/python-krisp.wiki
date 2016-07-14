krisp python extension APIs
====

## Construct

```python
import krisp
```

## Version Numbering APIs

 * String constant: ***```__version__```***
```python
    import krisp

    print ("KRISP module version : %s" % krisp.__version__)
```
 * [[mod_version|API-mod_version]]
 * [[version|API-version]]

## Searching APIs

 * [[open|API-open]]
 * [[set_debug||API-set_debug]]
 * [[set_mtime_interval|API-set_mtime_interval]]
 * [[search|API-search]]
 * [[search_ex|API-search_ex]]
 * [[close|API-close]]

## Calculation APIs

 * [[ip2long|API-ip2long]]
 * [[long2ip|API-long2ip]]
 * [[netmask|API-netmask]]
 * [[mask2prefix|API-mask2prefix]]
 * [[prefix2mask|API-prefix2mask]]
 * [[network|API-network]]
 * [[broadcast|API-broadcast]]