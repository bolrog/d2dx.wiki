This page contains info about compatibility with other D2 mods, and workarounds for getting D2DX to work with them.

## BaseMod

### The fps/movement is choppy and uneven

Disable "BypassFPS" in basemod.ini (the CPU fix conflicts with D2DX):
```
[BypassFPS]
Enabled=0
```

## MedianXL

### MedianXL crashes on launch

Try passing -dxnoresmod to disable the built-in resolution mod in D2DX. This still allows MedianXL to use 1024x768.


## Project D2

D2DX can generally be used with PD2 by replacing the glide3x.dll, however the PD2 launcher can not be used (it restores the files).

### Project D2 won't launch

Delete the D2HD.DLL in the D2 folder.
