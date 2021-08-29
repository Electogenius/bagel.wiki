1. Add this 6 byte snippet at the end of your code to get the byte count: `47361f01c509` (or in string form, `G6Å	` well yes it has 2 invisible characters and the last character is a tab so uhh)
2. It takes 9 bytes to count to 100. The (fancified) code (with explanation) is:
  ```
  d(2){ 		;push a string of length 2 + 1 = 3 but it’s secretly a function
  	02() 	;move left
  	05() 	;increment by 1
  	40() 	;print result
  }0f 		;push to argument tape
  e064 		;set to 100
  46 		;range from 0 (to 100)
  33 		;forEach, take function from argument tape
  ```
1. Technically in bagel an empty program is a cat program since any input will be sent to the tape and implicitly displayed.