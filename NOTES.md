# World Destruction League: WarJetz (Europe), SLES-50262: what is known and what is open

## Status (2026-12-25)

| | Functions | Bytes |
|---|---|---|
| in the program, each copy of a header's function counted | 5,634 | 1,755,576 |
| the American source, untouched, matched | 5,470 | 1,636,380 (93.2%) |
| **match now** | **5,626** | **1,751,676 (99.8%)** |
| assembly in the original, identical, counted apart (odd form 22) | 4 | 188 |
| open, all in `tech/` | 4 | 3,712 |

- **`code/`, the game itself, is complete:** all 2,034 functions of its 133 files (1,097,420 bytes), with constants and variables, and every copy of the headers' functions in them (4,644 of 4,644).
- **`tech/`, 3DO's library:** 981 of its 987 functions match (250,196 of 254,064 bytes), and 4 more are assembly in the original. It comes from the [decompilation of the American release](https://github.com/lemiur/warjetz-usa-decomp), and every one of its functions has the same verdict there: 5,623 of 5,631 match.
  The machine code of `tech/` is the same in both releases, apart from addresses, and so are the debug records, with every line number and block.
- **Open:** 2 functions of `tech/`, whose best versions are in `notes/open/`, and the copies of tFloat_Mac2_I in float_t.c and scalar_t.c. See "What is open".
- `compare.py` ends with exit code 0, without a DECLARE or CONSTANTS line. Four files count without constants or variables of functions that the linker left out (odd form 24).
- `rules` finds no [match] violation; 733 advisory notes. 7,147 of 7,147 layout checks pass.
- **Planted mistakes** (`mutate -s src -n 1 -r 50262`): 2,054 in the matching functions, 1,822 noticed, 209 didn't compile, 23 not noticed. All 23 were read; none changes the code: a change in a `sizeof` that keeps the type or the number (15, 13 of them in `tech/`),
  the name of an unused local (2), the size of a local array inside the stack's padding (2), `+ 0x8000` for `-` on a number of 16 bits, `while (2)`, `4097 / 10` for `4096 / 10`, and two `case` labels with the same statements. The tool leaves out functions whose head takes more than one line (209).

The game hasn't been run; what the notes say about it comes from its code and debug info.

## The two releases

The names of the discs' folders date the American one 4 June 2001 and this one 12 June; the executables weren't searched for a date. The debug infos were compared as a whole, and so was the code of each function.

| | USA | Europe | |
|---|---|---|---|
| source files with functions | 244 | 244 | the same, in the same order |
| functions, with copies | 5,631 | 5,634 | 6 new, 3 gone; no other prototype changed |
| bytes of code | 1,752,540 | 1,755,576 | 45 functions have another length |
| types | 2,141 | 2,141 | `types.h` and `constants.h` are the same but for their first line |
| global variables in `globals.h` | 2,554 | 2,576 | 22 new; 4 arrays of menus have another length |
| variables, statics included | 3,081 | 3,104 | 23 new, none gone |

- **New functions:** btmenus_ChooseEnglish, ...French, ...German, ...Italian and ...Spanish (BTmenus.c), bthud_PAL_MP_BackgroundSpacer (BThuds.c), which nothing calls.
- **Gone:** Convert_tMatrix, bthuds_CreateRGBA, DrawRadarMap (BThuds.c). Nothing called them.
- **New variables:** the menu for the language (`LanguageMenu` and its parts, `gLanguage`, `gSelectedLanguage`), four numbers for the pads and a counter, with their variables, which nothing uses, `gBackFromGangScreen` (BTmenus.c), three flags for the help and the pause (training.c), `BTPALMediumFont`
  (BThuds.c), a second static `count` in main.
- **Other lengths:** Menus 15 for 10, BThudMultiPlayerBackgroundItems 11 for 7, BToptionsMenuItems 23 for 24, HelpTextMenuItems 4 for 5.
- **Users:** btmenus_LaunchArmymenMovie lost its only one, the line in the options. No other function gained its first user or lost its last.

84 functions that both releases have differ, and the contents or lengths of 53 variables, most of them tables of menus:

