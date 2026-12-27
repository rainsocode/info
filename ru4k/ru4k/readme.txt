ROBERT UITERWYK'S 4K BASIC
INTERFACE AGE VOL.2 ISSUE 6, MAY 1977
https://archive.org/details/Interface_Age_vol02I06_1977_May/page/n37/mode/2up
https://archive.org/details/197707InterfaceAge/page/n37/mode/2up

RU4K.txt ... original program data, readable by MikBUG M command
patch.txt ... Patches to run on SBC6800, also readable by MikBUG M command
See https://www.seeedstudio.com/SBC6800-g-1078968 about SBC6800.

To make it run on SBC6800 with MikBUG
1st Have SBC6800 read RUN4K.txt
2nd Have SBC6800 read patch.txt
3rd Type G command


About RND(X)'s specification
X=0   generate random number from previous result number
X~=0  generate random number from X
in initial condition with 0-cleared memory $0069-$006D,
RND(0) returns 0

READY
#PRINT RND(0)
0

READY
#PRINT RND(1)
0.31654729

READY
#PRINT RND(0)
0.65330508

READY
#

but such a case only happens with emulator


About SAVE LOAD APPEND command
use "binary" translation mode of terminal


To correct character, type ctrl-O
To abort input a line, type ctrl-X


Followings are Partially disassembled list
for making patch.txt

0044  00 0A    MEMEND -> 1EFF
patch: M0044 1E FF 


0100 7E 08 0E       JMP 080E
0103 7E 08 15       JMP 0815:READY

07F8 CE 12 00  07F8 LDX #1200
07FB DF 2E          STX 002E
07FD DF 2A          STX 002A
07FF DF 46          STX 0046
0801 4F             CLRA
0802 97 32          STAA 0032
0804 97 33          STAA 0033
0806 97 40          STAA 0040
0808 CE 10 7B       LDX #107B
080B DF 67          STX 0067
080D 39             RTS

080E 8E A0 45  080E LDS #A045 -> #1F45
0811 8D E5          BSR E5:07F8
0813 20 61          BRA 61:0876

patch: M080F 1F 45 


0876 DE 2E     0876 LDX 002E
0878 DF 3C          STX 003C
087A DF 36          STX 0036
087C CE 00 75       LDX #0075
087F DF 65          STX 0065
0881 CE 11 80       LDX #1180
0884 DF 5F          STX 5F
0886 DE 2A          LDX 2A
0888 DF 46          STX 46
088A 4F             CLRA
088B 09             DEX
088C 08        088C INX
088D A7 00          STA X
088F 9C 44          CPX 44:MEMEND ... Check if X=MEMEND
0891 27 07          BEQ 07:089A
0893 A6 00          LDA A X
0895 27 F5          BEQ F5:088C ... RAM not exist
0897 09             DEX
0898 DF 44          STX 44:MEMEND
089A 7E 0A 10  089A JMP 0A10


0272 7E E0 BF          JMP E0BF:OUT2H
0275 7E E0 C8          JMP E0C8:OUT4HS
0278 8D 09     OUTCH   BSR 09:BREAK
027A 7E E1 D1          JMP E1D1:OUTEEE
027D BD E1 AC  INCH    JSR E1AC:INEEE
0280 36                PSH A
0281 20 08             BRA 08:BREAK0
0283 36        BREAK   PSH A
0284 B6 80 04          LDA A 8004
       -> BD 11 30  JSR BPATCH ... change to jump to patch.
0287 2B 09             BMI 09:0290:BREAK1
       -> 24 09     BCC 09:0290:BREAK1 .. change to check C-flag
0289 8D F2             BSR F2:INCH
028B 81 03     BREAK0  CMP A #03
028D 26 03             BNE 03:BREAK1
028F 7E 08 15          JMP 0815:READY
0292 32        BREAK1  PUL A
0293 39                RTS

patch: M0284 BD 11 30 
patch: M0287 24 09 

See also
https://deramp.com/swtpc.com/NewsLetter2/NewsLetter2.pdf


