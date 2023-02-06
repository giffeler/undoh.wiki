The diff algorithm makes intensive use of the modulo function. For this reason, this small Javascript snipplet was implemented as a WASM function. To check if this actually brings a performance gain, here is a benchmark test. Spolier-Altert: It all depends on which web browser is used…

The following table shows the results of a benchmark test that can be accessed and repeated at the URL [Perflink](https://perf.link/#eyJpZCI6IjlyaXVvcGJobXd3IiwidGl0bGUiOiJNb2R1bG8gV0FTTSB2cyBKUyIsImJlZm9yZSI6ImNvbnN0IG1vZCA9IG5ldyBXZWJBc3NlbWJseS5JbnN0YW5jZShcbiAgICBuZXcgV2ViQXNzZW1ibHkuTW9kdWxlKFxuICAgICAgbmV3IFVpbnQ4QXJyYXkoW1xuICAgICAgICAwLCA5NywgMTE1LCAxMDksIDEsIDAsIDAsIDAsIDEsIDcsIDEsIDk2LCAyLCAxMjcsIDEyNywgMSwgMTI3LCAzLCAyLCAxLCAwLCA3LCAxMCwgMSwgNiwgMTA5LCAxMTEsIDEwMCwgMTE3LCAxMDgsIDExMSwgMCwgMCwgMTAsIDE1LCAxLCAxMywgMCwgMzIsIDAsIDMyLCAxLCAxMTEsIDMyLCAxLCAxMDYsIDMyLCAxLCAxMTEsIDExLFxuICAgICAgXSlcbiAgICApXG4gICkuZXhwb3J0c1tcIm1vZHVsb1wiXTtcbiAgXG5mdW5jdGlvbiBtb2R1bG8oYSwgYikge1xuICByZXR1cm4gKChhICUgYikgKyBiKSAlIGI7XG59XG4gIFxuZnVuY3Rpb24gcm5kKG1pbiwgbWF4KSB7IFxuICByZXR1cm4gTWF0aC5mbG9vcihNYXRoLnJhbmRvbSgpICogKG1heCAtIG1pbiArIDEpICsgbWluKVxufSIsInRlc3RzIjpbeyJuYW1lIjoiSlMiLCJjb2RlIjoiY29uc3QgYSA9IHJuZCgtMTAwMDAsIDEwMDAwKSwgYiA9IHJuZCgtMTAwMDAsIDEwMDAwKTtcbmIgIT09IDAgJiYgbW9kdWxvKGEsIGIpO1xuIiwicnVucyI6Wzg1MjAwMCwyNjQwMDAsNTMwMDAsNjAyMDAwLDM1NjIwMDAsMTM5NjAwMCwzMzI1MDAwLDE3NTkwMDAsNDk2MDAwLDI1MjkwMDAsMjYyMDAwMCwyMzY4MDAwLDI0NDYwMDAsMTQyMjAwMCwxODEwMDAwLDEzNDQwMDAsMzExNzAwMCwyNTgwMDAsMzcxODAwMCwxMDAwLDk5ODAwMCwzNDAwMCwxMDAwLDE5NjcwMDAsMjczMzAwMCwxMDAwLDMzOTgwMDAsMTEwMzAwMCw0NjQ4MDAwLDE1MjAwMCwxNjM1MDAwLDk1OTAwMCw0OTkwMDAsMTEzMDAwLDk3NzAwMCw0MzQwMDAsMzkwMDAsNTIwMDAsMTAwMCwxMDAwLDE4NDAwMCwxMDAwLDMxMDAwLDM5MDAwLDI3MjQwMDAsMjYyNTAwMCwxNzAwMCwyNDM4MDAwLDQwMTAwMCwyOTgwMDAsNzQ5MDAwLDMwNjQwMDAsNDAwMDAsMzA5NDAwMCwzNjQwMDAsMTQxNTAwMCwyOTI0MDAwLDM0NzAwMDAsMzY0MjAwMCw0MzAwMCwyOTAwMCw3NjIwMDAsMjA5NjAwMCw4NjEwMDAsNDE1NzAwMCwyOTcwMDAsMTUyMDAwLDMxOTAwMDAsMjU4MjAwMCwyMjQ5MDAwLDM5MDYwMDAsMTAwMCw1NTYwMDAsMTkwMDAwLDE3MDAwLDUwMDAwLDEwMDAsMTAwMCwxMDAwLDgwNjAwMCwxMTQ1MDAwLDMxMTAwMCw1MTIwMDAsNDEzOTAwMCwyMzgyMDAwLDEzMzAwMCwyNTM5MDAwLDIwMzEwMDAsMzAxMDAwMCwxMDAwLDUyNDAwMCw3NzAwMCw3MTEwMDAsMTA2OTAwMCwzNTAxMDAwLDE1NDMwMDAsMjUwMDAwLDI3NTAwMCwzMzgwMDAsMzcwMDBdLCJvcHMiOjEyNzY4MjB9LHsibmFtZSI6IldBU00iLCJjb2RlIjoiY29uc3QgYSA9IHJuZCgtMTAwMDAsIDEwMDAwKSwgYiA9IHJuZCgtMTAwMDAsIDEwMDAwKTtcbmIgIT09IDAgJiYgbW9kKGEsIGIpO1xuIiwicnVucyI6WzE0NjMwMDAsMjE5MDAwLDExMzAwMCw2MDEwMDAsMzM4MzAwMCwyMTAwMDAwLDM4MDIwMDAsMjgwNjAwMCw1MzYwMDAsMzI5NDAwMCwyODE5MDAwLDI1NDQwMDAsMjcyMjAwMCwyMzk4MDAwLDI3NzEwMDAsMjMzNDAwMCwzNjIwMDAwLDQ5NzAwMCw0NDI5MDAwLDEwMDAsMTIzNTAwMCw0MTAwMCwxNzAwMCwyNDgzMDAwLDM1MDQwMDAsMTAwMCw3NjAwMCwxNjkyMDAwLDEwMDAsNTAwMDAsMzQ1NDAwMCwyNTExMDAwLDUwOTAwMCw4ODAwMCw0OTkwMDAwLDU0NzAwMCwxMDAwLDI4MDAwLDQwMDkwMDAsMTAwMCwyMjIwMDAsMTgwMDAsMTAwMCw0NDAwMCwyNzc5MDAwLDMwNjgwMDAsMTAwMCwyOTUxMDAwLDQ5ODAwMCw0OTQwMDAsMTgwNTAwMCwzNTMxMDAwLDI3MDAwLDMwOTIwMDAsNjQzMDAwLDk4NzAwMCwzODIyMDAwLDQwNjQwMDAsMTAwMCwyMjcwMDAsMTAwMDAsOTI0MDAwLDIwOTMwMDAsMTk3MDAwMCwxMDAwLDk5MDAwLDQyMDAwLDQ1NDYwMDAsMjk3NDAwMCwyMjE1MDAwLDEwMDAsMzYyNzAwMCw2NzcwMDAsMjQxMDAwLDQ4NTEwMDAsMjkwMDAsNDQ4MDAwMCwxNzAwMCw0NzM1MDAwLDEwMDMwMDAsMTg3MjAwMCw0MTAwMDAsNDMwMDAsMzU2NDAwMCwyNjk5MDAwLDQ5NzAwMCwzNDc4MDAwLDI4MzYwMDAsMzgzNTAwMCwxMDAwLDg4MDAwMCw1MDAwMCwzNjYwMDAsMTg4NDAwMCwzNzA2MDAwLDIyMzIwMDAsNTI3MDAwLDUyNTAwMCwzMzYwMDAsNTgwMDBdLCJvcHMiOjE2MDI5OTB9XSwidXBkYXRlZCI6IjIwMjMtMDItMDVUMTc6MTI6NTUuNTYwWiJ9). The values in rows 1 to 10 were measured on a 2020 Macbook Pro with M1 processor and 16 GB RAM running Mac OS Ventura 13.2. The unit of the values is operations per second.

<table>
<tr><th></th><th colspan="2">Safari 16.3</th><th colspan="2">Chrome 112.0.5579.0</th><th colspan="2">Firefox 110.0b9</th></tr>
<tr><th></th><th>JS</th><th>WASM</th><th>JS</th><th>WASM</th><th>JS</th><th>WASM</th></tr>
<tr><td>1</td><td align="right">1326170</td><td align="right">1365740</td><td align="right">938290</td><td align="right">681990</td><td align="right">1276820</td><td align="right">1602990</td></tr>
<tr><td>2</td><td align="right">809180</td><td align="right">1047670</td><td align="right">948730</td><td align="right">763190</td><td align="right">890460</td><td align="right">999340</td></tr>
<tr><td>3</td><td align="right">720910</td><td align="right">777370</td><td align="right">869210</td><td align="right">654910</td><td align="right">1142200</td><td align="right">1203320</td></tr>
<tr><td>4</td><td align="right">539100</td><td align="right">618200</td><td align="right">872410</td><td align="right">661290</td><td align="right">971710</td><td align="right">1062010</td></tr>
<tr><td>5</td><td align="right">791240</td><td align="right">1034400</td><td align="right">832230</td><td align="right">672570</td><td align="right">1007500</td><td align="right">1190830</td></tr>
<tr><td>6</td><td align="right">758340</td><td align="right">894300</td><td align="right">950380</td><td align="right">726750</td><td align="right">1000580</td><td align="right">1069650</td></tr>
<tr><td>7</td><td align="right">605320</td><td align="right">929380</td><td align="right">878110</td><td align="right">615920</td><td align="right">1041000</td><td align="right">1266540</td></tr>
<tr><td>8</td><td align="right">721710</td><td align="right">817040</td><td align="right">947900</td><td align="right">664690</td><td align="right">936390</td><td align="right">1058630</td></tr>
<tr><td>9</td><td align="right">688790</td><td align="right">927890</td><td align="right">879690</td><td align="right">669980</td><td align="right">991360</td><td align="right">1053120</td></tr>
<tr><td>10</td><td align="right">765470</td><td align="right">889970</td><td align="right">879790</td><td align="right">645990</td><td align="right">994130</td><td align="right">1077800</td></tr>
<tr><td>GM</td><td align="right">751749</td><td align="right">912185</td><td align="right">898770</td><td align="right">674612</td><td align="right">1020258</td><td align="right">1147790</td></tr>
</table>

Tested the code snippet

`const a = rnd(-10000, 10000), b = rnd(-10000, 10000);`
`b !== 0 && modulo(a, b);`

where rnd generates pseudo-random numbers in the range -10000 to 10000 inclusive and modulo is calculated as follows

`function modulo(a, b) {`
  `return ((a % b) + b) % b;`
`}`


In all tests, Firefox proved to be the fastest browser, both in terms of executing the function as Javascript and in terms of web assembly code. Chrome was 12% slower on average when running Javascript, and Safari was 26% slower. When executing web assembly code, Chrome was on average 41% slower than Firefox, Safari 21%.

The comparisons between the execution speed of pure JavaScript and web assembly within the same browser are interesting. Firefox executes the WASM code 11% faster, and Safari 18% faster. In Chrome, the WASM code is executed 25% slower than the pure Javascript code.

Of course, these are all approximate values. I'm not sure if the very short function is generated as inline code and if that makes up for the overhead of calling the WASM function.