| What changed | Functions |
|---|---|
| **512 lines instead of 448:** positions and sizes | BombBall_InitMenu, btbitmap_DrawPlaneData, btbitmaps_BackButtonText, btbitmaps_PauseWindowBackGround, btbitmaps_SelectButtonText, bthud_LevelInformation, BThuds_InitRadar, FullScreen_PutImageToDrawArea, NukeBlast_DisplayFunc, Viewport_SetMode, _LoadingBarThread, bthuds_DrawRadarPoint (12); with a factor of 1.1428: bthuds_DrawRadarArrow, BThuds_DisplayPlayerInfo, DrawGridPoints (3) |
| **PAL:** `aERENDER_STATE_PAL`, and the last parameter of aRenderBegin | cRender_Init, cRender_InitViewport (2) |
| **25 pictures in a second:** 40 ms for a frame, 20 ms for a vertical blank, one picture of a film in six left out | capFrameRate, vsyncUnlessLate, _LoadScreenVblankHandler, decBs0 (4) |
| **`(elapsedMS + 5) / 10` for `elapsedMS / 16`** | physics_DoBounceCollision, Physics_UpdateBarrelRoll, Physics_UpdateUTurn, tank_DrawExhausts, tank_SwitchPlaneEffect (5). 20 other files still have `elapsedMS / 16` |
| **Languages:** the menu at the start, texts by languageNum, territory and product number | main, String_InitLanguageStringPointer, Mem_card_initialize, Mem_card_DisplayResponse, Mem_card_Save, btwrap_SetPlaneAwardString (6) |
| **Up to 15 menus at once** | 11 functions of menu.c |
| **The pause menu over a help text** | 7 functions of training.c, bthuds_pauseContinue, Team_Update (9) |
| **Cheats:** 7 more are remembered and restored (oldCheat3, 4, 6 to 9 and 21); rapid fire not for the B13 Marauder | btmenus_mainCodes, btmenus_codeGoToCheatsMenu, btmenus_cheatsExit, btmenus_ResetCodes, Tank_GetFreeTank, tank_SwitchTankType (6) |
| **Repairs in the menus:** the text "Start", the way back, a plane that is gone, a film that can be skipped | BTmenus_MenusInit, btmenu_ContinueToMain, btmenu_InitalizePlaneMenu, btmenus_DisplayBrief, btmenus_GangBackUp, btmenus_LaunchWarJetsDemo, btmenus_MainFadeOutDone, btmenus_SelectBackActionsItem, btmenus_showArena, btmenus_startCheatCampaign, btmenus_TeamFadeOutDone (11) |
| **Players' jets start no evasive action by themselves. Player 1 can't play with a pad of the type tPAD_TYPE_ANALOG any more:** types 2 and 3 set the bit for "can't be used" (0x17D154 to 0x17D17C), as for player 2. In the American release only type 3, _ANALOG_STICK, does that for player 1 (0x17CCC0) | Behavior_GotDamage, Behavior_UpdateEvasive, checkPadFockedness (3) |
| **Only a line number in a drawing command** | Create_Anim, Create_Map, Create_Polygon, Create_Triangle, DisplayReticle, bthuds_DisplayLockOnReticle, bthuds_DisplayTargetReticle, tank_DisplayHelicopterBlades, tank_DisplayShadow, tank_DrawCollideLine, tank_DrawLights, tank_SwitchPlaneDisplay (12) |

The film list has bdsrvng.pss where the American one has amaa2.pss, and MAX_HEIGHT is 514, not 577.

**Mistakes of this release,** each with a `BUG:` note in the source unless it says otherwise:

- BThuds_DisplayPlayerInfo: the text about too little money stands at `namePosY[posIdx] - 20 * 1.1428f`. All others there have the factor at the whole position.
- bthuds_GetPointOnScreenLoc still tests against 448 lines, so a point in the lowest eighth of the 512 counts as one that can't be seen.
- Game_UpdateParatrooper: the first player's pilot vanishes at line 470 of 512.
- ProxLight_New mixes two clocks: the game's time counts 60 in a second, the durations 50.
- Barrel rolls, U-turns and changing planes run 5/3 as fast as in the American release: they count in 1/100 s, with the American release's numbers for 1/60 s. It has no `BUG:` note, because it may be meant so.

**The source needed no form that the American one doesn't have.** All differences are plain statements, numbers, texts and tables.

## The comments

A comment of the American source isn't true here by itself. What was done:

