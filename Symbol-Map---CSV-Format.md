
## Format

 - `Delimiter` - ','
 - `Quote Char` - '"'
 - `Escape Char` - '\'
 - `New Line` - '\n' 

## Header
- `SectionAddress` - Section's relative address of the symbol (Optional;Unused)
- `Size` - Symbol's size
- `Alignment` - Symbol's alignment
- `VirtualAddress` - Address of the final location of the symbol
- `Name` - Symbol's Name
- `Parent` - Symbol's Parent Name
- `TranslationUnit` -> Symbols's Translation Unit


## Example CSV

```csv
SectionAddress,Size,Alignment,VirtualAddress,TranslationUnit,Parent,Name
8492,276,4,2147504684,src/dolphin/os/init/__start.c,,__start
```