## Layout and Formatting

### Tab Stops
Tab stops should be set at 8 characters. Tab stops should use the tab character. Do not use spaces.
The argument for this is two fold:

1. If your functions logic is nested so far that it is a problem, your code is a problem and you should tackle it differently.
2. After many hours of looking over your code large indentations make it a lot easier to read and will be greatly appreciated.

### Column Width
Column width / max line length is to be set to 80 characters/columns.

### Indentation
Each level of indention is to be the same width as a single TAB character. It is imperative that this is maintained for code readability.

### Spaces
Where possible, excess whitespace should be avoided. The exception to this is where it provides a logical separation between values.

Do *not* add spaces around (inside) parenthesized expressions. The following is a *bad* example

	foo_bar( x )

Use one space around (on each side of) binary operators, such as any of these:

	=  +  -  <  >  *  /  %  |  &  ^  <=  >=  ==  !=
	
but no space before the postfix increment & decrement unary operators:

	++  --

When calling functions, no space should be inserted between the function name and opening parenthesis of the argument list, however arguments should be separated by a comma followed by a single space.

String concatenation should follow the same spacing form as function argument lists described above.

#### Examples

##### For Loops

	integer i
	for (i = 0; i < 10; i++) {
	    foo_bar(i * 10, 'abc')
	}
	
is preferable to

	integer i
	for ( i = 0 ; i < 10 ; i++ ) {
	    foo_bar ( i * 10, 'abc' )
	}

or

	integer i
	for(i=0;i<10;i++){
	    foo_bar(i*10,'abc')
	}

##### String Concatenation

	char[] x = "'foo', $20, 'bar'"

is preferred to

	char[] x="'foo',$20,'bar'"

##### Functions

	foo_bar(i * 10, 'abc')

is preferable to

	foo_bar ( i * 10 , 'abc')

or

	foo_bar(i*10,'abc')

### Line Breaks

#### Conditional Statements
Conditional statements should always split the condition and the action into separate lines. For example

	if (x == y) {
	    foo_bar(z)
	}
	
should be used instead of

	if (x == y) foo_bar(z)

#### Complex Conditionals
For complex conditionals which expand beyond the defined column width, each condition is to be placed on a new line and the line indented by a TAB character further than the parent.

	int foo_bar()
	{
	    ...
	    if (x > y &&
	        x <= z &&
	        w <> x) {
	        // Do something
	    }
	    ...
	}

#### Argument Lists
If a function requires an extended argument list which causes the invocation to expand beyond the defined column width, each argument should be placed on it's own line and indented by two tab characters beyond the current level of indentation.

	uber_foo_bar(arg0,
	        arg1,
	        arg2,
	        arg3,
	        arg4,
	        arg5)
	        
If the arguments can fit within the column width they invocation should be written as a single line:

	foo_bar(arg0, arg1)


### Brace Placement

#### Function Definitions
The first line of a function definition should include the required preamble, function name the parameter list. The open brace of the function scope is to be placed on the following line.

	define_function char foo_bar (integer a, char b)
	{
	    // Return something
	}

#### Non-Function Statement Blocks
All other statement block are to have the opening brace appear on the same line as the block's opening statement.

	if (x > y) {
	    // Do something
	}