080E 8E A0 45          LDS #A045 -> #1F45
0811 8D E5             BSR E5
0813 20 61             BRA 61

0815 8E A0 45  READY   LDS #A045 -> #1F45
0818 CD A0 7F          LDX #A07F -> #1F7F
081B DF 3A             STX 003A
081D 7F 00 85          CLR 0085

0840 BD 07 B7
0843 EE 00
0845 6E 00
0847 8E A0 45  LDS #A045 -> #1F45
084A BD 02 A2
084D CE 02 13 

08F1 CE 0A 10     LDX #0A10 ... return address from MikBUG
08F4 FF A0 46     STX A046 -> 1F46 ... the value at 1F46 will be set to PC
08F7 8E A0 40     LDS #A040 -> #1F40 ... when the RTI is executed
08FA BF A0 08     STS A008 -> 1F08
08FD 7E E0 E3     JMP E0E3:CONTRL

patch: M080F 1F 45 
patch: M0816 1F 45 
patch: M0819 1F 7F 
patch: M0848 1F 45 
patch: M08F5 1F 46 
patch: M08F8 1F 40 
patch: M08FB 1F 08 

0CC2 8E A0 45    LDS #A045 -> #1F45
0CC5 20 16       BRA 16

patch: M0CC3 1F 45 


<patch - set at 1130>
do not hope to conflict with anything else
1130  B6 80 18  BPATCH  LDA A 8018:ACIACS
1133  47                ASR A
1134  39                RTS

patch: M1130 B6 80 18 47 39 



0531 BD 02 B4    JSR 02B4
0534 BD 04 60    JSR 0460
0537 36          PSHA
0538 37          PSHB
0539 C6 06       LDAB #06
053B 86 99       LDAA #99
053D A0 00       SUBA X


02AC 0D
02AD 0A
02AE 15 -> 1E ... avoid extra chars to be printed after crlf
02AF FF
02B0 FF
02B1 FF
02B2 FF
02B3 1E

patch:
M02AE 1E 


CRLF would be typed if space char exists after 50th column
0D0F 32 PULA -> A:20
0D10 37 PSHB B:00
0D11 D6 LDAB 40 B:00 D:30 -> B:30 N:0 Z:0 V:0 ..... 0040 PRCNT
0D13 5C INCB B:30 -> B:31 N:0 Z:0 V:0
0D14 C1 CMPB #30 B:31 -> B:31 N:0 Z:0 V:0 C:0 ... never CRLF if column<#30
0D16 23 BLS 0C Z:0 C:0 -> PC:0D00
0D18 C1 CMPB #3F B:31 -> B:31 N:1 Z:0 V:0 C:1 ..... #3F -> #50 ... CRLF if column=#50
0D1A 27 BEQ 04 Z:0 -> PC:0D04
0D1C 81 CMPA #20 A:20 -> N:0 Z:1 V:0 C:0 ..... #20 -> #00 ... don't CRLF with space char
0D1E 26 BNE 04 Z:1 -> PC:0D08
0D20 BD JSR 02A0 -> PC:02A0 ..... crlf

patch:
M0D19 50 
M0D1D 00 


01F7  13      -> 0x00 ... would be typed with READY
01F8  14      -> 0x00
01F9  0D  cr
01FA  0A  lf
01FB  15      -> 0x00
01FC  52  R
01FD  45  E
01FE  41  A
01FF  44  D
0200  59  Y
0201  1E  end mark
0202  20  space
0203  44  D
0204  45  E
0205  4C  L
0206  1E  end mark

0207  10      -> 0x00 ... would be typed with LIST
0208  16      -> 0x00
0209  1E  end mark
020A  52  R
020B  45  E
020C  2D  -
020D  45  E
020E  4E  N
020F  54  T
0210  45  E
0211  52  R
0212  1E  end mark
0213  45  E
0214  52  R
0215  52  R
0216  4F  O

patch: M01F7 00 00 
       M01FB 00 
       M0207 00 00 


