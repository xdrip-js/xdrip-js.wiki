## Comparing mac smp to edison (mac first, edison second)

  Security request rx:
```
0b 01
0b 01
```
  Pairing request tx (19 s later):
```
01 04 00 05 10 03 03
01 04 00 01 10 00 01
```
  Pairing response rx:
```
02 03 00 01 10 02 01
02 03 00 01 10 00 01
```
  Pairing confirm tx:
```
03 7f c3 94 ee d6 6c a5 f4 76 bd 32 1d df d5 31 01
03 7a 2b 60 64 dd cd 0d 8b a6 fd 5a 04 2d 14 80 8e
```
  Pairing confirm rx:
```
03 5a 9f a3 65 14 ea ec 6f 2b ab 8a 52 df ca a8 f2
03 7f 5e c7 c3 3e f7 6d 6c fb 9c 8a c1 85 a2 3b ef
```
  Pairing random tx:
```
04 30 6e 93 ac fd 73 69 26 ba 61 91 cd 5a 3f 96 c5
04 cf 04 13 21 c4 c5 64 b1 fb 3b 6c bb a2 85 82 23
```
  Pairing random rx:
```
04 6a b4 e2 09 47 e2 d6 f5 7b 77 b1 1d 19 2c d2 a3
04 7d fb db 9a 89 17 f5 8b 66 ef 42 ce cd 84 f1 5e
```
  Encryption information rx:
```
06 4f 70 8c e5 6a 27 db 18 88 5a ce ec 8b d6 8a 5b
06 f2 9b e8 79 26 bb 2c fa 07 f0 5f d2 3a 00 be bf
```
  Master identification rx:
```
07 54 44 bc 8d d4 9b 61 7d 4f fd
07 d2 4c 53 d9 5c 15 e1 57 ff 57
```
  Identity information tx:
```
08 60 d8 59 77 0a a5 2d 56 0f ca 2e 8d 09 22 a4 4e
```
  Identity address information tx:
```
09 00 97 09 9d 01 b3 c4
```