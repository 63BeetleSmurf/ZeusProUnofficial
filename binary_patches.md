# Binary Patches

## Bypass install path check
`0x24005`: `75` -> `EB`

## Set fallback path to current exe path
Change `C:\zeuspro\` -> `.\`
`0x4ED27`: `63 3A 5C 7A 65 75 73 70 72 6F 5C` -> `2E 5C 00 00 00 00 00 00 00 00 00`

## Prevent creating file type associations in registry
`0x26DE`;
```
53 8B 5D 0C 8D 85 2C FF FF FF 50 FF 75 08 68 00 00 00 80 FF 15 4C 2C 40 00 53 E8 8F AB 02 00 59 40 50 53 6A 01 6A 00 FF B5 2C FF FF FF FF 15 50 2C 40 00 FF B5 2C FF FF FF FF 15 54 2C 40 00 8D 85 30 FF FF FF 50 53 68 00 00 00 80 FF 15 4C 2C 40 00 FF 75 10 E8 54 AB 02 00 59 40 50 FF 75 10 6A 01 6A 00 FF B5 30 FF FF FF FF 15 50 2C 40 00 FF B5 30 FF FF FF FF 15 54 2C 40 00 53 68 FA A0 44 00 8D 85 38 FF FF FF 50 FF 15 04 2C 40 00 8D 85 34 FF FF FF 50 8D 85 38 FF FF FF 50 68 00 00 00 80 FF 15 4C 2C 40 00 FF 75 14 FF 35 44 8D 45 00 68 34 94 45 00 68 EE A0 44 00 8D 85 38 FF FF FF 50 FF 15 04 2C 40 00 8D 85 38 FF FF FF 50 E8 DA AA 02 00 59 40 50 8D 85 38 FF FF FF 50 6A 01 6A 00 FF B5 34 FF FF FF FF 15 50 2C 40 00 FF B5 34 FF FF FF FF 15 54 2C 40 00 83 C4 20 5B
```
->
```
90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90
```

## Update version
Change `4.0.5` -> `4.1.1`
`0x495A7`: `30 2E 35` -> `31 2E 31`

## Update call to launch chm help file
Change `USER32.DLL WinHelpA` -> `SHELL32.DLL ShellExecuteA`
`0x2C76`: `68 E8 03 00 00 6A 01 68 BC A8 44 00 8B 45 FC FF 70 1C FF 15 D0 2B` -> `6A 01 6A 00 6A 00 68 BC A8 44 00 68 0A BB 44 00 6A 00 FF 15 14 2C`

## Update help file name
Change extension `hlp` -> `chm`
`0x496C4`: `68 6C 70` -> `63 68 6D`

# Open/Save Dialog Crash

## Original
```
004388C9 | 8B4D BC                  | mov ecx,dword ptr ss:[ebp-44]           |
004388CC | 8B01                     | mov eax,dword ptr ds:[ecx]              |
004388CE | FF50 78                  | call dword ptr ds:[eax+78]              |
004388D1 | EB 43                    | jmp zeuspro.438916                      |
```
## Patched
```
004388C9 | E9 66110100              | jmp zeuspro.449A34                      | Cave 1
004388CE | 90                       | nop                                     |
004388CF | 90                       | nop                                     |
004388D0 | 90                       | nop                                     |
004388D1 | 90                       | nop                                     |
004388D2 | 90                       | nop                                     |
```

## Original
```
004388D3 | 8B4D BC                  | mov ecx,dword ptr ss:[ebp-44]           |
004388D6 | 8B01                     | mov eax,dword ptr ds:[ecx]              |
004388D8 | FF50 74                  | call dword ptr ds:[eax+74]              |
004388DB | 8945 C0                  | mov dword ptr ss:[ebp-40],eax           |
004388DE | EB 36                    | jmp zeuspro.438916                      |
```
## Patched
```
004388D3 | E9 7D110100              | jmp zeuspro.449A55                      | Cave 2
004388D8 | 90                       | nop                                     |
004388D9 | 90                       | nop                                     |
004388DA | 90                       | nop                                     |
004388DB | 90                       | nop                                     |
004388DC | 90                       | nop                                     |
004388DD | 90                       | nop                                     |
004388DE | 90                       | nop                                     |
004388DF | 90                       | nop                                     |
```

## Original
```
004422D6 | 3B1D 688C4500            | cmp ebx,dword ptr ds:[458C68]           |
```
## Patched
```
004422D6 | E9 AA770000              | jmp zeuspro.449A85                      | Cave 3
004422DB | 90                       | nop                                     |
```

### Cave 1
```
00449A34 | 8B4D BC                  | mov ecx,dword ptr ss:[ebp-44]           |
00449A37 | 85C9                     | test ecx,ecx                            |
00449A39 | 74 05                    | je zeuspro.449A40                       |
00449A3B | 8B01                     | mov eax,dword ptr ds:[ecx]              |
00449A3D | FF50 78                  | call dword ptr ds:[eax+78]              |
00449A40 | E9 D1EEFEFF              | jmp zeuspro.438916                      |
```

### Cave 2;
```
00449A55 | 8B4D BC                  | mov ecx,dword ptr ss:[ebp-44]           |
00449A58 | 85C9                     | test ecx,ecx                            |
00449A5A | 74 0D                    | je zeuspro.449A69                       |
00449A5C | 8B01                     | mov eax,dword ptr ds:[ecx]              |
00449A5E | FF50 74                  | call dword ptr ds:[eax+74]              |
00449A61 | 8945 C0                  | mov dword ptr ss:[ebp-40],eax           |
00449A64 | E9 ADEEFEFF              | jmp zeuspro.438916                      |
00449A69 | C745 C0 00000000         | mov dword ptr ss:[ebp-40],0             |
00449A70 | E9 A1EEFEFF              | jmp zeuspro.438916                      |
```

### Cave 3;
```
00449A85 | 85F6                     | test esi,esi                            |
00449A87 | 0F84 BB88FFFF            | je zeuspro.442348                       |
00449A8D | 3B1D 688C4500            | cmp ebx,dword ptr ds:[458C68]           |
00449A93 | E9 4488FFFF              | jmp zeuspro.4422DC                      |
```

# Fix book card crash

## Original
```
00403111 | FF75 08                  | push dword ptr ss:[ebp+8]               |
00403114 | 68 34944500              | push zeuspro.459434                     |
00403119 | 68 74A04400              | push zeuspro.44A074                     |
0040311E | 8D85 18FEFFFF            | lea eax,dword ptr ss:[ebp-1E8]          |
```
## Patched
```
00403111 | E9 92690400              | jmp zeuspro.449AA8                      | Cave 4
00403116 | 90                       | nop                                     |
00403117 | 90                       | nop                                     |
00403118 | 90                       | nop                                     |
00403119 | 90                       | nop                                     |
0040311A | 90                       | nop                                     |
0040311B | 90                       | nop                                     |
0040311C | 90                       | nop                                     |
0040311D | 90                       | nop                                     |
0040311E | 90                       | nop                                     |
0040311F | 90                       | nop                                     |
00403120 | 90                       | nop                                     |
00403121 | 90                       | nop                                     |
00403122 | 90                       | nop                                     |
00403123 | 90                       | nop                                     |
```

## Original
```
0041643A | 8B8E 9C940000            | mov ecx,dword ptr ds:[esi+949C]         |
00416440 | 83C1 4C                  | add ecx,4C                              |
00416443 | 51                       | push ecx                                |
```
## Patched
```
0041643A | E9 9C360300              | jmp zeuspro.449ADB                      | Cave 5
0041643F | 90                       | nop                                     |
00416440 | 90                       | nop                                     |
00416441 | 90                       | nop                                     |
00416442 | 90                       | nop                                     |
00416443 | 90                       | nop                                     |
```

## Cave 4
```
00449AA8 | 8B45 08                  | mov eax,dword ptr ss:[ebp+8]            |
00449AAB | 85C0                     | test eax,eax                            |
00449AAD | 0F84 C396FBFF            | je zeuspro.403176                       |
00449AB3 | FF75 08                  | push dword ptr ss:[ebp+8]               |
00449AB6 | 68 34944500              | push zeuspro.459434                     |
00449ABB | 68 74A04400              | push zeuspro.44A074                     |
00449AC0 | 8D85 18FEFFFF            | lea eax,dword ptr ss:[ebp-1E8]          |
00449AC6 | E9 5996FBFF              | jmp zeuspro.403124                      |
```

## Cave 5
```
00449ADB | 8B8E 9C940000            | mov ecx,dword ptr ds:[esi+949C]         |
00449AE1 | 85C9                     | test ecx,ecx                            |
00449AE3 | 74 03                    | je zeuspro.449AE8                       |
00449AE5 | 83C1 4C                  | add ecx,4C                              |
00449AE8 | 51                       | push ecx                                |
00449AE9 | E9 56C9FCFF              | jmp zeuspro.416444                      |
```
