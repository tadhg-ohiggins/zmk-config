# Keyboard configuration base
<!-- !ep{type: tangle; }! -->
<!-- !mdtangle{nosourceline: true; }! -->

## Overview

## ZMK

### ZMK build process

1.  Push latest to GitHub repository; this will trigger a build of the `firmware.zip` artifact
2.  Download the zipfile (I am currently doing this via the browser)
3.  Unzip it onto the machine the keyboard is connected to
4.  Boot the left half into USB storage mode (either by double-clicking the reset button or by using some combination set to emit `&bootloader`)
5.  Copy the left `.UF2` file onto the USB storage mount (renaming the file is not necessary) (this will reboot the left half)
6.  If there is a config change in addition to a keymap change, do the last two steps again with the right half

### ZMK keymap

#### Layer 0

| LCol 1        | LCol 2    | LCol 3  | LCol 4   | LCol 5      | LCol 6          | RCol 1        | RCol 2      | RCol 3    | RCol 4  | RCol 5       | RCol 6        |
| ------------- | --------- | ------- | -------- | ----------- | --------------- | ------------- | ----------- | --------- | ------- | ------------ | ------------- |
| &kp TAB       | &kp Q     | &kp W   | &kp E    | &kp R       | &kp T           | &kp Y         | &kp U       | &kp I     | &kp O   | &kp P        | &kp BSPC      |
| &mt LCTRL ESC | &mt F14 A | &lt 2 S | &lt 4 D  | &mt LGUI F  | &mt LALT G      | &mt RALT H    | &mt RGUI J  | &lt 4 K   | &lt 2 L | &mt F13 SEMI | &mt RCTRL SQT |
| &kp LSHFT     | &kp Z     | &kp X   | &kp C    | &kp V       | &kp B           | &kp N         | &kp M       | &kp COMMA | &kp DOT | &kp FSLH     | &kp RSHFT     |
| —             | —         | —       | &kp LGUI | &lt 1 COLON | &mt LSHFT SPACE | &mt LSHFT RET | &lt 2 LC(A) | &kp RALT  | —       | —            | —             |

<!--endlayer0-->

#### Layer 1: basic numeric

| LCol 1        | LCol 2   | LCol 3   | LCol 4   | LCol 5    | LCol 6    | RCol 1    | RCol 2 | RCol 3   | RCol 4 | RCol 5       | RCol 6    |
| ------------- | -------- | -------- | -------- | --------- | --------- | --------- | ------ | -------- | ------ | ------------ | --------- |
| &kp LG(GRAVE) | &kp N1   | &kp N2   | &kp N3   | &kp N4    | &kp N5    | &kp N6    | &kp N7 | &kp N8   | &kp N9 | &kp N0       | &kp BSPC  |
| &kp LCTRL     | &kp LEFT | &kp DOWN | &kp UP   | &kp RIGHT | &kp PG_UP | &kp MINUS | &kp N4 | &kp N5   | &kp N6 | &kp ASTERISK | &kp EQUAL |
| &kp LSHFT     | &trans   | &trans   | &kp HOME | &kp END   | &kp PG_DN | &kp PLUS  | &kp N1 | &kp N2   | &kp N3 | &kp SLASH    | &kp BSLH  |
| —             | —        | —        | &kp LGUI | &trans    | &kp SPACE | &kp RET   | &mo 3  | &kp RALT | —      | —            | —         |

<!--endlayer1-->

#### Layer 2: symbols

| LCol 1    | LCol 2       | LCol 3           | LCol 4   | LCol 5   | LCol 6     | RCol 1    | RCol 2    | RCol 3       | RCol 4        | RCol 5            | RCol 6   |
| --------- | ------------ | ---------------- | -------- | -------- | ---------- | --------- | --------- | ------------ | ------------- | ----------------- | -------- |
| &kp TAB   | &kp EXCL     | &kp AT           | &kp HASH | &kp DLLR | &kp PRCNT  | &kp CARET | &kp AMPS  | &kp STAR     | &kp PLUS      | &kp TILDE         | &kp DEL  |
| &kp LCTRL | &kp LA(LBKT) | &kp LS(LA(LBKT)) | &kp LPAR | &kp RPAR | &kp GRAVE  | &kp MINUS | &kp UNDER | &kp EQUAL    | &kp LA(MINUS) | &kp LS(LA(MINUS)) | &kp SQT  |
| &kp LSHFT | &kp LBKT     | &kp RBKT         | &kp LBRC | &kp RBRC | &kp LA(N8) | &kp BSLH  | &kp PIPE  | &kp LA(SEMI) | &kp LA(BSLH)  | &kp LS(LA(BSLH))  | &kp BSLH |
| —         | —            | —                | &kp LGUI | &trans   | &kp SPACE  | &kp RET   | &mo 3     | &kp RALT     | —             | —                 | —        |