- The descriptions of the 84 functions, every changed statement and table with the comments next to it, and the new functions were read against this release, and changed where needed (ps2Render.c, btstring.c, main.c, videodec.c, jetbehavior.c, team.c, tank.c, BThuds.c,
  BTmenus.c, training.c).
- "Nothing calls it" and the like: the users of every function were compared in both executables. Only btmenus_LaunchArmymenMovie had to be changed.
- All comments with words for languages, television standards, times or positions on the screen were listed and read (about 280 lines). Those outside the changed functions are about code that is the same.
- The files of the menus (BTmenus.c, menu.c, BTwrapup.c, BTbitmaps.c, btstring.c, fullscreen.c, main.c, mem_card.c) were read in full. A frame lasts 40 ms here (capFrameRate), so times in frames are in 1/25 s; menu_GetFrameTime still counts in 1/30 s.
- So were training.c, team.c, game.c, physics.c, jetbehavior.c, bombball.c, nukeblast.c, viewport.c, ps2Render.c, loading.c, videodec.c, movie_ps2.c and disp.c. In BThuds.c and tank.c only the functions that differ were read against the original.
  The other files of `code/` were searched by keyword.
- **Units of time:** gCurNormalizedGameTime (1/60 s) and gGameTimeNormalizationFactor (1/30 s) are worked out from milliseconds, so they are the same in both releases. `elapsedMS / 16` is 2 in a frame of 40 ms, so counters that go by it run at 50 in a second, not 60.
  `(elapsedMS + 5) / 10` is 4 in such a frame, so they count in 1/100 s. elapsedMS is the time since the last update of the object that is being updated, elapsedMSReal since the last frame.
- `tech/`: its comments were searched for words about the disc, television standards, times, languages and names of the game's functions. All of them are true here, too: code and data are the same, and no function of `tech/` gained its first user or lost its last.

Still to be checked by somebody who can look at the disc or run the game:

- decBs0: that the films have 30 pictures in a second (marked `guess:`).
- bthud_PAL_MP_BackgroundSpacer: what it was for (marked `guess:`).
- MAX_HEIGHT, "the height of the screen's memory for movies": from the American source; here `dispCreate` never moves the picture down, because 514 is not above 514.
- `btmenus_PadNumber0` and its four neighbours: what they were for (marked `guess:`).

## Odd forms

This release needs no form that isn't in the American source already, and has each only in the places that the American release has. The evidence is this executable's; the limits stand in the American repository's NOTES.md, "Odd forms", and `tools/rules.c` knows them.
"Lost" is how many matches go when the form alone is taken out and everything is compiled again. 18 to 27 are 3DO's library: 15 to 20 and 22 to 25 of the American list.
For 18 to 21 the last column says how many matching functions use one of them. What is "not tried" here was tried with SN's compiler in the American release, whose source is the same at these places: all forms but those of 4 are needed. The macros of 4 stand for expressions that repeat, and written out they give the same bytes. C has no expression for the instructions of 1, 8, 13, 15, 22, 25 and parts of 19 and 21, so ordinary code wasn't tried there.

