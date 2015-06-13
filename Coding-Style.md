To aid in maintaining consistency across all of the committed code & future applications with regards to formatting, naming, logic structure, and internal documentation style, the following guidelines should be adhered to when contributing or modifying any code. 

The [Linux kernel coding style](http://www.kernel.org/doc/Documentation/CodingStyle) has been used as a base for these guidelines. However, there are a few differences.
Please feel free to make edits or flag items for discussion - this document is in no way whole or complete.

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


## Naming, Logic and Higher Techniques

### Variable Names
Do not use cute names like `thisVariableIsATemporaryCounter`.  Instead it should be called `tmp`, which is much easier to write, and remains easy to understand.

*However*, while mixed-case names are frowned upon, descriptive names for global variables are a must. If a global variable named something similar to `foo` is found anywhere in the repository the commit logs will be traced to find the original author of that line. This person will then be tracked down and slapped with a wet fish. Repeatedly. ;)

Global variables (to be used only if you _really_ need them) need to have descriptive names.  If you have a function that counts the number of active users, you should call that `count_active_users()` or similar, you should _not_ call it `cntusr()`.

Encoding the type of a function into the name (so-called Hungarian notation) is brain damaged - the compiler knows the types anyway and can check those, and it only confuses the programmer.

Local variable names should be short and to the point.  If you have some random integer loop counter, it should be called `i`, or similar. Calling it `loop_counter` is non-productive, if there is no chance of it being misunderstood. Similarly, `tmp` can be just about any type of variable that is used to hold a temporary value.


### Function Parameter Names
Sticking with the 'lazy programmer approach' of using short names, functions in which the argument type is implied (ie. `sqrt()`) should use a single character variable name - `x`. For functions requiring multiple arguments, or where the parameter may not by obvious, descriptive names (which adhere to the above variable naming guidelines) should be utilized.

## Typedefs
It's a _mistake_ to use typedef for structures and pointers. When you see a

	vps_t a;

in the source, what does it mean?
In contrast, if it says:

	struct virtual_container *a;

You can actually tell what "a" is.

Lots of people think that typedefs "help readability". Not so.
In general, a pointer, or a struct that has elements that can reasonably be directly accessed should _never_ be a typedef.

## Functions
Functions should be short and sweet, and do just one thing.  They should fit on one or two screenfuls of text (the ISO/ANSI screen size is 80x24, as we all know), and do one thing and do that well.

The maximum length of a function is inversely proportional to the complexity and indentation level of that function.  So, if you have a conceptually simple function that is just one long (but simple) case-statement, where you have to do lots of small things for a lot of different cases, it's OK to have a longer function.

Another measure of the function is the number of local variables.  They shouldn't exceed 5-10, or you're doing something wrong.  Re-think the function, and split it into smaller pieces.  A human brain can generally easily keep track of about 7 different things, anything more and it gets confused.  You know you're brilliant, but maybe you'd like to understand what you did 2 weeks from now.

In source files, separate functions with one blank line.  If the function is exported, the EXPORT* macro for it should follow immediately after the closing function brace line.  E.g.:

	int system_is_up(void)
	{
		return system_state == SYSTEM_RUNNING;
	}
	EXPORT_SYMBOL(system_is_up);

In function prototypes, include parameter names with their data types. Although this is not required by the C language, it is preferred in this project because it is a simple way to add valuable information for the reader.

## Centralized Exiting of Functions
Albeit deprecated by some people, the equivalent of the goto statement is used frequently by compilers in form of the unconditional jump instruction.

The goto statement comes in handy when a function exits from multiple locations and some common work such as cleanup has to be done.  If there is no cleanup needed then just return directly.

Choose label names which say what the goto does or why the goto exists.  An example of a good name could be "out_buffer:" if the goto frees "buffer".
Avoid using GW-BASIC names like "err1:" and "err2:".  Also don't name them after the goto location like "err_kmalloc_failed:"

The rationale for using gotos is:

1. Unconditional statements are easier to understand and follow
2. Nesting is reduced
3. Errors by not updating individual exit points when making modifications are prevented
4. Saves the compiler work to optimize redundant code away ;)


	int fun(int a)
	{
		int result = 0;
		char *buffer;

		buffer = kmalloc(SIZE, GFP_KERNEL);
		if (!buffer)
			return -ENOMEM;

		if (condition1) {
			while (loop1) {
				...
			}
			result = 1;
			goto out_buffer;
		}
		...
	out_buffer:
		kfree(buffer);
		return result;
	}

A common type of bug to be aware of it "one err bugs" which look like this:

	err:
		kfree(foo->bar);
		kfree(foo);
		return ret;

The bug in this code is that on some exit paths "foo" is NULL.
Normally the fix for this is to split it up into two error labels "err_bar:" and "err_foo:".

## Commenting
Comments are good, but there is also a danger of over-commenting.  NEVER try to explain HOW your code works in a comment: it's much better to write the code so that the **working** is obvious, and it's a waste of time to explain badly written code. Rewrite it.

Generally, you want your comments to tell WHAT your code does, not HOW. Also, try to avoid putting comments inside a function body: if the function is so complex that you need to separately comment parts of it, you should probably go back to chapter 6 for a while.  You can make small comments to note or warn about something particularly clever (or ugly), but try to avoid excess.  Instead, put the comments at the head of the function, telling people what it does, and possibly WHY it does it.

The preferred style for long (multi-line) comments is:

	/*
	 * This is the preferred style for multi-line
	 * comments.
	 * Please use it consistently.
	 *
	 * Description:  A column of asterisks on the left side,
	 * with beginning and ending almost-blank lines.
	 */

To save space you can put a comment on one line:

	// This comment takes up only one line.

Although it is prohibited in Linux kernel coding style, this project use it because this doesn't care
about compatibility with C89.

## Inline assembly

In architecture-specific code, you may need to use inline assembly to interface with CPU or platform functionality.  Don't hesitate to do so when necessary.
However, don't use inline assembly gratuitously when C can do the job.  You can and should poke hardware from C when possible.

Consider writing simple helper functions that wrap common bits of inline assembly, rather than repeatedly writing them with slight variations.  Remember that inline assembly can use C parameters.

Large, non-trivial assembly functions should go in .S files, with corresponding C prototypes defined in C header files.  The C prototypes for assembly functions should use "asmlinkage".
When writing a single inline assembly statement containing multiple instructions, put each instruction on a separate line in a separate quoted string, and end each string except the last with \n\t to properly indent the next instruction in the assembly output:

	asm ("magic %reg1, #42\n\t"
	     "more_magic %reg2, %reg3"
	     : /* outputs */ : /* inputs */ : /* clobbers */);