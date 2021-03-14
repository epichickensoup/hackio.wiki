## Syntax

`python hackio.py --branchsearch`

## Synopsis
A sometimes-functional branch search. It searches for any constant I-form branches (`b`, `bl`) or B-form branches (`blt`, `bne`, etc.) that land within a specified range (for `codefrom:us`) or symbol (for `codefrom:kor`).

## Additional Syntax

 - `python hackio.py --branchsearch --codefrom:us --funcstart:XX`
   - Set the start of the desired branch range to `XX`. The script will prompt for this if it is not specified.
 - `python hackio.py --branchsearch --codefrom:us --funcend:XX`
   - Set the end of the desired branch range to `XX`. The script will prompt for this if it is not specified.

## Example
```
$ python hackio.py --branchsearch --codefrom:kor --quiet
Input symbol name:appearEventPowerStar__2MRFPCclPCQ29JGeometry8TVec3<f>bb
from 0x8029a76c to 0x8029a7d4 (KOR addresses), symbol appearEventPowerStar__2MRFPCclPCQ29JGeometry8TVec3<f>bb 	NPC.a EventDirector.o
I-form branch at 0x3ed3d8 in RMGK01.dol (0x803f1e98 in memory)! appearPowerStarContinueCurrentDemo__2MRFPC7NameObjRCQ29JGeometry8TVec3<f> 	Util.a ObjUtil.o
I-form branch at 0x3ed3f0 in RMGK01.dol (0x803f1eb0 in memory)! appearPowerStarWithoutDemo__2MRFPC7NameObj 	Util.a ObjUtil.o
I-form branch at 0x3ed408 in RMGK01.dol (0x803f1ec8 in memory)! requestAppearPowerStar__2MRFPC7NameObj 	Util.a ObjUtil.o
I-form branch at 0x3ed420 in RMGK01.dol (0x803f1ee0 in memory)! requestAppearPowerStar__2MRFPC7NameObjRCQ29JGeometry8TVec3<f> 	Util.a ObjUtil.o
I-form branch at 0x3ed430 in RMGK01.dol (0x803f1ef0 in memory)! requestAppearPowerStar__2MRFPC7NameObjlRCQ29JGeometry8TVec3<f> 	Util.a ObjUtil.o
I-form branch at 0x3ed4b4 in RMGK01.dol (0x803f1f74 in memory)! requestAppearPowerStar__2MRFPC7NameObjPC9LiveActorf 	Util.a ObjUtil.o
I-form branch at 0x3ed4f0 in RMGK01.dol (0x803f1fb0 in memory)! requestAppearPowerStarCoin100__2MRFv 	Util.a ObjUtil.o
```