<!--endlayer2-->

#### Layer 3: control

| LCol 1      | LCol 2 | LCol 3 | LCol 4 | LCol 5 | LCol 6 | RCol 1 | RCol 2 | RCol 3 | RCol 4 | RCol 5 | RCol 6     |
| ----------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ---------- |
| &bootloader | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &sys_reset |
| &none       | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none      |
| &none       | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none      |
| —           | —      | —      | &trans | &trans | &trans | &trans | &trans | &trans | —      | —      | —          |

<!--endlayer3-->

#### Layer 4: numeric extra

| LCol 1    | LCol 2          | LCol 3          | LCol 4        | LCol 5    | LCol 6    | RCol 1    | RCol 2 | RCol 3 | RCol 4 | RCol 5    | RCol 6   |
| --------- | --------------- | --------------- | ------------- | --------- | --------- | --------- | ------ | ------ | ------ | --------- | -------- |
| &kp TAB   | &kp LS(LA(F18)) | &kp LA(N5)      | &kp HASH      | &kp DLLR  | &kp PRCNT | &kp N0    | &kp N7 | &kp N8 | &kp N9 | &kp N0    | &kp BSPC |
| &kp LCTRL | &kp LPAR        | &kp RPAR        | &kp LA(MINUS) | &kp UNDER | &kp STAR  | &kp MINUS | &kp N4 | &kp N5 | &kp N6 | &kp SEMI  | &kp SQT  |
| &kp LSHFT | &kp LS(LA(F17)) | &kp LS(LA(F19)) | &kp EQUAL     | &kp COMMA | &kp DOT   | &kp PLUS  | &kp N1 | &kp N2 | &kp N3 | &kp SLASH | &kp BSLH |
| —         | —               | —               | &trans        | &trans    | &trans    | &trans    | &trans | &trans | —      | —         | —        |

<!--endlayer4-->

```python {cognum=1}
from tadhg_stdutils import Piper as P, lconcat, lmap, splitgetfirst, splitgetlast, load_text, mdtabletodictfromfile
from sharper_quill import tablemaker

def build_layer(header, ending, label):
    mdtableraw = P(SOURCEFILE) | (
        load_text,
        splitgetfirst(sep=f"\n\n{ending}\n"),
        splitgetlast(sep=f"\n\n{header}\n\n"),
    )
    entries = mdtabletodictfromfile(SOURCEFILE, header)
    maxlen = max(lconcat([lmap(len, list(row.values())) for row in entries]))
    outputter = lambda s: " " if s == "—" else s.ljust(maxlen)
    for line in mdtableraw.splitlines():
        cog.outl(f"// {line}")
    cog.outl("")
    cog.outl(f"{label} {{")
    cog.outl("bindings = <")
    for i, row in enumerate(entries):
        sofar = ""
        for col, val in row.items():
            cell = outputter(val)
            sofar = f"{sofar}{cell}"
            cog.out(outputter(val))

            if col == "LCol 6":
                cog.out("     ")
                if i == 3:
                    cog.out(" " * len(sofar))
            cog.out(" ")
        cog.out("\n")

    cog.outl(">;")
    cog.outl("};")
    cog.outl("")


# mdtableraw = P(SOURCEFILE) | (
#     load_text,
#     splitgetfirst(sep="\n\n```python {cognum=1}\n"),
#     splitgetlast(sep="\n\n#### Layer 0\n\n"),
# )
# entries = mdtabletodictfromfile(SOURCEFILE, "#### Layer 0")
# maxlen = max(lconcat([lmap(len, list(row.values())) for row in entries]))
# outputter = lambda s: " " if s == "—" else s.ljust(maxlen)

