Page not yet completed.



Open a .ini file, read a value then add a value based on the read value:

`{`
 `INI i = new INI("mydata.ini");`

 `bool fullscreen = false;`
 
 `if (i.TreeExists("Settings"))`
 `{`
  `if (i.ValueExists("Settings", "FullScreen"))`
   `fullscreen = i.GetValueAsBool("Settings", "FullScreen");`
 `}`

`Console.WriteLine(fullscreen);`
`}`