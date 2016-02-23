The most important part of a CLI program is the command lines. By using this app framework, that makes build a CLI style VisualBasic program so easy. 

Here is a simple example:
Defines a CLI program entry point, like the C++ program, program is always running from the function main, and returns a integer type value to the system console terminal to indicates that your program running result.
Value ZERO means your program running successfully with no error.
<pre><code class="vb">
Module Program
	Public Function Main() As Integer
    	Return GetType(CLI).RunCLI(App.CommandLine)
	End Function
End Program
</code></pre>