cog.outl("```c {filename=config/corne.keymap}")
build_layer("#### Layer 0", "<!--endlayer0-->", "default_layer")
build_layer("#### Layer 1: basic numeric", "<!--endlayer1-->", "basic_numeric_layer_1")
build_layer("#### Layer 2: symbols", "<!--endlayer2-->", "symbol_layer_2")
build_layer("#### Layer 3: control", "<!--endlayer3-->", "control_layer_3")
build_layer("#### Layer 4: numeric extra", "<!--endlayer4-->", "numeric_extra_layer_3")
cog.outl("```")
```


#### ZMK output

```c {filename=config/corne.keymap}
/*
 * Copyright (c) 2020 The ZMK Contributors
 *
 * SPDX-License-Identifier: MIT
 */

#include <behaviors.dtsi>
#include <dt-bindings/zmk/keys.h>
#include <dt-bindings/zmk/bt.h>
#include <dt-bindings/zmk/bt.h>
#include "includes/settings.dtsi"

/ {
        keymap {
                compatible = "zmk,keymap";
```

<!--cog1start-->
```c {filename=config/corne.keymap}
// | LCol 1        | LCol 2    | LCol 3  | LCol 4   | LCol 5      | LCol 6          | RCol 1        | RCol 2      | RCol 3    | RCol 4  | RCol 5       | RCol 6        |
// | ------------- | --------- | ------- | -------- | ----------- | --------------- | ------------- | ----------- | --------- | ------- | ------------ | ------------- |
// | &kp TAB       | &kp Q     | &kp W   | &kp E    | &kp R       | &kp T           | &kp Y         | &kp U       | &kp I     | &kp O   | &kp P        | &kp BSPC      |
// | &mt LCTRL ESC | &mt F14 A | &lt 2 S | &lt 4 D  | &mt LGUI F  | &mt LALT G      | &mt RALT H    | &mt RGUI J  | &lt 4 K   | &lt 2 L | &mt F13 SEMI | &mt RCTRL SQT |
// | &kp LSHFT     | &kp Z     | &kp X   | &kp C    | &kp V       | &kp B           | &kp N         | &kp M       | &kp COMMA | &kp DOT | &kp FSLH     | &kp RSHFT     |
// | —             | —         | —       | &kp LGUI | &lt 1 COLON | &mt LSHFT SPACE | &mt LSHFT RET | &lt 2 LC(A) | &kp RALT  | —       | —            | —             |

default_layer {
bindings = <
&kp TAB         &kp Q           &kp W           &kp E           &kp R           &kp T                &kp Y           &kp U           &kp I           &kp O           &kp P           &kp BSPC        
&mt LCTRL ESC   &mt F14 A       &lt 2 S         &lt 4 D         &mt LGUI F      &mt LALT G           &mt RALT H      &mt RGUI J      &lt 4 K         &lt 2 L         &mt F13 SEMI    &mt RCTRL SQT   
&kp LSHFT       &kp Z           &kp X           &kp C           &kp V           &kp B                &kp N           &kp M           &kp COMMA       &kp DOT         &kp FSLH        &kp RSHFT       
      &kp LGUI        &lt 1 COLON     &mt LSHFT SPACE                                                      &mt LSHFT RET   &lt 2 LC(A)     &kp RALT              
>;
};

// | LCol 1        | LCol 2   | LCol 3   | LCol 4   | LCol 5    | LCol 6    | RCol 1    | RCol 2 | RCol 3   | RCol 4 | RCol 5       | RCol 6    |
// | ------------- | -------- | -------- | -------- | --------- | --------- | --------- | ------ | -------- | ------ | ------------ | --------- |
// | &kp LG(GRAVE) | &kp N1   | &kp N2   | &kp N3   | &kp N4    | &kp N5    | &kp N6    | &kp N7 | &kp N8   | &kp N9 | &kp N0       | &kp BSPC  |
// | &kp LCTRL     | &kp LEFT | &kp DOWN | &kp UP   | &kp RIGHT | &kp PG_UP | &kp MINUS | &kp N4 | &kp N5   | &kp N6 | &kp ASTERISK | &kp EQUAL |
// | &kp LSHFT     | &trans   | &trans   | &kp HOME | &kp END   | &kp PG_DN | &kp PLUS  | &kp N1 | &kp N2   | &kp N3 | &kp SLASH    | &kp BSLH  |
// | —             | —        | —        | &kp LGUI | &trans    | &kp SPACE | &kp RET   | &mo 3  | &kp RALT | —      | —            | —         |

basic_numeric_layer_1 {
bindings = <
&kp LG(GRAVE) &kp N1        &kp N2        &kp N3        &kp N4        &kp N5             &kp N6        &kp N7        &kp N8        &kp N9        &kp N0        &kp BSPC      
&kp LCTRL     &kp LEFT      &kp DOWN      &kp UP        &kp RIGHT     &kp PG_UP          &kp MINUS     &kp N4        &kp N5        &kp N6        &kp ASTERISK  &kp EQUAL     
&kp LSHFT     &trans        &trans        &kp HOME      &kp END       &kp PG_DN          &kp PLUS      &kp N1        &kp N2        &kp N3        &kp SLASH     &kp BSLH      
      &kp LGUI      &trans        &kp SPACE                                                    &kp RET       &mo 3         &kp RALT            
>;
};

// | LCol 1    | LCol 2       | LCol 3           | LCol 4   | LCol 5   | LCol 6     | RCol 1    | RCol 2    | RCol 3       | RCol 4        | RCol 5            | RCol 6   |
// | --------- | ------------ | ---------------- | -------- | -------- | ---------- | --------- | --------- | ------------ | ------------- | ----------------- | -------- |
// | &kp TAB   | &kp EXCL     | &kp AT           | &kp HASH | &kp DLLR | &kp PRCNT  | &kp CARET | &kp AMPS  | &kp STAR     | &kp PLUS      | &kp TILDE         | &kp DEL  |
// | &kp LCTRL | &kp LA(LBKT) | &kp LS(LA(LBKT)) | &kp LPAR | &kp RPAR | &kp GRAVE  | &kp MINUS | &kp UNDER | &kp EQUAL    | &kp LA(MINUS) | &kp LS(LA(MINUS)) | &kp SQT  |
// | &kp LSHFT | &kp LBKT     | &kp RBKT         | &kp LBRC | &kp RBRC | &kp LA(N8) | &kp BSLH  | &kp PIPE  | &kp LA(SEMI) | &kp LA(BSLH)  | &kp LS(LA(BSLH))  | &kp BSLH |
// | —         | —            | —                | &kp LGUI | &trans   | &kp SPACE  | &kp RET   | &mo 3     | &kp RALT     | —             | —                 | —        |

symbol_layer_2 {
bindings = <
&kp TAB           &kp EXCL          &kp AT            &kp HASH          &kp DLLR          &kp PRCNT              &kp CARET         &kp AMPS          &kp STAR          &kp PLUS          &kp TILDE         &kp DEL           
&kp LCTRL         &kp LA(LBKT)      &kp LS(LA(LBKT))  &kp LPAR          &kp RPAR          &kp GRAVE              &kp MINUS         &kp UNDER         &kp EQUAL         &kp LA(MINUS)     &kp LS(LA(MINUS)) &kp SQT           
&kp LSHFT         &kp LBKT          &kp RBKT          &kp LBRC          &kp RBRC          &kp LA(N8)             &kp BSLH          &kp PIPE          &kp LA(SEMI)      &kp LA(BSLH)      &kp LS(LA(BSLH))  &kp BSLH          
      &kp LGUI          &trans            &kp SPACE                                                                    &kp RET           &mo 3             &kp RALT                
>;
};

// | LCol 1      | LCol 2 | LCol 3 | LCol 4 | LCol 5 | LCol 6 | RCol 1 | RCol 2 | RCol 3 | RCol 4 | RCol 5 | RCol 6     |
// | ----------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ---------- |
// | &bootloader | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &sys_reset |
// | &none       | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none      |
// | &none       | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none  | &none      |
// | —           | —      | —      | &trans | &trans | &trans | &trans | &trans | &trans | —      | —      | —          |

control_layer_3 {
bindings = <
&bootloader &none       &none       &none       &none       &none            &none       &none       &none       &none       &none       &sys_reset  
&none       &none       &none       &none       &none       &none            &none       &none       &none       &none       &none       &none       
&none       &none       &none       &none       &none       &none            &none       &none       &none       &none       &none       &none       
      &trans      &trans      &trans                                               &trans      &trans      &trans            
>;
};

// | LCol 1    | LCol 2          | LCol 3          | LCol 4        | LCol 5    | LCol 6    | RCol 1    | RCol 2 | RCol 3 | RCol 4 | RCol 5    | RCol 6   |
// | --------- | --------------- | --------------- | ------------- | --------- | --------- | --------- | ------ | ------ | ------ | --------- | -------- |
// | &kp TAB   | &kp LS(LA(F18)) | &kp LA(N5)      | &kp HASH      | &kp DLLR  | &kp PRCNT | &kp N0    | &kp N7 | &kp N8 | &kp N9 | &kp N0    | &kp BSPC |
// | &kp LCTRL | &kp LPAR        | &kp RPAR        | &kp LA(MINUS) | &kp UNDER | &kp STAR  | &kp MINUS | &kp N4 | &kp N5 | &kp N6 | &kp SEMI  | &kp SQT  |
// | &kp LSHFT | &kp LS(LA(F17)) | &kp LS(LA(F19)) | &kp EQUAL     | &kp COMMA | &kp DOT   | &kp PLUS  | &kp N1 | &kp N2 | &kp N3 | &kp SLASH | &kp BSLH |
// | —         | —               | —               | &trans        | &trans    | &trans    | &trans    | &trans | &trans | —      | —         | —        |

numeric_extra_layer_3 {
bindings = <
&kp TAB         &kp LS(LA(F18)) &kp LA(N5)      &kp HASH        &kp DLLR        &kp PRCNT            &kp N0          &kp N7          &kp N8          &kp N9          &kp N0          &kp BSPC        
&kp LCTRL       &kp LPAR        &kp RPAR        &kp LA(MINUS)   &kp UNDER       &kp STAR             &kp MINUS       &kp N4          &kp N5          &kp N6          &kp SEMI        &kp SQT         
&kp LSHFT       &kp LS(LA(F17)) &kp LS(LA(F19)) &kp EQUAL       &kp COMMA       &kp DOT              &kp PLUS        &kp N1          &kp N2          &kp N3          &kp SLASH       &kp BSLH        
      &trans          &trans          &trans                                                               &trans          &trans          &trans                
>;
};

```
<!--cog1end-->
                default_layer {
// -----------------------------------------------------------------------------------------
// |  TAB |  Q  |  W  |  E  |  R  |  T  |   |  Y  |  U   |  I  |  O  |  P  | BKSP  |
// | CTRL |  A  |  S  |  D  |  F  |  G  |   |  H  |  J   |  K  |  L  |  ;  |  '    |
// | SHFT |  Z  |  X  |  C  |  V  |  B  |   |  N  |  M   |  ,  |  .  |  /  | RSHFT |
//                    | GUI | LWR | SPC |   | ENT | RSE  | ALT |
                        bindings = <
   &kp TAB   &kp Q &kp W &kp E &kp R &kp T   &kp Y &kp U  &kp I     &kp O   &kp P    &kp BSPC
   &kp LCTRL &kp A &kp S &kp D &kp F &kp G   &kp H &kp J  &kp K     &kp L   &kp SEMI &kp SQT
   &kp LSHFT &kp Z &kp X &kp C &kp V &kp B   &kp N &kp M  &kp COMMA &kp DOT &kp FSLH &kp RSHFT
                  &kp LGUI &mo 1 &kp SPACE   &kp RET &mo 2 &kp RALT
                        >;
                };
                lower_layer {
// -----------------------------------------------------------------------------------------
// |  TAB |  1  |  2  |  3  |  4  |  5  |   |  6  |  7  |  8  |  9  |  0  | BKSP |
// | BTCLR| BT1 | BT2 | BT3 | BT4 | BT5 |   | LFT | DWN |  UP | RGT |     |      |
// | SHFT |     |     |     |     |     |   |     |     |     |     |     | RBT  |
//                    | GUI |     | SPC |   | ENT |     | ALT |
                        bindings = <
   &kp TAB    &kp N1       &kp N2       &kp N3       &kp N4       &kp N5         &kp N6   &kp N7   &kp N8 &kp N9    &kp N0 &kp BSPC
   &bt BT_CLR &bt BT_SEL 0 &bt BT_SEL 1 &bt BT_SEL 2 &bt BT_SEL 3 &bt BT_SEL 4   &kp LEFT &kp DOWN &kp UP &kp RIGHT &trans &trans
   &kp LSHFT  &trans       &trans       &trans       &trans       &trans         &trans   &trans   &trans &trans    &trans &bootloader
                                    &kp LGUI     &trans       &kp SPACE      &kp RET  &trans   &kp RALT
                        >;
                };
                raise_layer {
// -----------------------------------------------------------------------------------------
// |  TAB |  !  |  @  |  #  |  $  |  %  |   |  ^  |  &  |  *  |  (  |  )  | BKSP |
// | CTRL |     |     |     |     |     |   |  -  |  =  |  [  |  ]  |  \  |  `   |
// | SHFT |     |     |     |     |     |   |  _  |  +  |  {  |  }  | "|" |  ~   |
//                    | GUI |     | SPC |   | ENT |     | ALT |
                        bindings = <
   &kp  TAB  &kp EXCL &kp AT &kp HASH &kp DLLR &kp PRCNT   &kp CARET &kp AMPS  &kp KP_MULTIPLY &kp LPAR &kp RPAR &kp BSPC
   &kp LCTRL &trans   &trans &trans   &trans   &trans      &kp MINUS &kp EQUAL &kp LBKT        &kp RBKT &kp BSLH &kp GRAVE
   &kp LSHFT &trans   &trans &trans   &trans   &trans      &kp UNDER &kp PLUS  &kp LBRC        &kp RBRC &kp PIPE &kp TILDE
                             &kp LGUI &trans   &kp SPACE   &kp RET   &trans    &kp RALT
                        >;
                };

```c {filename=config/corne.keymap}
        };
};
```

### ZMK Settings

```c {filename=config/includes/settings.dtsi}
&mt {
  flavor = "tap-preferred";
  tapping-term-ms = <200>;
};

&lt {  // layer-tap config
  flavor = "tap-preferred";
  tapping-term-ms = <200>;
  quick-tap-ms = <175>;
};
```

### ZMK CLI installation

```sh {.notangle}
pip install zmk
zmk config user.home "~/vcs/zmk-config"
zmk keyboard add
;# I selectd corne and nice_nano_v2
```

### ZMK `build.yaml`

```yaml {filename=build.yaml}
 # This file generates the GitHub Actions matrix
 # For simple board + shield combinations, add them
 # to the top level board and shield arrays, for more
 # control, add individual board + shield combinations to
 # the `include` property, e.g:
 #
 # board: [ "nice_nano_v2" ]
 # shield: [ "corne_left", "corne_right" ]
 # include:
 #   - board: bdn9_rev2
 #   - board: nice_nano_v2
 #     shield: reviung41
 #

---
include:
  - board: nice_nano_v2
    shield: corne_left
  - board: nice_nano_v2
    shield: corne_right
```

### ZML `config/west.yml`

Per [this post](https://zmk.dev/blog/2025/06/20/pinned-zmk), I need to change `revision`; Seth suggests `v0.3`.

```yaml {filename=config/west.yml}
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: v0.3
      import: app/west.yml
  self:
    path: config
```

### ZMK `.github/workflows/build.yml`

The same post states that I need to change the `.github/workflows/build.yml` file:

```yaml {filename=.github/workflows/build.yml}
name: Build ZMK firmware
on: [push, pull_request, workflow_dispatch]

jobs:
  build:
    uses: zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3
```


## tmake

```sh {.notangle}

tmake:

cd %%%vim_tmux_send_filedir%%%
mdtangle %%%vim_tmux_send_filepath%%%

for FNAME in *.tangle.md
    mdtangle "${FNAME}"
cd ..
python ./doctestrunner.py
pylint .
flake8 .

```

## EPMetadata

:Identifier: [00TQMD37]  
:Tags: []  
:Title: [Keyboard configuration base]  
:Format: [Markdown]  
:Originalformat: [Markdown]  
:Created: [2026-12-25]  
:Modified: []  
:Related: []  
