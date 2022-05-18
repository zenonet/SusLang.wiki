There an online interpreter for SusLang which can be found here: http://api.zenonet.de/SusLang/0.4.<br>
Currently the online interpreter doesn't support user input however this will be fixed soon.

## How the online interpreter works
The online interpreter uses the C# SusLang-interpreter compiled to Web Assembly using [DotnetJS](https://github.com/Elringus/DotNetJS).<br>
DotnetJs compiles Console Applications to Razor Web Assembly (as a single .js file) which are faster than loading the whole page using wasm and makes interoperaton between javascript and C# really easy.
