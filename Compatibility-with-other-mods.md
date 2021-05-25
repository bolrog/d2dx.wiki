This page contains info about compatibility with other D2 mods, and workarounds for getting D2DX to work with them.

## BaseMod

### The fps/movement is choppy and uneven

Disable "BypassFPS" in basemod.ini (the CPU fix conflicts with D2DX):
```
[BypassFPS]
Enabled=0
```

## PlugY

### Launching with -3dfx fails for "isolated" PlugY install

If you have installed PlugY in a separate folder and launch it like:
```
"D:\Games\Diablo II\Mod PlugY\PlugY.exe" -3dfx
```
You may encounter the following error:
![](https://user-images.githubusercontent.com/44248915/119366927-c0835d80-bcb1-11eb-87d9-0d240624344e.png)

To resolve this, ensure you have copied the D2DX *glide3x.dll* into the PlugY install folder as well ("Mod PlugY" in the above example).

## MedianXL

### MedianXL crashes on launch

Try passing -dxnoresmod to disable the built-in resolution mod in D2DX. This still allows MedianXL to use 1024x768.


## Project D2

D2DX can generally be used with PD2 by replacing the glide3x.dll, however the PD2 launcher can not be used (it restores the files).

### Project D2 won't launch

Delete the D2HD.DLL in the D2 folder.
