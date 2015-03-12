This project should be straightforward to compile as it is a Visual Studio project. The only gotcha is you have to have \`dlltool.exe' an \`as.exe' from MinGW. The `dlltool` tool is used to generate the import library for ntdll.dll, the Windows native API library, and the \`as' tool is required for dlltool. As I've tested, the one from the [TDM-GCC Suite](http://tdm-gcc.tdragon.net/) works, other version may or may not work.

You can add the two files to your PATH or just copy them to the top level flinux directory and it should compile just fine. If you see linker issues complaining undefined references, you probably should try another version of MinGW.

If you have other issues, please let me know.