| | Form | Evidence in SLES_502.62 | Lost |
|---|---|---|---|
| 1 | 3DO's macros for sine, cosine and matrices (`tSin16`, `tCos16`, `tMatrix_...`): 211 places in 72 functions | the debug info has as many variables `__arg1`, each in a block of its own; the code there has `sub`, which this compiler never writes (first at 0x1088C0) | not tried |
| 2 | S20F12_Mul (49 copies, first at 0x106E00), Fixed_Mul (0x267C60) and Fixed_Mac3 (0x239480, 0x267CB8), mostly inline assembly | `mult`, `mflo`, `mfhi` and shifts of both halves, with locals `upper32` and `c`, or `_a` and `_b` | not tried |
| 3 | `StandIn_NAME` in front of S20F12Vect3D_NormalizePrep and S4F12Vect2D_LengthQuickExplicit (127 copies each) | the copies come out in files that don't use them, the first at 0x100640 and 0x100108 | 227, 635 |
| 4 | `tRandom_Get16`, `tRandom_Range`, `setlen`, `setcode`, `setSemiTrans`: macros of ours for expressions that repeat | none is possible: the bytes are the same written out | none |
| 5 | `-fno-builtin` for all files, and `ABS` for the inline form | 39 calls of `abs` (0x2A46E0) in 15 functions, and `bltzl`, `negu` elsewhere | 29 |
| 6 | `READ16` and `READ32` in five functions of fileloader.c | `lbu; sb` for each byte, one number per line | not tried |
| 7 | `setRotationAxis` with the original's line number: 20 places in 10 files | everything stands on one line, with that line's number in it. Those of tank.c, 2812 and 2884, are this release's | not tried |
| 8 | `BREAKPOINT()` | `break 0` at 0x24E6F8 (fs_loadFile), 0x2788F8, 0x278A14, 0x28E63C, 0x29B5DC (3DO's library) | not tried |
| 9 | `do { } while (0)` in ful_AllocAndRead (0x2517E0) | both jumps of such a loop, and lines for its statements | 1, with `goto` instead |
| 10 | `volatile`: `gStart`, `agRenderError`, `stream_status0`, `stream_status1`, `count` and `callbackCount` of tCALLBACK_CONTROL, `count` of tTIMER_CONTROL and of tTIMER_REGISTERS, `asyncHandle` of tHOST | loaded again without need, or masked a second time: `lbu; andi 0xff` at 0x1BA164 (gStart), 0x2485B8 and 0x248688 (stream_status) | 1, 5, 1, 1, 2, 2, 3, 1, 2 |
| 11 | `if (0)` in dispCreate, Comm_EventQueue_CompareEvent_Callback, btbitmaps_ScanLine, Gfx2D_DisplayScaledTexturePart | a jump over dead code: 0x241E94, 0x2404DC, 0x110B3C | 1 each |
| 12 | `\| 0x000` twice in audio_UpdatePlaySounds; endDisplay with an argument in readMpeg (0x258B24); `teamDifficulty[i] = teamDifficulty[i]` in btmenus_startGame (0x1284C4 to 0x1284F8) | the instructions for them are there | 1 each |
| 13 | the cycle counter in audio_GetTime | `mfc0 $9` at 0x248A84 | not tried |
| 14 | a block of its own in btbitmap_Flare | as in the American release: its code is the same | not tried |
| 15 | `gte_SetRotMatrix` in PipeScene | `lw` and `ctc2`, five each, from 0x1F8754 on. The name is from memory | not tried |
| 16 | `assert_line(e, line)` in lobanchor.c and lobiter.c, 16 places | `__assert` with the original's line and a file name that has a backslash | not tried |
| 17 | in `tech/`: `tFrameBuffer_GetLogicalHeight`, `PAD_EMULATE_DIGITAL` | as in the American release: `tech/` has the same code | not tried |
| 18 | 73 inline functions in plain C with names of ours, in the headers of 3DO's library and renderer | the debug info has the parameters, locals and lines of each at its places of use, but no name. These records are the same in both releases. Three of them, tFloat_Sqr2_I, _Sqr3_I and _Sqr4_I, are used by nothing in the program: the records have them in functions that the linker left out. They call tFloat_Mac2_I, _Mac3_I and _Mac4_I and stand above them, which is why these come out in 133 files of `code/` (first at 0x100000, 0x100048, 0x1000A0) | used by 79; 399 without the last three |
| 19 | 27 inline functions with one or two statements of assembly, and asRenderModelInstancePlatform_EmitMatrix | instructions that C doesn't give: `pextlw` and `pcpyld` (0x283854, 0x28385C: tVector4FAlign128_Set), `sqrt.s` (first at 0x279440), `cvt.w.s` (0x2794F4), vector unit 0 (0x28CED8: aRenderModelPlatform_Bounds) | used by 47 |
| 20 | `VU0_LOAD_MATRIX`, `VU0_TRANSFORM_POINTS`, `VU0_CLEAR_TRANSLATION` | `lqc2 $vf16` at 0x2B2DBC, 0x2B2FE4, 0x2B305C, 0x2B30D4, 0x2B3188, 0x2B3208; `vmulax.xyzw ACC, vf16, vf1x` 13 times in aRenderPrimCmd_Draw (first at 0x2A2B88) and at 0x2B2DE8; `qmtc2 $0, vf19` at 0x2A31B8 | used by 7 |
| 21 | assembly in the body of seven functions | tMatrix44FAlign128_RotateX (0x28B8F8), _RotateY (0x28B990), _RotateZ (0x28BA18), _Translate (0x28BAA8), _Scale (0x28BAF0), tVUDraw_SetSurfaceColor (0x2B0330), tVUDraw_SetModelMatrix (0x2B0390) | these 7 |
| 22 | four functions that are assembly throughout, in `config/original_asm.csv` | tMatrix44FAlign128_Mul_VU0 (0x2C33A0), tMatrix44FAlign128_Apply_VU0 (0x2C33F0), tVector2FAlign128_Accum_VU0 (0x2B3230), tVector4FAlign128_Accum_VU0 (0x2B3250): all identical | counted apart |
| 23 | `volatile` for `busy` of tDMA_ModuleState | tDMA_INTC_VIF1_Handler works out the structure's address (0x28E6B8, 0x28E6C0) for this one store (0x28E6C8) | 1 |
| 24 | lost constants, in `config/lost_constants.csv`: of draw_t.c, texture_t.c, font_t.c and vudraw_t.c | 32 bytes at 0x30C610 (the debug info has fixUpValues and rowValues there), 8 zeros at 0x30D750 between the switch tables of _tTexture_SendToVRAM and tTexture_GetVRAMSize, "FNT2" at 0x312488 between "FNT1" and zlib's texts, and 48 bytes among the variables at 0x303550 (the debug info has stmask, v4_32 and mscal of tVUDraw_Emit2AOS there). No instruction makes one of these addresses | none, but a CONSTANTS line each |
| 25 | `mfc0 $9` in tTimer_GetCount | at 0x27925C | not tried |
| 26 | `PATCH_COORDS` and `PATCH_PLACE`, two macros with `do { } while (0)`, in aRenderModelInstanceRegister_HeightFieldAdd and _HeightFieldRemove and aRenderHeightField_GetHeightAndNormal | both assignments have one line number (0x2B7230, line 217; 0x2B7530, line 345), no other code stands between them, and what follows is aligned | 3: 29, 8 and 45 instructions differ |
| 27 | `zScale` in aRenderHeightFieldInstance_FindPVSBlocks, a local of ours that is set and never read | 12.0 / farPlane is worked out in double and thrown away: fptodp, dpdiv and dptofp at 0x2BE468, 0x2BE478 and 0x2BE480 | 1: 69 of 733 instructions |

## What is open

The best versions of the two functions are in `notes/open/`, the same as for the American release, with what differs and what was tried. Each was compiled in its file and compared with this executable: the same instructions are open here.
For both a form that matches is known. It isn't in `src/`, because little more than the match speaks for it.

| Function | What differs | What it needs |
|---|---|---|
| aRenderModelInstancePlatform_BuildShadowStatic | 10 of 429 instructions | three to six first values that nothing reads, `int start = 0;`. Which variables have them isn't known |
| tModelInstance_TransformComplex | 28 of 491 instructions | a new macro for vector unit 0, `VU0_TRANSFORM_NORMALS`, and seven or more first values that nothing reads. It also has the other two macros for that unit, and a last loop in assembly |
| tFloat_Mac2_I, the copies in float_t.c and scalar_t.c | they aren't emitted | two functions that aren't in the program, and aren't made up here: tFloat_Sqr2 and tScalar_Sqr2 use the function, and the linker left them out |

## The tools' tables

Each judgement in `tools/extract.py`, `tools/consts.py` and `config/game.json` was taken out alone and everything compiled again. None of them is recorded in the debug info.

| Without | Matches lost |
|---|---|
| `volatile` for gStart | main |
| `volatile` for agRenderError | _aRenderMem_Alloc, aRenderInstance_Apply, aRenderBegin, aRenderVolume_Alloc, aRenderVolumeObject_Alloc |
| `volatile` for tCALLBACK_CONTROL.count; for .callbackCount | _checkUserCallback and tTimer_SetCallback, each time |
| `volatile` for tTIMER_CONTROL.count | _timerHWHandler, tTimer_GetCount, tTimer_Sync |
| `volatile` for tTIMER_REGISTERS.count | _setTimerCount |
| `volatile` for tHOST.asyncHandle | tHost_AutoUpdate, tHost_DeviceAccess |
| `volatile` for tDMA_ModuleState.busy | tDMA_INTC_VIF1_Handler |
| the parameters of the function type pRotateFn | aRenderPrimCmd_Draw, 33 of 2,534 instructions: the float is passed as it is |
| the parameters of tFILE_SEEK_CALLBACK, _READ_ and _WRITE_CALLBACK, all three | tFile_AbortAsync: the compiler exchanges its stores into three tables (0x28A640 to 0x28A64C) only when their types differ. Without one of the three nothing is lost |
| an entry of `config/lost_constants.csv` | none, but `compare.py` fails: draw_t.c, texture_t.c, font_t.c, vudraw_t.c |
| the parameters of ParticleHandler.pUpdate | EmitParticles, UpdateParticles |
| the parameters of ParticleHandler.pEmit and .pDisplayAll | none: taken over. They are those of the functions in `_particleHandler` |
| tMemCard aligned to 16 bytes | tMemCard_ReadFile, tMemCard_WriteFile. `ld v0,80(a0)` stands at 0x27BBE8 and 0x27C2CC here, and _memCard at 0x396F80 |
| all of `CONST` | 880, because 55 files no longer compile |

- `CONST`, entry by entry: 45 have the address of a store as evidence. The same instruction stands in the same function here, and the addresses in the file are this release's. The nine objects "in .rodata" are there in this release, too. The entries that say "only read" or name another function
  were taken over: the groups of users and the code are the same.
- `OWN_HEADER` (`file` of rom.c, used by woidel.c, static in fullscreen.c), `WITHOUT_ADDRESS` (`T`), `game_tag`, `game_body`, `SAME` and the types whose name ends in Align128: the debug info and the code are the same, and `extract.py` and the layout checks agree with them.
- `tools/near.conf` names the American executable, `orig/SLUS_200.07`. Without it `near` compares within this game only.

## The debug info and the compiler

The debug info is the same as in the American release, whose [NOTES.md](https://github.com/lemiur/warjetz-usa-decomp/blob/main/NOTES.md) has the evidence: temporary source names, 25 files without a name, functions that the linker left out, `file` as a global of rom.c and a static of fullscreen.c, pointers to `const` by their type
numbers, zlib left out. Checked again here:

- `tools/stabs.py` and `tools/statics.h` work without a change; the static `T` of tRenderMath_ToTexture has no address here either.
- The groups of `tools/consts.py` are the same: 86 decided, 2 open, no contradiction. Only Convert_tMatrix is gone from one. The addresses in its evidence are this release's; at each stands the same store.
- In a draft, 3DO's macros for sine and cosine aren't recognised in this release (`__arg1`, `__return` and a number in place of `tSin16_Table`): the lower half of the table's address is negative here. It only matters for drafts, and none is needed any more.

### The compiler

SN Systems' build of GCC 2.9, whose `cc1.exe` calls itself "2.9-ee-991111b/r4". It is in decompme/compilers, `ee-gcc2.9-991111.tar.gz`; here its folder has the name `ee-gcc2.9-991111b` (`cc1.exe` has SHA-1 `401245d4d6e54dd8028ee7e799ca97e3d8de18a1`). It was found while the American release was decompiled.

- **Evidence in this executable:** the debug info writes the range of each integer type with 44 octal digits in all 266 units of the game and of zlib, as SN's compiler does. Sony's builds write 24, and so do the 80 units of Sony's own libraries in the same program.
- **Evidence in the code:** everything that matched with Sony's 2.9-991111 matches with it, too, and so do five functions of `tech/` more, with the source as it stood: tDMA_FlushBuffer, tDMA2_FlushBuffer, aRenderWaterCache_Init, tRenderMath_ExtractFrustumPoints and tMemCard_CreateIconFile.
  Only these two compilers were tried here. The American repository's NOTES.md compares seven settings; none gains a function over this one.
- **Preprocessor and assembler** are those of Sony's 2.9-991111. With SN's own assembler, `as.exe`, the American release loses 243 functions; that wasn't tried here.
- `config/toolchain.json` and `tools/cc.sh` are the American repository's. The compiler is a Windows program, which WSL runs as it is; a whole build takes about half a minute.

## Not checked

- Nothing was run, and the files on the disc weren't looked at: the texts in five languages, the films.
- Whether the forms of the American release are the only ones that match here. They were taken over as they are. Those with "not tried" in the table of odd forms weren't tested here with SN's compiler; the tests of the American release stand for them.
