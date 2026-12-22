## FATSHELL.G4B v1.0 (20261222), by deomsh

<pre><code>Use:    browse/search volumes/folders. FAT routines: Short File Names only
Cmd:    FATSHELL.G4B [/?|help]|[[[VOLUME1]/FOLDER1/] [[VOLUME2]/FOLDER2/]]]
          FOLDER1/2 with spaces: use escaped spaces '\ '. For '=' too: '\='
Browse all Grub4dos' supported file systems (Long File Names too)
Commander style browsing with usual keys. Menu's with Inline help (F1)
Volume-/filesize showed on all file systems, free space on FAT file system
Copy files/full directories to FAT file system (Short File Names only)
Delete files/full directories on FAT file system (Short File Names only)
Make directories on FAT file system (Short File Names only)
Rename files/empty directories on FAT file system (Short File Names only)
Shift files/empty directories on FAT file system (Short File Names only)
Properties file/directory all file systems: number of directories/files/size
 FAT file system: modification date, -time and attributes with ATTRIBFT.LLL
Find files and folders in current directory: max 12 chars, one * at the end
Cut/copy/paste one file on FAT - clipboard max 4MB (Ctrl+X/Ctrl+C/Cltrl+P)
Grubutil 'fat' mandatory: in (bd), (bd)/grub, (bd)/g4dll or current root
FATSHELL.DAT in same directory as FATSHELL.G4B: created on FAT (1024 Bytes)
Properties of files needs ATTRIBFT.LLL in same directory as FATSHELL.G4B
Support of Grub4dos operators in Long File Names, except '|' and '>'
Unsupported: UTF8 and chars '?', ':', '%', '\', '*', '|', '>' and '"';
 Grub4dos for UEFI; colorcodes in FILE; overwrite read-only; copy attributes</code></pre>  

#### Remarks
Max 9999 8.3 files+folders browsed in one directory (Long File Names less).  
Colors: 14 presets available, full personal choices can be saved to FATSHELL.DAT  
Grub4dos version >= 20240226 has a bug in function 'vol': extra zero in floppies.  
  Browsing (fd00) is still okay and (fd0) and (fd1) are given at the end.  
  Workaround: use menu-item 'Go' to browse 'higher' floppie instances.  

#### ATTRIBFT.LLL
Concept of 'Loosely Linked Library' is an idea of Wonko the Sane (Jaclaz)  
More information and download: https://github.com/deomsh/ATTRIBFT.LLL  

### HISTORY
Version 1.0  
First published version  

### SCREENSHOTS
<img width="767" height="543" alt="afbeelding" src="https://github.com/user-attachments/assets/b7c96861-b9e4-4c48-ad5b-4e2a8537a037" />

#### Main help with FATSHELL.G4B /? (switch takes '?', 'help' or with hypen(s) before too)
<img width="1430" height="795" alt="afbeelding" src="https://github.com/user-attachments/assets/a811e3f3-ac6f-4e9d-aed6-90a71bec9ad2" />

#### Default Black screen after 'grub> FATSHELL.G4B' without VOLUME1/FOLDER1/ VOLUME2/FOLDER2/
<img width="1427" height="795" alt="afbeelding" src="https://github.com/user-attachments/assets/09248743-758e-4bb1-ac6c-c91851593e2b" />

#### Inline help on Main menu
<img width="1439" height="810" alt="afbeelding" src="https://github.com/user-attachments/assets/598e65fa-2285-4a6b-abfa-a85513c74d1f" />

#### Example of browsing two FAT volumes, watch active file operations in Main menu
<img width="1433" height="800" alt="afbeelding" src="https://github.com/user-attachments/assets/c1f4a6af-2634-4011-9e8c-040975d7e7ad" />

#### Example of browsing source EXFAT volume with Target FAT, watch active file operations in Main menu and filesize as Properties on EXFAT only
<img width="1428" height="796" alt="afbeelding" src="https://github.com/user-attachments/assets/cfae1658-9e1b-4673-b7aa-8dcc6bfb6f60" />

#### Example of browsing FAT volume with File Properties of IO.SYS
<img width="1429" height="799" alt="afbeelding" src="https://github.com/user-attachments/assets/807b2797-39dd-474e-88d5-6c1a7cf3a431" />

#### Inline help on Configuration menu after 'Quit' in Main menu
<img width="1427" height="797" alt="afbeelding" src="https://github.com/user-attachments/assets/a48002cc-ee9c-4714-a8e2-bd8d76ba64e6" />

#### Inline help on Color menu
<img width="1438" height="804" alt="afbeelding" src="https://github.com/user-attachments/assets/bb46b2b6-d0cc-4397-b274-93b5f9cd3b0f" />

#### Color Preset 'Orange/Brown' and Menu item 'Save'
<img width="1280" height="716" alt="afbeelding" src="https://github.com/user-attachments/assets/de25f696-2470-4560-bfe2-ab11afb37d12" />

#### Example of use of spaces/= from command-line: 'grub> FATSHELL.G4B' (fd1)/Windows\ 10/ (fd1)/Windows\ 10/L\ \=\ F\ \=\ N/'
<img width="1422" height="795" alt="afbeelding" src="https://github.com/user-attachments/assets/8185d066-b5cf-47fa-9fff-a0fba08ad3d2" />

#### Example of browsing FAT volume with Folder Properties of folder with max number of files supported
<img width="1422" height="799" alt="afbeelding" src="https://github.com/user-attachments/assets/fd1f8195-5db2-4a32-a83f-ceded531a6f4" />

#### Example of copying full folder from EXFAT source to FAT target (Short File Names only)
<img width="1424" height="799" alt="afbeelding" src="https://github.com/user-attachments/assets/8359ebeb-096c-4341-ab97-d0a5df13bb9b" />

#### Example of warning before deleting full folder on FAT (watch Single lining Window)
<img width="1423" height="794" alt="afbeelding" src="https://github.com/user-attachments/assets/d9fe87a2-576b-4752-9950-44bb9b899aa6" />

#### And after deleting (watch new Cursor position)
<img width="1422" height="797" alt="afbeelding" src="https://github.com/user-attachments/assets/3dfad1fd-326a-4338-a050-c70049add603" />

#### After copying full content of Device to FAT target
<img width="1428" height="801" alt="afbeelding" src="https://github.com/user-attachments/assets/c98d092a-014a-4e24-bb48-cc5ee1644596" />

#### Bug in function 'vol' regarding floppies of newer Grub4dos versions (>=20240226)
<img width="1424" height="796" alt="afbeelding" src="https://github.com/user-attachments/assets/764a0688-9f0d-498c-9fd4-7d6792f64f1c" />

