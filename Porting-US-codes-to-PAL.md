## Syntax

`python hackio.py --ustopal`

Requires `RMGE01.dol` and `RMGP01.dol` to be in the same directory as the script.

## Synopsis
An experimental mode that matches code between US and PAL dol files.


## Example
```
$ python hackio.py --ustopal
us memory address of code line:802b28b4
entered address 0x802b28b4
instruction bytes there are 0x4811add9
match at 0x2ade10 in RMGP01.dol (0x802b28d0 in memory)!
us address 0x1c greater than pal
```