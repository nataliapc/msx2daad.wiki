[[Go back to Index|Home]]

***

## About DRC

[**DRC**](https://github.com/daad-adventure-writer/DRC/wiki) is the new **DAAD** compiler. **DRC** stands for *"DAAD Reborn Compiler"* and it has two parts:

- **DRF:** The front-end, which takes a ***.DSF*** file (**D**AAD **S**ource **F**ile), a format very similar to the original ***.SCE*** but not the same, and generates a **.json** file which contains all the information of the game.

- **DRB:** The back-end, which takes the **.json** file and generates the **.DDB** file.

You can download it and get more info about from:  
https://github.com/daad-adventure-writer/DRC/wiki

## Why use DRC

There are several reasons:

- It's native to your **OS**, no more *DOSBOX Windows* needed with original **DC** (*"DAAD Compiler"*).

- It applies some specific optimizations, not related to text compressions, which makes the output **DDB** file smaller.

- You will be able to write `MESSAGE "a message text"` instead of having to create a message at **/MTX** section and then write `MESSAGE n` with the message number at processes section.

- Developing of *virtual condacts* to do easiest the creation of adventures.

## How to use DRC with MSX2DAAD

If you don't have your own adventure **DSF** you can read the related wiki sections, or download a **BLANK DSF** template from [here](https://github.com/nataliapc/msx2daad/releases) .

As we said there are two steps: using **DRF** (front-end) and **DRB** (back-end) compilers:

***

### 1st step: DRF

`C:\> drf MSX2 8_6 BLANK_EN.DSF`

This instruction means:

- `MSX2`: Compile for **MSX2** system.
- `8_6`: This game use **SCREEN 8** mode, and a font of **6 pixels wide**.
- `BLANK_EN.DSF`: Compile this **DSF** file. There is **DSF** templates for english of spanish adventures.

You can see now the generated `BLANK_EN.json` file at the same folder.

***

### 2nd step: DRB

You need **PHP** interpreter installed and include the **PHP.EXE** executable in the **system path**.

You can find is a lot of tutorials of **how to do** about this searching at **Google**.

Once installed and running type:

`C:\> php drb.php MSX2 8_6 EN BLANK_EN.json`

This means:

- `MSX2`: Compile for **MSX2** system.
- `8_6`: Compile for **SCREEN 8** mode and a font of **6 pixels wide**.
- `EN`: Create a **DDB** file for **english language**. You can use `ES` to generate a **spanish** one.
- `BLANK_EN.json`: Compile this **.json** file.

This step generates the final `BLANK_EN.DDB` file that **must be renamed** to `DAAD.DDB` before to copy it to your adventure disk.

## Final considerations

If you use the `XMESSAGE` virtual condact to externalize some texts to a disk file, a `0.XMB` file is created too.

You **must rename** it to `TEXTS.XDB` and copy it to your adventure disk.

***

## DAAD V2 vs V3 targets

DRC can emit either a **V2** or a **V3** DDB. **MSX2DAAD v3.0.0** loads both transparently — the engine auto-detects the DDB version on load — so your choice is mostly about which language features you want available in the source:

- **V3 adds** three native condacts (`XMES`, `INDIR`, `SETAT`), new flag-53 bitmask semantics for the parser/object subsystem (`F53_DOALLNONE`, `F53_ALTFLAGS`, `F53_NOPRONOUN`, `F53_PREPFIRST`, `F53_UNRECWRD`), and changes the behaviour of `PAUSE 0`, `SYNONYM` and `EXTERN`.
- **V3 deprecates** the entire MALUVA `EXTERN` dispatch — V3 adventures must use the native `XMES` condact for external texts. There is currently no V3-native replacement for `XSAVE`/`XLOAD` (they are no-ops on V3 DDBs).

See the [Condacts quick reference](MSX2DAAD-Wiki:-DAAD-Condacts:-a-quick-reference#daad-v3-native-condacts) for the full list of V3-only behaviours.


