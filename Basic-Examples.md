# Introduction

## helloworld.py
### Source
```
1	# Doesn't get any simpler than this! :D
2
3	print( "Hello, world!!! This is a python script." )
```
### Output
```
Hello, world!!! This is a python script.
```
### Explanation
This simple script introduces the dev to writing to standard output in the terminal. This program, is of course, the classic introduction to a language.

### Details
* On line 1, we see the single-line comment character `#`.
* On line 3, we see printing to the stdout using `print()`.

## stdout.py
### Source
```
1	# strings
2	msg = "This is a sample message.\n"
3	horizontal_rule = "--------\n"
4	hr = horizontal_rule # alias
5	
6	"""
7	This is a block comment.
8	"""
9	
10	# stdout and concat
11	print( hr + msg + hr )
12	
13	# compare with stdout and append rather than concat
14	print( hr, msg, hr, end="<END>\n" )
15	
16	# use the length function to measure strings
17	print()
18	print( "len(hr) = ", len( hr ) )
```

### Output
```
--------
This is a sample message.
--------

--------
 This is a sample message.
 --------
<END>

len(hr) =  9
```
### Explanation
This script shows some basic uses of `print()` and how to alter the end of what is printed to stdout. String concatenation with the concatenation operator `+` is provided. The `len()` function is introduced as a way of determining how long strings are.

### Details
* Line 2 introduces the escape sequence `\n` which is the newline.
* Lines 6-8 introduce block comments. One can also use `'''` in lieu of `"""`.
* Line 11 shows that `+` can be used to concatenate strings.
* Line 14 shows `print(<string>,end="")` can be used to specify an alternative string to `\n` that is usually used to terminate the printed string. Note that the `print(<string1>,<string2>)` results in a space being placed between the strings.
* Line 18 uses `len(<string>)` which provides the length of a string.
---
## random_ex.py
### Source
```
1	# Create a number at random
2	import random
3	temp_number = random.randint( 1, 1000 )
4	print( temp_number, end=" ∈ " )
5	
6	# Determine which segment of the number line the integer is on
7	if temp_number >= 10 and temp_number <= 100:
8	    print( "[10,100]" )
9	elif temp_number < 10:
10	    print( "(NegInf,10)" )
11	else:
12	    print( "(100,PosInf)" )
```

### Output
```
389 ∈ (100,PosInf)
```
### Explanation
This script imports the functionality of the random module and generates an integer from 1 to 1000 using `random.randint()`. Next, the control flow of the application is determined by the if-elif-else construct to decide which of three intervals contains. the randomly generated number.
### Details
* Line 2 introduces the import keyword for linking to additional modules.
* Line 7 also contains the and keyword in the conditional predicate.
---
## math_ex.py
### Source
```
1	a = 75
2	b = 20
3	print( f'{a}/{b} =', a/b )   # division
4	print( f'{a}//{b} =', a//b ) # integer division
5	print( f'{a}%{b} =', a%b )   # modulo division
6	print( 'round(22/7,4) =', round( 22/7, 4 ) ) # expression, number of decimal places
```

### Output
```
75/20 = 3.75
75//20 = 3
75%20 = 15
round(22/7,4) = 3.1429
```
### Explanation
This script shows off some basic math operations including division, interger division, modulo division, and rounding.

### Details
* Line 3 introduces the f-string which is a string that includes formatting information, particularly variables which are included in curly braces. 
---
## range_and_mod.py
### Source
```
1	
2	# 10 to 100 by 5's
3	for each in range(10,101,5):
4	    print(each, end=" ")
5	print()
6	
7	# 10 to 90 
8	for each in range(10,101,5):
9	    if( each%10 == 0 ):
10	        print(each, end=" ")
11	print()
12	
13	for each in range(10,101,5):
14	    if( (each+5)%10 == 0 ):
15	        print(each, end=" ")
16	print()
```

### Output
```
10 15 20 25 30 35 40 45 50 55 60 65 70 75 80 85 90 95 100 
10 20 30 40 50 60 70 80 90 100
15 25 35 45 55 65 75 85 95
```
### Explanation
This script introduces the for and the range constructs. The range construct provides a set of integers optionally starting with the first value, ending with 1 less than the second value, and optionally specifying the step size.

### Details
* Line 9 ensures that only multiples of 10 are selected.
* Line 14 ensures that only multiples of 5 ending with 5 are selected.
---
## simple_savings.py
### Source
```
1	import locale
2	
3	# set the locale for use in currency formatting
4	locale.setlocale(locale.LC_ALL, 'en_US')
5	
6	# No splash screen yet!
7	print("This is a application that does a financial calculation")
8	print()
9	
10	user_input = "y"
11	while user_input.lower() == "y":
12	    # get input from the user
13	    savings_amount = float(input("Enter a monthly savings amount:\t$"))
14	
15	    # show sum for next 12 months
16	    for i in range(1,13):
17	        # format and display the result
18	        print(f"Savings at {i} month(s):",end="")
19	        print( "\t" + locale.currency(i * savings_amount, grouping=True) )
20	
21	    # see if the user wants to continue
22	    user_input = input("Show differenat amount? (y/n): ")
23	    print()
24	
25	print("Thanks!")
```

### Output
```


```
### Explanation

### Details
*
---

## if_elif_else.py
### Source
```
1	
2	# import <module> as alias
3	# alias.f()
4	
5	flagT = True
6	flagF = False
7	
8	for each in range( 15 ):
9	    print( f"{each}: ", end="" )
10	    if each < 6:
11	        print( f"*{each}*", end=" " )
12	    elif each == 6:
13	        pass
14	    elif each == 7:
15	        print( f"*{each}*", end=" " )
16	    elif each == 8:
17	        continue
18	    elif each > 8 and each < 11:
19	        print( f"*{each}*", end=" " )
20	    else:
21	        break
```

### Output
```


```
### Explanation

### Details
*
---


## basic_procs.py
### Source
```
1	# Note the implicit type declarations
2	def sum1( addened, adder ):
3	    return addened + adder
4	
5	# Note this has explicit type declarations
6	def sum2( addened:int, adder:int ) -> int:
7	    return addened + adder
8	
9	# Note the return of a pair
10	def swap( value1, value2 ):
11	    return value2, value1
12	
13	def main():
14	    value1 = 1
15	    value2 = 100
16	    print( f"{value1}, {value2} = ", sum1( value1, value2 ) )
17	    print( f"{value1}, {value2} = ", sum2( value1, value2 ) )
18	    value1,value2 = swap( value1, value2 ) # written to make return explicit
19	    print( f"{value1}, {value2} = ", value1, value2 )
20	
21	# if this module is called first, call the main function
22	if __name__ == "__main__":
23	    main()
```

### Output
```


```
### Explanation

### Details
*
---
