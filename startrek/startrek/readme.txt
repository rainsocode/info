STARTREK

https://www.waveguide.se/?article=some-6800-programs からSTAR TREKをもらってきた。
動かし方

*L 
S90E1AC0533F2028592D4E293A2004E24F52204C4F4E472052414E47452053454E534F529F  <- COPY AND PASTE startrek.s19
*0 
*3 
*0 
*0 
*0 
*0 
*F 
*C 
 
*M  
*M 1F48
*1F48 64  01
*1F49 76  00
*1F4A 00  
*G 

- - - -   S T A R   T R E K   - - - -      VERSION 1.2
SHORT OR LONG GAME? (S-L): 
STARBASE IN QUADRANT: 6-5
ENTER YOUR 3 LETTER ABORT PASSWORD: 

------

そのままではいろいろ問題があったけど、
いろいろ変えてみたけど、結局以下のようにした。


:
:
*
* STORAGE AREAS
*
 ORG $0        <--- ORG $20 を変更
STPSFL RMB 1
BASEX RMB 1
BASEY RMB 1
BASESX RMB 1
:
:
SHUTLY RMB 1
QUDMAP RMB 64
COMMAP RMB 64 MUST FOLLOW QUDMAP IMMEDIATELY
SECMAP RMB 16 PACKED SECTOR (64*2 BITS) 00=., 01=*, 10=K, 11=B
STUF RMB 4 SEED FOR RANDOM FUNCTION
*
* PROGRAM ENTRY
*
 ORG $0100     <--- ORG $200 を変更
 JMP STRTRK
:
:

------

https://www.waveguide.se/?article=some-6800-programs からSTAR TREKをもらってきた。
直したとこ

・OUTCH EQU $E1D1
　INCH EQU $E1AC
　CONTRL EQU $E0D0

・ORG $0100
　QUDMAP RMB 64
　COMMAP RMB 64 MUST FOLLOW QUDMAP IMMEDIATELY
　SECMAP RMB 16 PACKED SECTOR (64*2 BITS) 00=., 01=*, 10=K, 11=B
　<-- 256バイト境界をまたいでいるのがよくなかった

・コンパイルはThe IBM PC 6800/01/04/05/09/11 cross assemblersで行った。

STARTREK.SをLコマンドで読ませたあと、以下の操作

ROMがMIKBUG.HEXのとき用
*M 1F48
*1F48 00  02
*1F49 00  00
*1F4A 00  
*G 

ROMがMIKBUG7F.HEXのとき用
*M 7F48
*7F48 00  02
*7F49 00  00
*7F4A 00  
*G 

- - - -   S T A R   T R E K   - - - -      VERSION 1.2
SHORT OR LONG GAME? (S-L): 

