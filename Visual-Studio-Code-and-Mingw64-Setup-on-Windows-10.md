# Visual Studio Code and Mingw64 Setup on Windows 10

### . Make sure to read the official [VSCode Docs](https://code.visualstudio.com/docs/languages/cpp) .

1.  Download & install VSCode
2.  Install VSCode C++ plugin by Microsoft
3. Download & Install [mingw-w64](http://www.mingw-w64.org/doku.php)
4. Select the latest version and install with default settings
5. Install to C:\Mingw64
6.1. Go to installation Dir and run the Batch command
		OR
6.2. Search Windows start menu for 'Environment Variables' settings
7. Add `C:\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin` to User Environment Variable under Path
8. Restart Windows
9. Run `cmd > g++ -v` to check installation

10. Open VSCode
11. CTRL+SHIFT+P
12. Search and Run the command 'C/Cpp: Edit configurations' [Download Here](https://github.com/VGuerreiro/JourneyToCpp/tree/master/2_mingw64_vscode_setup_files)
13. Include '"C:\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\lib\\gcc\\x86_64-w64-mingw32\\8.1.0\\include\\c++"' under the "includePath" command
14. Include '"C:\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\gcc.exe"' under the "compilePath" command
15. Save file

16. CTRL+SHIFT+P
17. Search and 'Run Tasks: Configure Task' select 'Create tasks.json file from templates' select 'Others' 
18. Copy the contents of tasks.json - [Download Here](https://github.com/VGuerreiro/JourneyToCpp/tree/master/2_mingw64_vscode_setup_files) - to this VSCode Workspace tasks file
19. Open the Debug View
20. Click the Configure Button
21. Seletc 'C++ (GDB/LLDB)'
22. Open the resulting launch.json file
23. Copy the contents of launch.json - [Download Here](https://github.com/VGuerreiro/JourneyToCpp/tree/master/2_mingw64_vscode_setup_files) - to this VSCode Workspace launch file

***
[[Home|Home]]

