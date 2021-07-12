zpaqfranz have some integrated help  
Running without parameters give a brief list of all commands and main switches.  
```
zpaqfranz v52.2-experimental snapshot archiver, compiled Jul 11 2021
Usage: zpaqfranz command archive[.zpaq] files|directory... -switches...
Multi-part archive name               | ????? => "test_?????.zpaq"
             a: Append files          |          t: Fast test (-all)
             x: Extract versions      |          l: list files (-all)
(...)
                                 Getting Help
 -h: Long help (-?)       -diff: against zpaq 715     -examples: common examples
 Help parameter: a c d dir f i k l m n r s sha1 t utf x z franz main normal voodoo
```
### It is possible to get the (very) long help with one of this
```
zpaqfranz -h
zpaqfranz h
zpaqfranz -?
zpaqfranz ?
zpaqfranz help
zpaqfranz -help
zpaqfranz --help
```
### You can ask for a single help (remember the last line of default's help)
```
 Help parameter: a c d dir f i k l m n r s sha1 t utf x z franz main normal voodoo
```
### For example
```
zpaqfranz -? a
```
will show the help for the a (add) command
```
zpaqfranz -? voodoo
```
_will show the help for the voodoo switches_


### Same thing for embedded examples, without parameter
```
zpaqfranz -he
zpaqfranz -helpe
zpaqfranz -examples
zpaqfranz -example
```
### Or with one
```
zpaqfranz -examples l
```
_examples for the l (list) command_

### Diffs against 7.15

```
zpaqfranz -diff
```
