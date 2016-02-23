The most important part of a CLI program is the command lines. By using this app framework, that makes build a CLI style VisualBasic program so easy. 

Here is a simple example:
<pre><code class="visualbasic">
Module Program
	Public Function Main() As Integer
    	Return GetType(CLI).RunCLI(App.CommandLine)
	End Function
End Program
</code></pre>