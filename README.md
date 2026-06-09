# TotK Tag Inserter

A small tool designed to be used alongside MSBT editor or any current text editor for Tears of the Kingdom.

## How to compile to .exe

1. Install Python from https://python.org  (check "Add to PATH")
2. Double-click BUILD.bat
3. The .exe appears in the dist/ folder, don't forget to place the icon.ico here too.

## How to use

1. Run TotK-TagInserter.exe
2. First launch asks for the process to work with (e.g. msbt_editor.exe)
   - You can type it manually
   - Or click "Pick from running processes" to select it
     from the list of programs currently open
3. When you open that program, the window appears automatically
4. When you close it, the window hides automatically
5. Click any button to paste the chosen tag with ctrl+v

If you close all programs run first tag inserter, then your MALS editor

## Format

- MSBT Legacy translations: {{color id="0"}} (orange)
- MSBT Latest translations: {{color id="Orange"}} 
- Nx-Editor:                  <color id="0"/>

## Change the attached program

Click the ⚙ Settings button in the top-right corner.

## Saved config

The file tagger_config.json is created next to the .exe with:
- The program you selected
- The chosen format mode
- The window position
