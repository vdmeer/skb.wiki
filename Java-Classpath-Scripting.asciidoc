A DOS batch file collecting jar dependencies from folders in the classpath and then calling Java.
+ExternalLibDir+ is the directory of all external (i.e. not self-developed) jars. +ToolDir+ is
the directory for the jar containing the main class and all self-developed jars. Contents (jar files) of both directories are taken for the classpath, and then the main class is called (last line).

-------------------------------------------
@echo off

set ExternalLibDir="C:\javalibs\external"
set ToolDir="C:\javalibs\svg2emf"


setLocal EnableDelayedExpansion
set CP_EXTERNAL=
for /R %ExternalLibDir% %%a in (*.jar) do (
	set CP_EXTERNAL=!CP_EXTERNAL!;%%a
)
set CP_EXTERNAL=!CP_EXTERNAL!

set CP_TOOL=
for /R %ToolDir% %%a in (*.jar) do (
	set CP_TOOL=!CP_TOOL!;%%a
)
set CP_TOOL=!CP_TOOL!

set CLASSPATH="!CP_EXTERNAL!;!CP_TOOL!"

java de.vandermeer.svg2emf/Tool %*
-------------------------------------------